## Vista de Procesos (Concurrencia y Tiempo de Ejecución)

La Vista de Procesos describe cómo interactúan en tiempo de ejecución los procesos concurrentes, hilos, planificadores y colas de mensajería de la plataforma SRM para garantizar consistencia transaccional, precisión temporal y cumplimiento de los requisitos de rendimiento y disponibilidad bajo el estilo de **Arquitectura Hexagonal desplegada como Monolito Modular con Servicio de Subastas desacoplado**.

### 1. Concurrencia transaccional y aislamiento de cargas
La plataforma opera sobre un clúster de aplicación *stateless* (mínimo dos nodos activos detrás de un balanceador de carga con terminación TLS 1.3) dimensionado para soportar **500 usuarios simultáneos** en operaciones habituales con tiempos de respuesta inferiores a **3 segundos en el percentil 95 (RNF-11)**, atendiendo a 300 usuarios internos y hasta 5,000 proveedores proyectados a 3 años.

Para evitar contención entre procesos concurrentes:
* **Estado de sesión desacoplado:** las sesiones de usuario (RF-01.10) y la caché de catálogos se mantienen en un clúster **Redis en alta disponibilidad**, permitiendo que cualquier nodo atienda peticiones consecutivas sin afinidad de sesión.
* **Separación de lectura y escritura:** las operaciones transaccionales (alta de proveedores, carga de versiones de oferta, emisión de órdenes, movimientos de bodega) escriben exclusivamente en el nodo primario de **PostgreSQL**, mientras que las consultas analíticas y el constructor de reportes del módulo de **Reportería (RF-08)** se dirigen a la réplica de solo lectura, evitando bloqueos sobre las tablas operativas.

### 2. Sincronización temporal y picos de cierre de eventos (NTP)
El cumplimiento estricto de las ventanas de cotización (1,200 eventos anuales) exige eliminar cualquier ambigüedad horaria. Todos los nodos de aplicación, bases de datos y el servicio de subastas sincronizan sus relojes contra un **servidor NTP en zona horaria de Guatemala (UTC-6)** como única fuente de verdad (RF-04.3, RNF-13).

Un planificador distribuido con bloqueo coordinado en Redis evita ejecuciones duplicadas entre nodos al disparar la apertura y el cierre automático de eventos. Durante los picos de carga previos al cierre (RNF-12), cada carga de cotización se valida contra el reloj del servidor antes de persistir el archivo en **S3 (cifrado AES-256)**, calcular su huella criptográfica y emitir el acuse de recibo versionado (RF-04.5 a RF-04.7). Cualquier petición recibida un milisegundo después del cierre es rechazada de forma determinista.

### 3. Canal en tiempo real para subastas (WebSockets)
Las **150 subastas anuales**, con picos de **100 participantes simultáneos por subasta (RNF-12)**, se ejecutan en un servicio independiente que mantiene conexiones persistentes **WebSocket (WSS)** (RF-05.14). Este desacoplamiento impide que la alta frecuencia de mensajes y conexiones abiertas agote los hilos HTTP del núcleo transaccional. Las ofertas entrantes se serializan mediante Redis Pub/Sub utilizando la marca de tiempo NTP del servidor, evalúan las reglas de extensión automática (*anti-sniping*, RF-05.11), notifican el nuevo estado a todos los participantes en milisegundos y persisten de forma asíncrona en la bitácora inalterable (RF-05.16).

### 4. Procesamiento asíncrono y tolerancia a fallos en integraciones
Para proteger la disponibilidad mensual del **99.5 % (99.9 % en ventanas de eventos y subastas, RNF-08)**, las tareas lentas o dependientes de terceros se ejecutan fuera del hilo de respuesta al usuario mediante colas de mensajes con política de reintentos idempotentes y colas de mensajes fallidos (*Dead Letter Queues*):
* **Escaneo antimalware:** los expedientes de proveedores, ofertas y facturas FEL ingresan primero a un bucket temporal en S3; un *worker* asíncrono ejecuta el análisis antimalware (RF-02.5) antes de habilitar el archivo en el repositorio definitivo.
* **Integraciones externas:** el intercambio con el ERP Financiero (INT-04), validación FEL ante la SAT (INT-08), firma electrónica (INT-09) y notificaciones por correo/SMS (INT-03) se desacopla en colas para garantizar que una caída temporal de un sistema externo no pierda mensajes ni bloquee el flujo operativo del SRM.
* **Auditoría continua:** los eventos de seguridad y trazabilidad documental se despachan de forma asíncrona hacia el SIEM de la organización (INT-07, RNF-06).

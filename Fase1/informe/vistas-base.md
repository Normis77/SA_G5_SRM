# Actividad 4 — Vistas lógica, de desarrollo y física

## 4.1 Vista lógica

[Fuente editable](../arquitectura/logica.drawio) | [Ver diagrama](../arquitectura/logica.png)

La vista lógica describe qué hace la plataforma SRM y cómo se divide su funcionalidad, sin referirse a servidores ni a tecnologías concretas. El sistema se descompone en los ocho módulos definidos en el RFP: Autenticación (RF-01), Portal de proveedores (RF-02), Categorías (RF-03), Eventos (RF-04), Subastas (RF-05), Operaciones y bodegas (RF-06), Documentos (RF-07) y Reportería (RF-08). Además existen tres servicios transversales que utilizan todos los módulos: Bitácora (RNF-06), Notificaciones y Reloj del servidor (RF-04.3).

Cada módulo es dueño exclusivo de sus entidades y solo las expone mediante interfaces. Por ejemplo, Eventos no consulta directamente los datos de los proveedores, sino la interfaz `IConsultaProveedorAprobado` del Portal de proveedores; así se garantiza que solo los proveedores aprobados puedan ser invitados a un evento (RF-02.9). Esta regla es la base de la arquitectura elegida: las interfaces de esta vista se convierten en los puertos de la vista de desarrollo.

El modelo de dominio respeta las llaves definidas en la sección 4 del RFP:

- **Proveedor:** se identifica por un ID interno inmutable. El NIT o Registro Internacional no es la llave, sino un dato único en combinación con el país emisor, lo que permite registrar proveedores extranjeros y detectar duplicados (RF-02.2).
- **Oferta:** su identidad es la combinación de evento, proveedor y número de versión. Cada versión se guarda como un registro nuevo con sello de tiempo del servidor y hash de los archivos, y la oferta oficial es la última versión recibida antes del cierre (RF-04.6). La relación de composición indica que una oferta no existe sin su evento.
- **Ubicación:** se modela con una asociación a sí misma, lo que permite representar la jerarquía de ocho niveles de bodega (RF-06.1). La existencia se mide por producto y ubicación.
- **Catálogo:** Familia contiene Subfamilias y estas contienen Productos, con la clase de tamaño que usa Bodegas para sugerir ubicaciones.

Las dependencias entre módulos no forman ciclos. Autenticación es la base; Portal de proveedores y Categorías alimentan a Eventos y Subastas; ambos generan una adjudicación que Documentos convierte en orden de compra. Bodegas registra la entrega a través de la interfaz de Documentos, y no al revés, lo que permite que Documentos realice la conciliación a tres vías entre orden de compra, entrega y factura (RF-07.3) sin depender de Bodegas. Reportería depende de varios módulos, pero solo en modo de lectura, por lo que en la vista física se atiende desde la réplica de la base de datos.

El esquema relacional concreto (tablas, tipos de datos y tablas intermedias) no forma parte de esta vista; se deriva de este modelo en los adaptadores de persistencia descritos en la vista de desarrollo.

---

## 4.2 Vista de desarrollo

[Fuente editable](../arquitectura/desarrollo.drawio) | [Ver diagrama](../arquitectura/desarrollo.png)

La vista de desarrollo muestra cómo se organiza el código fuente, cómo se reparte en repositorios y cómo llega a producción. Sigue el estilo seleccionado por el equipo: arquitectura hexagonal (puertos y adaptadores) desplegada como monolito modular, con el motor de subastas como servicio independiente.

El código se distribuye en cuatro repositorios:

- **srm-core:** el monolito modular con los módulos RF-01 a RF-04 y RF-06 a RF-08, un paquete `bootstrap` que arranca la aplicación y ensambla los módulos, y un paquete `compartido` con la bitácora, el reloj y las notificaciones.
- **srm-subastas:** el servicio de subastas en tiempo real (RF-05), con la misma estructura hexagonal y adaptadores de WebSocket y Redis.
- **srm-infra:** la infraestructura como código que crea los ambientes de producción, pruebas y capacitación (RNF-17).
- **srm-modelos:** los modelos BPMN y DMN ejecutables en Camunda 7 y los modelos ArchiMate.

Cada módulo tiene la misma estructura interna, que el diagrama detalla con el módulo de Eventos:

- **dominio:** entidades y reglas de negocio (Evento, Oferta, Adjudicación). No depende de ningún framework, base de datos ni otro módulo, por lo que puede probarse de forma aislada.
- **aplicacion:** los casos de uso (`PublicarEventoUseCase`, `RegistrarOfertaUseCase`) y los puertos de salida (`EventoRepositorio`, `AlmacenArchivos`, `PublicadorEventos`), que son interfaces que el dominio necesita sin saber quién las implementa.
- **adaptadores.entrada:** el controlador REST y el planificador de cierre sincronizado con NTP, que invocan los casos de uso.
- **adaptadores.salida:** las implementaciones concretas de los puertos: persistencia en PostgreSQL, almacenamiento en S3 y publicación en la cola de mensajes.
- **api:** el único paquete que otros módulos pueden usar; por ejemplo, Documentos consume `IAdjudicacion` para generar la orden de compra.

Todas las dependencias apuntan hacia el dominio. Esto permite cambiar, por ejemplo, el proveedor de almacenamiento o de nube modificando solo un adaptador. Dos reglas se verifican automáticamente en el pipeline mediante pruebas de arquitectura: el dominio no importa nada externo, y un módulo solo accede a otro a través de su paquete `api`. Si en el futuro un módulo necesita escalar por separado, como ya ocurre con Subastas, puede extraerse como servicio sin rediseñarlo.

El flujo de CI/CD es el siguiente: cada commit o pull request compila el código y ejecuta pruebas unitarias y de arquitectura; luego se hace análisis estático y de dependencias vulnerables; se construye una imagen de contenedor firmada que se publica en el registro; se despliega en el ambiente de pruebas, donde se ejecutan pruebas de extremo a extremo y de carga; y, tras una aprobación manual, se despliega en capacitación y en producción mediante blue-green, lo que permite publicar versiones sin interrumpir el servicio.

---

## 4.3 Vista física

[Fuente editable](../arquitectura/fisica.drawio) | [Ver diagrama](../arquitectura/fisica.png)

La vista física muestra dónde se ejecuta cada componente y cómo se comunican. La plataforma se despliega en una nube pública con una región principal de producción, una región secundaria para recuperación ante desastres y ambientes separados de pruebas y capacitación (RNF-17).

La región principal se divide en tres zonas de red:

- **Zona pública (DMZ):** solo contiene el balanceador de carga con proxy inverso y firewall de aplicaciones web. Termina las conexiones con TLS 1.3 (RNF-02) y reparte el tráfico entre los nodos de aplicación. Las conexiones WebSocket de subastas usan sesión fija para que cada participante se mantenga conectado al mismo nodo.
- **Zona de aplicación:** contiene dos nodos del monolito en zonas de disponibilidad distintas, el servicio de subastas con dos nodos y autoescalado, una cola de mensajes y workers asíncronos. Los nodos no guardan estado: la sesión del usuario se almacena en Redis (RF-01.10), por lo que cualquier nodo puede atender cualquier solicitud y la caída de uno no interrumpe el servicio. Así se cumple la disponibilidad requerida en RNF-08. Los workers procesan en segundo plano las integraciones con sistemas externos, el análisis antimalware de los archivos cargados y el envío de notificaciones, para que estas tareas no afecten el tiempo de respuesta.
- **Zona de datos:** contiene PostgreSQL primario para la escritura transaccional, una réplica de solo lectura que atiende Reportería (RF-08), Redis en alta disponibilidad para sesiones y caché de catálogos, y almacenamiento de objetos tipo S3 cifrado con AES-256 (RNF-02) para expedientes, ofertas y facturas FEL. Ninguna de estas piezas es accesible desde Internet.

Un servidor NTP configurado en la zona horaria de Guatemala (UTC-6) sincroniza todos los nodos de aplicación y de subastas. Es la única fuente de tiempo para la apertura y el cierre de eventos y subastas, de modo que ninguna oferta o puja pueda aceptarse después del cierre por diferencias de reloj (RF-04.3, RNF-13). Todos los componentes envían sus registros a un servicio central de monitoreo y bitácora (RNF-06).

La región de recuperación ante desastres recibe una réplica asíncrona de la base de datos y una copia de los objetos almacenados, y mantiene imágenes listas para levantar los nodos de aplicación. Con una frecuencia de replicación menor a una hora y un procedimiento de conmutación documentado se cumplen el RPO de 1 hora y el RTO de 4 horas (RNF-09).

El dimensionamiento considera 500 usuarios concurrentes con tiempo de respuesta menor a 3 segundos en el percentil 95 (RNF-11) y 100 participantes simultáneos por subasta (RNF-12). Si la demanda crece hacia los 5,000 proveedores proyectados, se agregan nodos de aplicación o de subastas sin cambiar el diseño.
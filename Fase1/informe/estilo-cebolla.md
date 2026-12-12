## 5.5 Estilo cebolla

[Fuente editable](../estilos/cebolla.drawio) | [Ver diagrama](../estilos/cebolla.png)

### Organización de los módulos

Los anillos indican dónde reside cada decisión y en qué dirección puede depender el código. En el centro, **Evento** conoce su plazo y **Oferta** conserva la identidad de cada versión. El siguiente anillo contiene la política de recepción, que decide si el proveedor puede cotizar en ese evento al instante indicado. El anillo de aplicación coordina el caso de uso *Registrar versión de oferta*. En el exterior se encuentran el controlador REST y las implementaciones de persistencia, almacenamiento y reloj.

El diagrama ilustra esta regla con el repositorio de ofertas. El caso de uso declara qué necesita guardar mediante una interfaz de aplicación. El repositorio SQL implementa esa interfaz. En ejecución, la oferta llega a PostgreSQL. En el código, la implementación SQL depende del contrato interior. Esto permite probar el instante exacto de cierre con un reloj controlado y un repositorio en memoria.

Para esta alternativa, los ocho módulos se despliegan juntos como una aplicación replicada. **Autenticación** valida la identidad, el **Portal de proveedores** expone el estado de aprobación y **Categorías** mantiene el catálogo. **Eventos** consulta al Portal mediante su interfaz y verifica la invitación. **Subastas** recibe pujas por WebSocket, **Operaciones y bodegas** registra movimientos, **Documentos** custodia anexos y **Reportería** consulta los datos de lectura. Cada módulo organiza sus propias reglas siguiendo los anillos.

### Caché, sesión, lectura/escritura y proxy inverso

- **Proxy inverso.** Termina TLS 1.3, aplica el WAF y dirige las solicitudes HTTPS y las conexiones WebSocket a las instancias de aplicación.
- **Sesión.** Autenticación valida la sesión mediante una implementación externa que usa Redis de alta disponibilidad. Una petición posterior puede llegar a otra instancia y recuperar la misma sesión.
- **Caché.** Categorías guarda consultas de catálogo en Redis e invalida la entrada afectada cuando confirma un cambio. Las reglas del catálogo pueden probarse sin esa caché.
- **Lectura/escritura.** El repositorio de Eventos escribe las versiones en el primario de PostgreSQL. Reportería usa la réplica de lectura. Eventos decide la admisión con el estado transaccional del primario.

### Flujo: un proveedor sube una versión de cotización antes del cierre

1. El proveedor envía precios y anexos por HTTPS. El proxy dirige la petición al controlador REST. Autenticación valida la sesión y el controlador invoca *Registrar versión de oferta*.
2. El caso de uso consulta al Portal para verificar la aprobación del proveedor. Documentos recibe el anexo completo, calcula su hash y devuelve la referencia al archivo temporal cifrado en S3.
3. Antes de registrar la versión, el caso de uso obtiene la hora del servidor sincronizada por NTP en horario de Guatemala. La política de recepción comprueba la invitación y el plazo del evento. Una carga iniciada antes del cierre que termina fuera de plazo se rechaza y la versión anterior conserva su vigencia (RF-04.3, RF-04.5).
4. Si la política admite el envío, el repositorio registra la nueva versión, la referencia, el hash, el sello temporal y la evidencia de recepción en una transacción. Conserva las versiones anteriores y evita asignar el mismo número a dos envíos concurrentes. El controlador devuelve el acuse al confirmar la escritura (RF-04.6).
5. Un trabajador procesa el escaneo antimalware en segundo plano. El archivo permanece en cuarentena hasta superar la revisión. La transferencia a S3 y la espera por escrituras concurrentes pueden demorar el acuse en los últimos minutos del evento.

### Ventajas, desventajas y riesgos frente a los RNF

| RNF | Evaluación |
|---|---|
| Disponibilidad (RNF-08) | Dos instancias en zonas distintas permiten continuar si una falla. PostgreSQL y Redis requieren conmutación probada para sostener las metas de 99,5 % mensual y 99,9 % durante eventos y subastas. |
| Picos de carga al cierre (RNF-12) | El escaneo asíncrono libera recursos durante la carga de anexos. Con 100 participantes por subasta, las conexiones WebSocket comparten recursos con Eventos. Al escalar se replica la aplicación completa. |
| Seguridad (RNF-02 a RNF-06) | La política de invitación se prueba en el dominio. Los componentes externos aplican TLS y AES-256, operan con permisos mínimos y envían evidencia a la bitácora inalterable. Los parches de sus dependencias requieren probar y desplegar el paquete completo. |
| Plan de salida (RNF-15) | Una implementación de exportación puede reunir registros en formatos abiertos y originales de S3. Para cumplir los 30 días, se deben conciliar archivos y versiones por hash antes de entregar el conjunto y certificar el borrado posterior. |

**Ventaja principal.** El equipo puede probar las reglas de cierre y versionado sin levantar servicios externos. **Desventaja principal.** Incluso una operación sencilla necesita contratos y conversiones entre modelos. **Riesgo principal.** Si una regla de plazo se traslada al controlador REST, otra vía de entrada podría omitirla y aceptar una oferta tardía.

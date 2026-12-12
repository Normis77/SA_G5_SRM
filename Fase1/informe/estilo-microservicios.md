## 5.2 Estilo de microservicios

[Fuente editable](../estilos/microservicios.drawio) | [Ver diagrama](../estilos/microservicios.png)

### Organización de los módulos

Cada módulo se despliega como un servicio con su propia API y con acceso de escritura exclusivo a sus datos. **Autenticación** administra identidades y sesiones. **Portal de proveedores** conserva el expediente y su aprobación. **Categorías** mantiene el catálogo. **Eventos** decide quién está invitado, cuándo cierra una licitación y qué versiones de oferta recibió. **Subastas** gestiona las pujas por WebSocket. **Operaciones y bodegas** registra recepciones y existencias. **Documentos** custodia los archivos originales. **Reportería** construye su modelo de lectura a partir de los cambios que publican los demás servicios.

La división se aprecia al cotizar. Eventos necesita conocer la aprobación del proveedor y consulta la API del Portal. La invitación pertenece al propio evento y se valida localmente. Una consulta de Reportería, en cambio, puede esperar a que llegue el mensaje de una nueva oferta. Esta diferencia determina qué fallas pueden impedir la cotización y cuáles solo retrasan una lectura.

### Caché, sesión, lectura/escritura y proxy inverso

- **Proxy inverso.** La puerta de enlace termina TLS 1.3, aplica el WAF y dirige las cotizaciones HTTPS a Eventos y las conexiones WebSocket a Subastas.
- **Sesión.** La puerta de enlace consulta a Autenticación, que valida la sesión en Redis de alta disponibilidad. Otra instancia puede atender la siguiente petición del proveedor.
- **Caché.** Categorías guarda consultas frecuentes en Redis e invalida la entrada afectada al confirmar un cambio en su catálogo. Sus claves y permisos están separados de los de sesión.
- **Lectura/escritura.** Eventos escribe las ofertas en su primario PostgreSQL. Reportería consulta una proyección propia, actualizada por mensajes. El informe puede ir unos segundos por detrás, por lo que Eventos emite el acuse desde el registro transaccional.

### Flujo: un proveedor sube una versión de cotización antes del cierre

1. El proveedor envía precios, anexos y un identificador de envío por HTTPS. La puerta de enlace valida la sesión mediante Autenticación y dirige la solicitud a Eventos.
2. Eventos comprueba la invitación y consulta al Portal para confirmar que el proveedor está aprobado. Documentos recibe el archivo completo, calcula su hash y devuelve una referencia al objeto temporal cifrado en S3.
3. Eventos serializa el registro de versiones para ese evento y proveedor. Dentro de la transacción comprueba el cierre con la hora del servidor sincronizada por NTP, en horario de Guatemala. Si venció el plazo, rechaza la carga, conserva la versión anterior y deja el objeto temporal para su limpieza (RF-04.3, RF-04.5).
4. Si aún hay plazo, Eventos registra la versión, el proveedor, la referencia al anexo, el hash, el sello y un mensaje pendiente en la misma transacción. Devuelve el acuse al confirmar la escritura. Si se pierde la respuesta, un reintento con el mismo identificador recupera el acuse previo (RF-04.6).
5. Un publicador entrega el mensaje pendiente al bus. Documentos activa el escaneo antimalware y mantiene el anexo en cuarentena hasta obtener un resultado favorable. Otros consumidores actualizan Reportería y la bitácora inalterable. Reconocen el identificador del mensaje para evitar duplicados. La carga del archivo y la escritura en Eventos pueden demorar el acuse durante el cierre.

### Ventajas, desventajas y riesgos frente a los RNF

| RNF | Evaluación |
|---|---|
| Disponibilidad (RNF-08) | Una caída de Reportería retrasa los informes y permite seguir cotizando. Una caída del Portal impide verificar la aprobación y bloquea nuevos envíos. Para las metas de 99,5 % mensual y 99,9 % en ventanas de eventos y subastas, se deben replicar y probar también las dependencias síncronas. |
| Picos de carga al cierre (RNF-12) | Eventos y Documentos pueden añadir instancias durante un cierre, mientras Subastas escala para 100 participantes simultáneos. La prueba de carga debe medir el tiempo hasta el acuse y la contención en el primario de Eventos. |
| Seguridad (RNF-02 a RNF-06) | TLS, cifrado en reposo y credenciales por servicio limitan la exposición. Cada API requiere pruebas de autorización y parcheo. Un identificador común vincula el envío con la bitácora y su exportación al SIEM. |
| Plan de salida (RNF-15) | Cada servicio exporta sus registros en formatos abiertos. Para entregar en 30 días, el equipo debe conciliar versiones, referencias y archivos originales contra una misma fecha de corte, comprobar sus hashes y certificar el borrado posterior. |

**Ventaja principal.** Los picos de pujas y de carga documental se atienden con recursos independientes. **Desventaja principal.** Operar ocho despliegues exige coordinar contratos de API, mensajes y monitoreo. **Riesgo principal.** Una falla en una dependencia síncrona puede impedir que un proveedor entregue a tiempo aunque Eventos siga disponible.

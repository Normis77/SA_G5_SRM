## 5.3 Estilo hexagonal

[Fuente editable](../estilos/hexagonal.drawio) | [Ver diagrama](../estilos/hexagonal.png)

### Organización de los módulos

El SRM despliega siete módulos en el monolito modular `srm-core`: Autenticación, Portal de proveedores, Categorías, Eventos, Operaciones y bodegas, Documentos y Reportería. Subastas se despliega en `srm-subastas`, con sus propias instancias y conexiones WebSocket. Esta separación permite ampliar el servicio durante una puja sin replicar el núcleo completo. [Vistas lógica, de desarrollo y física](vistas-base.md)

El detalle de Eventos muestra qué hace hexagonal al diseño. El controlador REST invoca el puerto de entrada que implementa `RegistrarOfertaUseCase`. El caso de uso coordina la operación y el dominio aplica las reglas de cierre y versionado. Eventos consulta al Portal por `IConsultaProveedorAprobado` y accede a persistencia, archivos y mensajería mediante puertos. Los adaptadores implementan esos contratos. Así se puede probar el cierre con un reloj controlado y un repositorio en memoria, incluso en el instante exacto del vencimiento.

### Caché, sesión, lectura/escritura y proxy inverso

- **Proxy inverso.** El balanceador termina TLS 1.3, aplica el WAF y dirige las peticiones HTTPS a los nodos del núcleo. Las conexiones WebSocket se encaminan al servicio de Subastas.
- **Sesión.** Autenticación valida la sesión en Redis de alta disponibilidad. Cualquiera de los nodos del núcleo puede atender la siguiente petición del proveedor.
- **Caché.** Categorías consulta el catálogo en Redis. Al confirmar un cambio en PostgreSQL, invalida la entrada afectada para que la siguiente lectura recupere el valor actualizado.
- **Lectura/escritura.** El adaptador de persistencia de Eventos registra las versiones en el primario de PostgreSQL. Reportería consulta la réplica. La aceptación de una oferta se decide con el estado transaccional del primario.

### Flujo: un proveedor sube una versión de cotización antes del cierre

1. El proveedor envía precios y anexos por HTTPS. El proxy dirige la carga al controlador REST, que valida la sesión e invoca el caso de uso.
2. Eventos consulta al Portal para verificar la aprobación del proveedor y comprueba la invitación al evento. Documentos gestiona los anexos mediante el adaptador de almacenamiento, que calcula el hash y guarda el archivo cifrado en un área temporal de S3.
3. Una vez recibida la carga completa, Eventos consulta `IReloj`. El servidor usa la hora de Guatemala sincronizada por NTP. Si el plazo venció, rechaza el envío y conserva la versión anterior. Haber iniciado la carga a tiempo no reserva una versión (RF-04.3, RF-04.5).
4. Si el evento sigue abierto, el repositorio registra en el primario el evento, el proveedor, la nueva versión, el sello de recepción y el hash. La operación conserva las versiones anteriores y registra el evento de auditoría. El proveedor recibe el acuse con el número de versión tras confirmarse la escritura (RF-04.6).
5. Un trabajador en segundo plano consume la solicitud de escaneo y habilita el anexo definitivo si supera el control antimalware. El acuse identifica la versión recibida y el sello permanece asociado a la recepción. En un pico de cierre, la transferencia del archivo o la contención en el primario pueden retrasar el acuse. [Vista de procesos](vista-procesos.md)

### Ventajas, desventajas y riesgos frente a los RNF

| RNF | Evaluación |
|---|---|
| Disponibilidad (RNF-08) | Dos nodos sin estado en zonas distintas permiten seguir recibiendo cotizaciones si uno falla. Separar Subastas aísla las conexiones de puja, aunque una caída de Redis puede afectar a ambos despliegues. Las metas son 99,5 % mensual y 99,9 % en ventanas de eventos y subastas. |
| Picos al cierre (RNF-12) | Subastas puede ampliar sus nodos para atender 100 participantes simultáneos. El escaneo asíncrono libera al núcleo de ese trabajo. Las pruebas de carga deben medir también los envíos de ofertas al cierre, que siguen escribiendo en el mismo primario. |
| Seguridad (RNF-02 a RNF-06) | TLS y AES-256 protegen los datos en tránsito y reposo. Los adaptadores concentran permisos de acceso y facilitan probar y parchear dependencias. Cada versión deja evidencia en la bitácora inalterable, exportable al SIEM. Un permiso excesivo en S3 expondría anexos de varios eventos. |
| Plan de salida (RNF-15) | Los adaptadores pueden exportar registros abiertos y archivos originales conservando la relación entre oferta, versión y hash. Hay que conciliar los registros de Subastas con los del núcleo antes de cerrar la entrega en 30 días y certificar el borrado posterior. |

**Ventaja principal.** Las pruebas de las reglas de oferta sobreviven a un cambio de base de datos o de almacenamiento. **Desventaja principal.** Cada integración requiere definir un contrato y probar su adaptador. **Riesgo principal.** Si un módulo consulta tablas ajenas directamente, un cambio de esquema puede romper otro módulo. Las pruebas de arquitectura verifican que los accesos entre módulos pasen por su API.

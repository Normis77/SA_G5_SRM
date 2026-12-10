### Proceso 4: Emisión de órdenes de compra (`p4-orden-compra.bpmn`)

| Atributo | Detalle |
| :--- | :--- |
| **Código y nombre** | P4 - Emisión de órdenes de compra |
| **Requerimientos RFP** | RF-04.15, RF-07.1, RF-07.2, RF-07.6, RF-07.7, RF-07.10, INT-03, INT-04, INT-05, INT-09 |
| **Actores (Carriles)** | Comprador, Aprobador, Sistema, Proveedor |
| **Entradas** | Acta de adjudicación aprobada, Oferta oficial ganadora, ID interno de proveedor, Contrato vigente (si aplica), Plantilla de orden de compra. |
| **Salidas** | Orden de compra emitida, firmada y enlazada al expediente; registro sincronizado en ERP Financiero; notificación enviada al Proveedor; entrada en bitácora inalterable. |
| **Reglas de negocio y excepciones** | 1. Toda orden de compra se genera a partir de una adjudicación válida (RF-04.15). 2. El nivel de aprobación se determina automáticamente según el monto total mediante la tabla de decisión `aprobacion-monto.dmn` (RF-07.6). 3. Si el Aprobador rechaza la orden, debe registrar un motivo obligatorio y el flujo retorna al Comprador para corrección o anulación. 4. Si el Aprobador excede el SLA definido, un evento temporizador no interrumpible dispara recordatorios automáticos. |

### Proceso 5: Recepción de productos en bodega (`p5-recepcion-bodega.bpmn`)

| Atributo | Detalle |
| :--- | :--- |
| **Código y nombre** | P5 - Recepción de productos en bodega |
| **Requerimientos RFP** | RF-06.1, RF-06.2, RF-06.3, RF-06.4, RF-06.5, RF-06.6, RF-07.2, INT-04 |
| **Actores (Carriles)** | Encargado de bodega, Comprador, Sistema, Proveedor |
| **Entradas** | Orden de compra emitida, Bienes físicos entregados por el Proveedor, Catálogo de Productos con clase de tamaño, Mapa de Ubicaciones (8 niveles) y capacidades disponibles. |
| **Salidas** | Documento de Entrega a bodega enlazado a la Orden de compra, Existencias y Kardex actualizados por ubicación, Notificación de recepción al ERP Financiero, Registro de diferencias (si aplica). |
| **Reglas de negocio y excepciones** | 1. La recepción siempre se contrasta contra una Orden de compra válida y permite entregas parciales hasta completar el 100 % (RF-06.6). 2. El sistema sugiere automáticamente ubicaciones compatibles según la clase de tamaño y capacidad; impide asignar una ubicación incompatible sin autorización expresa (RF-06.3, RF-06.4). 3. Los productos pequeños exigen ubicación hasta el nivel 8 (Ubicación exacta), mientras que los voluminosos pueden quedar a nivel de Bodega o Anaquel. 4. Ante faltantes o daños, el flujo escala al Comprador para decidir aceptación con salvedad o rechazo total. |

### Proceso 6: Recepción de facturas (`p6-facturas.bpmn`)

| Atributo | Detalle |
| :--- | :--- |
| **Código y nombre** | P6 - Recepción de facturas |
| **Requerimientos RFP** | RF-02.5, RF-07.2, RF-07.3, RF-07.4, RF-07.5, RF-07.10, INT-03, INT-04, INT-08 |
| **Actores (Carriles)** | Proveedor, Sistema, Comprador, Aprobador, SAT (externo), ERP Financiero (externo) |
| **Entradas** | Archivos de factura electrónica FEL (XML y PDF), Orden de compra, Documento(s) de Entrega a bodega, Tolerancias de conciliación configuradas. |
| **Salidas** | Factura conciliada y vinculada al expediente de compra, Envío de factura aprobada al ERP Financiero para contabilización y pago, Estado de pago sincronizado, Notificación de rechazo o solicitud de ajuste al Proveedor. |
| **Reglas de negocio y excepciones** | 1. Toda carga de archivos pasa por análisis antimalware antes de procesarse (RF-02.5). 2. El sistema extrae automáticamente NIT del emisor, número de autorización FEL, serie, número, montos e IVA, y bloquea facturas duplicadas por número de autorización (RF-07.4). 3. Se valida la autenticidad del DTE contra la SAT (INT-08, RF-07.5). 4. La conciliación a tres vías compara Orden de compra, Entrega a bodega y Factura dentro de tolerancias configurables; si existen diferencias, la factura se bloquea y entra al subproceso de excepción con el Comprador y el Proveedor (RF-07.3). 5. La contabilización y el pago se ejecutan exclusivamente en el ERP Financiero (INT-04). |

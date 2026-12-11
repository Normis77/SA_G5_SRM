### Proceso 1: Inscripción de proveedores (`p1-inscripcion.bpmn`)

| Atributo | Detalle |
| :--- | :--- |
| **Código y nombre** | P1 - Inscripción de proveedores |
| **Requerimientos RFP** | RF-02.1, RF-02.2, RF-02.3, RF-02.4, RF-02.5, RF-02.6, RF-02.7, RF-02.8, RF-02.9, RF-02.10, INT-03 |
| **Actores (Carriles)** | Proveedor, Sistema, Aprobador de proveedores |
| **Entradas** | Invitación de registro o solicitud por autorregistro; datos generales del proveedor (NIT o Registro Internacional); documentos legales, fiscales y bancarios del expediente; categorías (subfamilias) declaradas. |
| **Salidas** | Proveedor activado con `ID interno de proveedor` inmutable y habilitado para eventos; notificación de estado *Observado* para subsanación; registro de rechazo o vencimiento en bitácora inalterable. |
| **Reglas de negocio y excepciones** | 1. El registro puede iniciar por invitación del Comprador o por autorregistro en el Portal de proveedores (RF-02.1). 2. Todo documento cargado pasa por análisis antimalware y validación de formato antes de habilitarse para revisión (RF-02.5); si falla, retorna al Proveedor para nueva carga. 3. El Aprobador de proveedores ejecuta la revisión multinivel del expediente (RF-02.6) con tres posibles resultados: *Aprobado*, *Observado* o *Rechazado*. 4. En estado *Observado*, el Proveedor dispone de un plazo límite (`P15D`) controlado por temporizador de vencimiento; si subsana a tiempo, los archivos pasan nuevamente por análisis antimalware; si vence el plazo, la inscripción se marca como vencida/rechazada en bitácora (RF-02.7, RF-02.9). 5. Al aprobarse, el Sistema asigna el `ID interno de proveedor` inmutable (RF-02.8). |

### Proceso 2: Publicación de eventos (`p2-publicacion.bpmn`)

| Atributo | Detalle |
| :--- | :--- |
| **Código y nombre** | P2 - Publicación de eventos |
| **Requerimientos RFP** | RF-03.1 a RF-03.3, RF-04.1, RF-04.2, RF-04.3, RF-04.4, RF-04.14, INT-03 |
| **Actores (Carriles)** | Comprador, Aprobador, Sistema |
| **Entradas** | Solicitud de compra o necesidad de evento (RFI, RFQ o RFP); plantilla de evento seleccionada; categorías (Familia, Subfamilia, Producto); lista de proveedores aprobados invitados; monto estimado del evento; fecha/hora programada de apertura y cierre. |
| **Salidas** | Evento publicado y visible en el portal en la fecha/hora exacta de apertura; notificaciones enviadas a los proveedores invitados (INT-03); registro de aprobación por monto en bitácora. |
| **Reglas de negocio y excepciones** | 1. El Comprador configura el evento a partir de plantillas y selecciona categorías y proveedores que deben contar con estado aprobado y expediente vigente (RF-04.1, RF-04.2). 2. El Sistema evalúa automáticamente el nivel de aprobación según el monto estimado mediante la tabla de decisión `aprobacion-monto.dmn` (`< Q25,000` = `AUTOMATICA`; `Q25,000 a Q100,000` = `GERENCIA`; `> Q100,000` = `COMITE`). 3. Si el resultado es `AUTOMATICA`, el flujo avanza directo a programación; si requiere `GERENCIA` o `COMITE`, pasa al Aprobador (RF-04.14). 4. Si el Aprobador rechaza la publicación, el flujo retorna al Comprador para ajustar el evento. 5. La apertura automática se ejecuta mediante un temporizador sincronizado con la hora oficial del servidor NTP en zona horaria UTC-6 (RF-04.3). |

### Proceso 3: Adjudicación de eventos (`p3-adjudicacion.bpmn`)

| Atributo | Detalle |
| :--- | :--- |
| **Código y nombre** | P3 - Adjudicación de eventos |
| **Requerimientos RFP** | RF-04.3, RF-04.5, RF-04.6, RF-04.7, RF-04.8, RF-04.9, RF-04.10, RF-04.11, RF-04.12, RF-04.13, INT-03 |
| **Actores (Carriles)** | Proveedor, Sistema, Comprador |
| **Entradas** | Evento abierto para recepción de ofertas; cotizaciones y anexos cargados por los proveedores invitados; criterios de evaluación ponderada configurados; hora oficial del servidor NTP (UTC-6). |
| **Salidas** | Versiones de oferta registradas con acuse de recibo y marca de tiempo NTP; cuadro comparativo con evaluación ponderada; acta de adjudicación (o declaratoria de evento desierto) registrada en bitácora; notificaciones de resultado a participantes. |
| **Reglas de negocio y excepciones** | 1. Durante la ventana abierta, el Proveedor puede cargar múltiples versiones de su cotización; cada carga pasa por análisis antimalware, recibe acuse con marca de tiempo NTP y la última versión vigente antes del cierre se consolida como la oferta oficial (RF-04.5 a RF-04.7). 2. Un temporizador de cierre estricto sincronizado por reloj NTP (UTC-6) bloquea de forma determinista cualquier envío posterior a la hora límite (RF-04.3). 3. Si al cierre no existen ofertas válidas (`cantidadOfertas == 0`), el Sistema declara el evento desierto y notifica a los involucrados (RF-04.12). 4. Si existen ofertas válidas, el Sistema genera el cuadro comparativo con evaluación ponderada (RF-04.8) para que el Comprador seleccione al ganador (RF-04.9, RF-04.10). 5. Confirmada la adjudicación, el Sistema genera el acta, la registra en bitácora inalterable y notifica a los participantes (RF-04.11, INT-03), habilitando el inicio de P4. |

# 2 - CADENA DE VALOR

## 2.1 Diagrama

El diagrama respeta la disposición de Porter: cuatro actividades de soporte en barras horizontales, cinco primarias en la secuencia que sigue el producto hasta el cliente y una cabeza de flecha que representa el margen. Sobre esa estructura se superponen tres capas de información: el propósito de cada actividad en una línea, la cobertura del SRM en módulos RF-01 a RF-08 y los procesos BPMN de la Actividad 3 (P1 a P6). El detalle de procesos clave y sistema habilitador queda en la Tabla 1, para que el diagrama se lea de un vistazo.

![Figura 1](CADENA_DE_VALOR.png)

*Figura 1. Cadena de valor del e-commerce con la cobertura del SRM (RF-01 a RF-08) y los procesos BPMN de la Actividad 3 (P1 a P6). Fuente editable: CADENA_DE_VALOR.drawio.*

## 2.2 Propósito, procesos clave y capacidad habilitadora

En las actividades primarias el valor se crea en una secuencia física: el bien entra con la recepción contra orden de compra (RF-06.6), se almacena y ubica en la jerarquía de ocho niveles (RF-06.1 a RF-06.5), se despacha con evidencia documental, se vende con catálogo y disponibilidad y se atiende al cliente. En las de soporte no hay contacto con el cliente, pero su costo y calidad condicionan a todas las primarias: infraestructura aporta gobierno y control financiero, talento aporta segregación de funciones, tecnología aporta la plataforma y abastecimiento aporta surtido y precio. La Tabla 1 documenta las nueve.

*Tabla 1. Las nueve actividades: propósito, procesos clave y sistema habilitador (requisito 2.2).*

| Actividad | Propósito | Procesos clave | Sistema habilitador | SRM (RF) | BPMN |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Logística de entrada | Recibir del proveedor el bien o servicio correcto, en cantidad, calidad y plazo | Recepción contra OC, control documental, verificación de calidad | WMS + SRM (RF-06.6, RF-07) | RF-02, RF-06, RF-07 | P1, P5 |
| Operaciones y bodegas | Conservar existencias con exactitud, trazabilidad y control de capacidad | Ubicación en 8 niveles, kardex, transferencias, toma física | WMS + SRM (RF-06.1 a RF-06.5) | RF-06 | P5 |
| Logística de salida y entrega | Entregar al cliente en el plazo comprometido, con evidencia documental | Picking, empaque, despacho, entrega, devoluciones | WMS/TMS + SRM (RF-07) | RF-07 | — |
| Marketing y ventas | Generar demanda y conversión con surtido, precio y disponibilidad correctos | Catálogo comercial, campañas, precios, promociones | Tienda en línea + SRM (RF-03, RF-08) | RF-03, RF-08 | — |
| Servicio al cliente | Resolver consultas, garantías y devoluciones con información confiable | Atención, casos, garantías, devoluciones | CRM + SRM (RF-07 expediente) | RF-07 | — |
| Infraestructura de la empresa | Gobierno, finanzas, legal, calidad y control interno | Presupuesto, contratos, cuentas por pagar, auditoría | ERP (INT-04) + SRM (RF-07, DMN por monto) | RF-07 | P4, P6 |
| Gestión del talento | Personal competente y segregación de funciones | Perfiles, capacitación por rol (RI-07), control de acceso | AD/Entra ID (INT-01) + SRM (RF-01.8, RNF-17) | RF-01.8 | — |
| Tecnología y desarrollo | Plataformas, integraciones y datos que habilitan toda la cadena | Arquitectura, CI/CD, INT-01 a INT-09, seguridad, analítica | SRM (núcleo), PostgreSQL, Redis, S3, API REST (RNF-18) | RF-01, RF-08 | — |
| Abastecimiento y relación con proveedores | Sourcing, negociación, contratación y desempeño del proveedor | Alta y aprobación de proveedor, publicación, adjudicación, OC | SRM (RF-02 a RF-08) + ERP y BI | RF-02 a RF-08 | P1 a P4 |

## 2.3 Cobertura del SRM

El SRM no cubre la cadena de punta a punta; la Tabla 2 lo detalla por módulo. Su cobertura es directa en abastecimiento y recepción (RF-02 a RF-07), parcial en infraestructura, marketing, servicio al cliente y logística de salida —allí solo aporta documentos, catálogo y trazabilidad— y habilitador transversal de tecnología y talento (RF-01 y RF-08, transversales por definición).

El margen se genera donde el SRM reduce costo o aumenta valor sin degradar el servicio: ahorro frente al precio de referencia (RF-08.12) y menor tiempo de ciclo en abastecimiento; menos quiebres, reprocesos y merma en la entrada y las bodegas; menos excepciones de factura en infraestructura. La ventaja que sostiene es liderazgo en costo (TCO) con confiabilidad verificable: 99,5 %/99,9 % de disponibilidad (RNF-08), reloj único (RNF-13) y bitácora inalterable (RNF-06).

*Tabla 2. Cobertura del SRM por módulo del RFP (requisito 2.3).*

| Módulo del RFP | Actividades donde actúa | Cobertura | Evidencia |
| :--- | :--- | :--- | :--- |
| RF-01 Autenticación | Todas (transversal); explícita en talento y tecnología | Habilitador | RF-01.8: RBAC por módulo, categoría y evento |
| RF-02 Portal de proveedores | Abastecimiento; logística de entrada | Directa | RF-02.9: solo los aprobados reciben invitaciones |
| RF-03 Categorías | Abastecimiento; marketing y ventas | Directa / parcial | RF-03.8: propone invitados según la categoría |
| RF-04 Eventos | Abastecimiento | Directa | RF-04.3: cierre por reloj NTP; RF-04.14 |
| RF-05 Subastas | Abastecimiento | Directa | RF-05.14: tiempo real; RF-05.16: bitácora |
| RF-06 Operaciones y bodegas | Logística de entrada y bodegas | Directa | RF-06.4 ubicación sugerida; RF-06.6 recepción |
| RF-07 Documentos | Entrada, salida, infraestructura y servicio | Directa / parcial | RF-07.2 vista consolidada; RF-07.3 conciliación |
| RF-08 Reportería | Todas (transversal) | Habilitador | RF-08.12: ahorro y tiempo de ciclo |

## 2.4 Relación con los procesos de la Actividad 3

Los seis procesos BPMN se concentran en la mitad izquierda de la cadena: P1 a P4 en abastecimiento, P5 en la logística de entrada y en bodegas, y P6 en infraestructura, porque la conciliación a tres vías es un control financiero y el pago está fuera del alcance del RFP (sección 2). Se encadenan por fronteras verificables (Tabla 3): P3 entrega la adjudicación a P4, P4 la orden de compra a P5 y P5 el documento de entrega a P6. La logística de salida, marketing y ventas y servicio al cliente no contienen ninguno de los seis: el SRM solo les aporta documentos y datos. Declararlo es una decisión de coherencia; inventar procesos de venta habría exigido requisitos que el RFP no incluye.

*Tabla 3. Mapeo de los seis procesos BPMN a las actividades de la cadena (requisito 2.4).*

| Proceso BPMN | Actividad que lo contiene | Entrada | Salida y frontera |
| :--- | :--- | :--- | :--- |
| P1 Inscripción de proveedores | Abastecimiento | Invitación o autorregistro (RF-02.1) | Proveedor aprobado (RF-02.7) → habilita P2 |
| P2 Publicación de eventos | Abastecimiento | Categorías y proveedores aprobados; aprobación por monto (RF-04.14) | Evento abierto con cierre por NTP (RF-04.3) → P3 |
| P3 Adjudicación de eventos | Abastecimiento | Cierre del evento; última versión = oferta oficial (RF-04.6) | Acta de adjudicación (RF-04.12) → dispara P4 |
| P4 Emisión de órdenes de compra | Abastecimiento → logística de entrada | Adjudicación (RF-04.15) | OC firmada y enviada (RF-07.6) → dispara P5 |
| P5 Recepción de productos en bodega | Logística de entrada + operaciones y bodegas | Orden de compra y entrega del proveedor (RF-06.6) | Documento de entrega y existencias (RF-07) → P6 |
| P6 Recepción de facturas | Infraestructura (finanzas) | Factura FEL (RF-07.4) + OC + entrega | Conciliación a tres vías (RF-07.3) → ERP (INT-04) |

## 2.5 Decisiones de diseño y su justificación

Cada decisión indica qué se descartó y por qué se eligió la alternativa actual. La columna Evidencia permite defenderla sin improvisar si el docente pregunta.

*Tabla 4. Decisiones de diseño de la Actividad 2 y su justificación.*

| # | Decisión | Alternativa descartada | Por qué se decidió así | Evidencia / riesgo evitado |
| :-: | :--- | :--- | :--- | :--- |
| D1 | Modelar la cadena de valor del e-commerce, no la del SRM | Cadena de valor del software (módulos como actividades) | La consigna pide la cadena de una organización con un e-commerce tipo Amazon y ubicar en ella el SRM; una cadena del software confunde el objeto de análisis con la herramienta y no permite mostrar el margen del negocio | Enunciado de la Actividad 2: el SRM debe quedar dentro de la cadena |
| D2 | Usar las nueve actividades genéricas de Porter con los nombres exactos de la consigna | Cadena a medida con 10 a 12 actividades del marketplace | El enunciado enumera esas actividades y la rúbrica evalúa el modelo de Porter; usar otros nombres obliga al docente a reconstruir el mapeo y pierde puntos de notación | Enunciado, requisito 2.1 |
| D3 | Ubicar abastecimiento como actividad de soporte aunque sea el corazón del SRM | Ponerlo como actividad primaria | En Porter, soporte son las actividades que no forman parte del flujo directo al cliente pero sostienen toda la cadena; el marketplace compra para revender, así que su efecto en el cliente es indirecto (costo y surtido). Una actividad de soporte puede ser fuente de ventaja competitiva: ese es el argumento de valor del SRM | Porter (1985). Se compensa con D6: el margen se explica explícitamente |
| D4 | Codificar la cobertura en tres niveles (directa / parcial / habilitador) | Marcado binario cubre / no cubre | El SRM no cubre las nueve actividades por igual. El binario obliga a exagerar (por ejemplo, afirmar que cubre marketing o servicio al cliente, donde solo aporta catálogo y trazabilidad) y crea una incoherencia visible con el alcance del RFP | Criterio de evaluación: coherencia con el RFP |
| D5 | Trazar cada módulo RF-01 a RF-08 a actividades concretas | Lista de módulos en un recuadro lateral | El requisito 2.3 pide señalar qué actividades cubre el SRM; la trazabilidad módulo a actividad es la evidencia y prepara la matriz de la Actividad 4 | Requisito 2.3 |
| D6 | Representar el margen con sus generadores, sin cifras inventadas | Poner un porcentaje de ahorro sin respaldo en el RFP | El RFP no publica un porcentaje de ahorro; una cifra sin fuente es un dato inventado y fácil de cuestionar. El RFP sí define indicadores: RF-08.12 (ahorro frente al precio de referencia y tiempo de ciclo) | RFP sección 12, RF-08.12 |
| D7 | Incluir los códigos P1 a P6 en el propio diagrama y una tabla de fronteras | Explicar la relación con la Actividad 3 solo en prosa | El requisito 2.4 pide cuál actividad contiene a cuál proceso; el código en el diagrama hace la relación verificable de un vistazo y demuestra consistencia entre entregables | Criterio de evaluación: consistencia entre los entregables |
| D8 | Ubicar P6 (facturas) en infraestructura, no en logística de entrada | Poner las facturas en logística de entrada porque llegan con la entrega | La conciliación a tres vías es un control financiero de cuentas por pagar y el pago está fuera del alcance del SRM. La entrega solo aporta un insumo del control; confundir recepción física con control financiero rompe la lectura del proceso | RFP sección 2 (fuera de alcance: contabilización y pago); RF-07.3 |
| D9 | Dejar tres actividades sin proceso BPMN y decirlo explícitamente | Forzar un proceso de venta o de atención para completar el mapeo | Los seis procesos de la Fase 1 son de abastecimiento; inventar un séptimo habría exigido requisitos inexistentes en el RFP y habría roto la trazabilidad con RF-01 a RF-08. Declarar el límite demuestra lectura del alcance | Enunciado de la Actividad 3 (seis procesos); RFP sección 2 |
| D10 | Nombrar todo con el glosario del equipo (roles, módulos, entidades, procesos) | Sinónimos: compras, licitaciones, proveedores | La consistencia terminológica es criterio de evaluación y evita que el informe parezca escrito por seis personas distintas; el glosario ya fija los nombres oficiales | Glosario del grupo; criterio notación y consistencia |
| D11 | Un solo diagrama de una página con leyenda y tres capas | Diagrama en dos páginas o demasiado denso | Debe insertarse en el informe sin reescalar y ser legible impreso; la leyenda elimina la ambigüedad de los colores y las tres capas responden 2.1, 2.3 y 2.4 en un mismo artefacto | Formato exigido para el entregable 2 |
| D12 | Entregar archivo editable, PNG al 200 % y PDF vectorial | Solo PNG | El enunciado exige archivo fuente editable; el PNG a 2x evita pixelado en el informe; el PDF vectorial permite imprimir sin pérdida | Formato exigido para el entregable 2 |
| D13 | Una página de prosa y tablas como anexo | Todo en prosa (3 a 4 páginas) | El formato pide una página de explicación; las tablas son evidencia de detalle y funcionan mejor como anexo | Enunciado: una página de explicación |
| D14 | Usar el dimensionamiento del grupo (1,200 eventos, 150 subastas, 25,000 productos, 4 bodegas) y no cifras nuevas | No dimensionar el diagrama | Es la tabla de supuestos del propio grupo; citar cifras distintas crearía una tercera versión de la verdad dentro del informe | Tabla de supuestos del grupo |
| D15 | Normalizar tildes en la sección | Mantener el estilo sin tildes del glosario | El resto del informe sí usa tildes: mezclar estilos resta en calidad del informe. Se normaliza todo antes del PDF final | Criterio calidad del informe |

## 2.6 Prompts usados con la IA

**Prompt 1:** revisar la fase 1, revisa los dos pdf, que ya esta hecho, a mi me falta la actividad 2, me das una guia para realizarlo de manera correcta.

**Respuesta:**

![Respuesta al prompt 1](prompt1.png)

**Prompt 2:** mira yo hice uno guiandome con tu informacion, pero me quedo duda, es necesario los colores ? o sea como tal siempre lo pide ese diagramad e cadena de valor?

**Respuesta:**

![Respuesta al prompt 2](prompt2.png)

---

# Material de trabajo (no forma parte del documento)

## Verificación antes de publicar

- [ ] Los nueve nombres de actividad coinciden literalmente con los de la consigna (requisito 2.1).
- [ ] Todo módulo citado existe en el glosario (RF-01 a RF-08, INT-01 a INT-09, RNF-xx).
- [ ] Los códigos P1 a P6 coinciden con los nombres de los seis procesos del glosario.
- [ ] Las tres actividades sin proceso BPMN están justificadas en 2.4.
- [ ] El diagrama se lee impreso en A4: ningún texto cortado, solapado ni fuera del marco.
- [ ] La página de explicación no repite lo que ya dicen las tablas.
- [ ] La sección declara explícitamente qué no cubre el SRM.
- [ ] La tabla de decisiones (2.5) no menciona archivos internos del repositorio ni borradores.
- [ ] El diagrama no tiene identificadores mal formados (RF-01-08, INT-01 A IN-09) ni palabras sin tilde.

## Correcciones aplicadas al resultado de la IA (para el anexo de uso de IA del informe)

| Qué propuso la IA | Qué se corrigió | Por qué |
| :--- | :--- | :--- |
| Diagrama denso con propósito, procesos y habilitador en cada casilla | Se redujo a nombre + propósito + RF + BPMN; el detalle pasó a la Tabla 1 | Legibilidad: el diagrama debía leerse de un vistazo |
| Cifra de ahorro del 8 % al 12 % dentro del diagrama | Se quitó del diagrama y se dejó solo el indicador del RFP (RF-08.12) | El RFP no publica esa cifra: no era defendible |
| P6 (facturas) ubicado en logística de entrada | Se movió a infraestructura | La conciliación a tres vías es un control financiero, no una recepción física |
| Primer borrador con "logística interna" y "logística externa" | Se cambiaron por "logística de entrada" y "logística de salida y entrega" | Son los nombres que fija la consigna |

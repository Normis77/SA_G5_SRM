# Gestión de servicios de TI en un holding · SKMS/CMS Holding SRM
## Informe integrado Fase 2 · Grupo 5

**Universidad de San Carlos de Guatemala**  
**Facultad de Ingeniería · Curso Software Avanzado**  
**Fecha:** 17 de diciembre de 2026  
**Repositorio:** https://github.com/Normis77/SA_G5_SRM  
**Libro fuente de verdad:** `Fase2/SA_G5_SKMS_CMS_Holding_SRM.xlsx`

---

## Portada · Integrantes del Grupo 5

| No. | Nombre completo | Carnet | 
|---:|---|---|
| 1 | Carlos Sebastian del Cid Ramirez | 202300625 | 
| 2 | Miguel Angel Kanek Balan Velasco | 202300765 | 
| 3 | Ottoniel Fabricio Vásquez Pineda | 202307820 | 
| 4 | Norma Elizabeth Canú Xico | 202300768 | 
| 5 | Brayan Emanuel Garcia | 202300848 | 
| 6 | Diego Alejandro Vazquez | 202300638 | 

---

## 1. Resumen ejecutivo

El Holding Group está integrado por **Empresa Tecnológica, S.A.**, que opera y da soporte a la plataforma SRM, y **Empresa de Negocio, S.A.**, que dirige el abastecimiento y consume el servicio. Los proveedores comerciales usan el portal como usuarios externos.

La Fase 2 construye un sistema de gestión de servicios basado en:

- Los ocho módulos del RFP: **RF-01 Autenticación, RF-02 Portal de proveedores, RF-03 Categorías, RF-04 Eventos, RF-05 Subastas, RF-06 Operaciones y bodegas, RF-07 Documentos y RF-08 Reportería**.
- Los seis procesos BPMN de Fase 1: inscripción de proveedores, publicación de eventos, adjudicación, emisión de órdenes de compra, recepción en bodega y recepción/conciliación de facturas.
- Las integraciones del RFP, en especial **INT-04 ERP financiero**, y los requisitos no funcionales **RNF-08 disponibilidad, RNF-09 continuidad, RNF-12 picos de carga y RNF-13 reloj único**.

El entregable principal es un **libro Excel único** con:

- Catálogo de servicios por capa.
- Catálogo de aplicaciones y matriz servicio–aplicación–módulo RF.
- CMDB con elementos de configuración, relaciones dirigidas, vínculos CMS, vista de impacto y gobernanza.
- SKMS con artículos indexados y vinculados.
- Prácticas ITIL, casos ITIL y evidencia de dos escenarios.
- Hojas de control: `Insumos_Fase1`, `Supuestos`, `Decisiones`, `Anexo_IA`, `Vista_Capas_Integrada`, `Gobernanza_CMS`, `Evidencia_Escenarios`, `Validación` y `Listas`.

La vista integrada de las cuatro capas se construye en `Vista_Capas_Integrada` a partir de `Vínculos CMS`, `Servicios`, `Elementos CI` y `Relaciones CI`. El informe explica cómo se usa y cita la evidencia de los escenarios.

---

## 2. Alcance y cumplimiento del enunciado

| Requisito de la tarea | Evidencia en el libro | Estado |
|---|---|---|
| 12+ servicios, mínimo 3 por capa | Hoja `Servicios`, 16 servicios `SER-001` a `SER-016` | Cumplido |
| Fichas completas con resultado, proveedor, consumidor, dueño, horario, criticidad, canal, métrica, objetivo, ventana, estado y referencia RFP | Hoja `Servicios` | Cumplido |
| Dependencias entre servicios | Hoja `Dependencias servicios` | Cumplido |
| 6+ aplicaciones | Hoja `Aplicaciones`, 14 aplicaciones `APP-001` a `APP-014` | Cumplido |
| Matriz RF-01 a RF-08 ↔ servicio ↔ aplicación | Hoja `Servicio aplicación`, 50 filas; cobertura 8/8 | Cumplido |
| 16+ CI de 4 clases | Hoja `Elementos CI` | Cumplido |
| 15+ relaciones CI dirigidas y tipificadas | Hoja `Relaciones CI`; tipos definidos en `DEC-009` | Cumplido |
| Vista CMS desde servicio hacia aplicaciones, CI y dependencias | Hoja `Consulta CMS` y `Vista_Capas_Integrada` | Cumplido |
| Bitácora de casos operativos | Hojas `Casos ITIL`, `Vista impacto CMS`, `Evidencia_Escenarios` | Cumplido |
| Gobernanza CMS: quién aprueba, actualiza y verifica | Hoja `Gobernanza_CMS` | Cumplido |
| Validación de duplicados y referencias inexistentes | Hoja `Validación` | Documentado; consolidar estado final |
| 6+ artículos SKMS indexados y vinculados | Hoja `Conocimiento SKMS`, `Vínculos SKMS` | Cumplido |
| 8 prácticas ITIL | Hoja `Prácticas ITIL` | Cumplido |
| Escenario de incidente en cierre de licitación | `ESC-001`, `CAS-001` a `CAS-005`, 8 pasos con evidencia | Cumplido |
| Escenario de cambio en integración ERP | `ESC-002`, `CAS-006` a `CAS-010`, 8 pasos con evidencia | Cumplido |
| Informe breve con responsabilidades, supuestos y evidencia | Este documento | Cumplido |
| Anexo de prompts y correcciones de IA | Hoja `Anexo_IA` y sección 15 | Cumplido |

---

## 3. Reparto de responsabilidades

La división se hizo por **productos y hojas**, no por las cinco actividades del enunciado. Cada hoja tiene un dueño y un revisor. El Rol 1 no reescribe el contenido de otros: consolida, valida y devuelve errores al dueño.

| Rol Fase 2 | Responsabilidad principal | Hojas que posee | Revisor |
|---|---|---|---|
| Rol 1 · Integrador / validador | Libro único, IDs, validaciones, vista de cuatro capas, informe y anexo IA | `Insumos_Fase1`, `Supuestos`, `Decisiones`, `Anexo_IA`, `Vista_Capas_Integrada`, `Validación` | Rol 6 |
| Rol 2 · Catálogo de servicios | Servicios y dependencias | `Servicios`, `Dependencias servicios` | Rol 3 |
| Rol 3 · Aplicaciones y matriz RF | Aplicaciones y matriz servicio–aplicación–módulo | `Aplicaciones`, `Servicio aplicación` | Rol 2 |
| Rol 4 · CMDB y CMS | CI, relaciones, vínculos, impacto y gobernanza | `Elementos CI`, `Relaciones CI`, `Vínculos CMS`, `Vista impacto CMS`, `Consulta CMS`, `Gobernanza_CMS` | Rol 3 |
| Rol 5 · SKMS | Conocimiento y vínculos | `Conocimiento SKMS`, `Vínculos SKMS` | Rol 6 |
| Rol 6 · ITIL y escenarios | Prácticas, casos, flujo y evidencia | `Prácticas ITIL`, `Casos ITIL`, `Evidencia_Escenarios`, `Flujo_ITIL` | Rol 4 y Rol 5 |

Regla de cierre: ningún artefacto se considera terminado sin revisión cruzada registrada en `Validación` o `Decisiones`.

---

## 4. Insumos tomados de Fase 1

La hoja `Insumos_Fase1` resume lo necesario para no contradecir la arquitectura anterior. No se copia todo el informe de Fase 1.

| Tipo | IDs / referencias | Uso en Fase 2 |
|---|---|---|
| Módulos | RF-01 a RF-08 | Matriz `Servicio aplicación` |
| Procesos | P1 a P6 | Servicios de negocio y escenarios |
| Roles | Proveedor, Comprador, Aprobador, Bodega, Área solicitante, Administrador, Auditor | Dueños, responsables y actores |
| RNF | RNF-08, RNF-09, RNF-12, RNF-13 | SLO, continuidad, picos y reloj único |
| Integración | INT-04 ERP financiero | Escenario de cambio y conciliación |
| Aplicaciones / componentes | srm-core, srm-subastas, portal web, API REST, WMS, ERP, SAT/FEL, firma electrónica, SIEM, BI, BPM, Active Directory, Google, correo/SMS | Catálogo de aplicaciones y CI |
| Infraestructura | PostgreSQL primario y réplica, Redis, S3, NTP | CI de infraestructura y relaciones |
| Decisión base | Monolito modular hexagonal con subastas desacoplado; Multi-AZ; NTP UTC-6 | Coherencia con Fase 1 |

---

## 5. Supuestos y pendientes

### 5.1 Supuestos principales

| ID | Supuesto | Impacto |
|---|---|---|
| SUP-001 | Horario de soporte de servicios de negocio: L-V 8:00–18:00; críticos 24x7 | Ventana de medición y criticidad |
| SUP-002 | Servicios de plataforma se miden 24x7 | SLO y ventana de medición |
| SUP-003 | El ERP financiero es el sistema de registro para conciliación INT-04 | Dependencia de servicios de negocio |
| SUP-004 | La fecha de verificación de CI se actualiza al menos una vez al mes | Gobernanza CMS |
| SUP-005 | Los artículos SKMS usados en escenarios deben estar Vigentes antes de la entrega | Validación SKMS |
| SUP-006 | Ambientes: Producción, Staging, Desarrollo y DR | Catálogo de aplicaciones y CI |
| SUP-007 | Los valores entre corchetes son propuestos por el grupo y no datos del RFP | Trazabilidad |
| SUP-008 | Los IDs `REF-` de `Insumos_Fase1` no se usan como IDs de Servicios, Aplicaciones, CI o SKMS | Evita confusión |
| SUP-009 | `APP-001` a `APP-012` son definitivos; Rol 3 agrega `APP-013` Google y `APP-014` Correo/SMS | CMS y matriz |
| SUP-010 | Versiones de CI ficticias salvo donde Fase 1 define configuración | `Elementos CI` y ESC-002 |
| SUP-011 | Fechas, horas y tiempos de ESC-001 y ESC-002 son ficticios de demostración | `Casos ITIL` y evidencia |
| SUP-012 | `CI-019` interfaz WMS se ejecuta en `CI-001` srm-core | Relaciones y dependencias de SER-015 |

### 5.2 Pendientes

| ID | Pendiente | Responsable |
|---|---|---|
| PEND-001 | Política para extender cierre de licitación tras incidente | Rol 5 / Rol 6 |
| PEND-002 | Versión de PostgreSQL y broker de mensajes | Rol 4 |
| PEND-003 | Intervalo de reintento y acuerdo de nivel SAT/FEL | Rol 5 |
| PEND-004 | Numeración INT-01 a INT-03 no coincide entre secciones de Fase 1 | Rol 3 / Rol 4 |
| PEND-005 | Umbrales y mecanismo de autoescalado de nodos de subastas | Rol 5 / Rol 6 |

---

## 6. Decisiones de diseño

| ID | Decisión | Justificación |
|---|---|---|
| DEC-001 | Prefijos `SER-`, `APP-`, `CI-`, `REL-CI-`, `VIN-`, `IMP-`, `KB-`, `CAS-`, `ITIL-`, `VAL-`, `SUP-`, `PEND-`, `DEC-`, `ESC-` | Trazabilidad y evita duplicados |
| DEC-002 | Un solo libro Excel como fuente de verdad | Evita versiones paralelas |
| DEC-003 | Capas exactas: Plataforma tecnológica, Arquitectura de datos, Arquitectura de aplicaciones, Arquitectura de negocio | Exigencia de la plantilla |
| DEC-004 | Fechas en formato `dd/mm/aaaa` | Uniformidad |
| DEC-005 | Relaciones CI tipificadas | Sentido explícito |
| DEC-006 | `ESC-001` incidente y `ESC-002` cambio ERP | Trazabilidad con `Casos ITIL` |
| DEC-007 | `Vista_Capas_Integrada` se deriva de `Vínculos CMS`, `Relaciones CI` y catálogos | Evita contradicciones |
| DEC-008 | Ningún artefacto se cierra sin revisión cruzada | Control de calidad |
| DEC-009 | Sentido de relaciones: “A depende de B”, “A se ejecuta en B”, “A usa B”, “A replica a B”, “A se conecta con B” | El impacto se propaga del destino al origen en depende de, se ejecuta en y usa |
| DEC-010 | `Consulta CMS` parte de un servicio y se alimenta de `Vínculos CMS`, `Relaciones CI` y `Dependencias servicios`; `Vista impacto CMS` conserva casos fijos | Consulta reproducible |
| DEC-011 | Escenarios con datos ficticios marcados `[ficticio]`; configuración tomada de Fase 1 | Lo pide el enunciado |

---

## 7. Vista integrada de las cuatro capas

La hoja `Vista_Capas_Integrada` permite partir de un servicio y localizar:

1. La capa del servicio.
2. La aplicación que lo sostiene.
3. El CI vinculado.
4. La clase del CI.
5. La relación o dependencia.
6. El impacto y la evidencia.

La vista se alimenta de `Vínculos CMS`, `Servicios`, `Elementos CI` y `Relaciones CI`. No se llena a mano al inicio; se deriva de los vínculos ya registrados.

Ejemplo de recorrido:

| Servicio | Aplicación | CI | Relación | Impacto |
|---|---|---|---|---|
| `SER-008` | `APP-001` srm-core | `CI-008` Redis | `CI-008` es dependencia de `CI-001` | Alta latencia y errores al enviar ofertas en cierre |
| `SER-009` | `APP-006` ERP financiero | `CI-015` interfaz ERP | `CI-015` usa `CI-005`, `CI-013`, `CI-020` | Afecta conciliación y servicios dependientes |
| `SER-015` | `APP-005` WMS | `CI-019` interfaz WMS | `CI-019` se ejecuta en `CI-001` | Recepción y existencias |



![Vista de capas integradas de Fase 1 como referencia de coherencia](evidencia/05_Capas_integradas.png)

*Figura 1. Vista de capas integradas de Fase 1, usada como referencia de coherencia entre negocio, aplicación, datos y tecnología.*

---

## 8. Catálogo de servicios

La hoja `Servicios` contiene **16 servicios** (`SER-001` a `SER-016`) y cumple el mínimo de **3 servicios por capa**:

- Plataforma tecnológica.
- Arquitectura de datos.
- Arquitectura de aplicaciones.
- Arquitectura de negocio.

Cada ficha registra:

| Campo | Contenido |
|---|---|
| ID servicio | `SER-xxx` |
| Capa | Una de las cuatro capas exactas |
| Nombre | Nombre del servicio |
| Resultado esperado | Qué obtiene el consumidor |
| Proveedor | Empresa Tecnológica, S.A. |
| Consumidor | Empresa de Negocio, S.A. / Proveedor / área interna |
| Dueño | Rol responsable |
| Horario | Ventana de operación |
| Criticidad | Alta / Media / Baja |
| Canal de solicitud o soporte | Portal, API, mesa de ayuda, correo |
| Métrica | Indicador medible |
| Objetivo | Meta medible |
| Ventana de medición | Mensual, por evento, 24x7 |
| Estado | Propuesto / En revisión / Aprobado / Obsoleto |
| Referencia RFP | RF / RNF / INT |

Ejemplos de objetivos medibles usados:

- Disponibilidad mensual ≥ 99.5 % y ≥ 99.9 % en cierres y subastas (`RNF-08`).
- Tiempo de alta de proveedor ≤ 5 días hábiles.
- Registro de oferta ≤ 3 s p95 en cierre (`RNF-12`).
- Conciliación de factura sin diferencias dentro de la ventana definida.

Las relaciones entre servicios se registran en `Dependencias servicios` con tipos claros: **depende de, consume, habilita, soporta**. Cada relación tiene justificación y usa IDs, no nombres.

---

## 9. Catálogo de aplicaciones y matriz RF

### 9.1 Aplicaciones registradas

La hoja `Aplicaciones` contiene **14 aplicaciones**. Los módulos RF-01 a RF-08 **no** se registran como aplicaciones: van en la columna `ID módulo RF` de `Servicio aplicación`.

| ID | Aplicación | Tipo | Grupo | Referencia RFP |
|---|---|---|---|---|
| APP-001 | srm-core — plataforma SRM (monolito modular) | Interna | Empresa Tecnológica + Empresa de Negocio | RF-01 a RF-08; RNF-18 |
| APP-002 | srm-subastas — motor de subastas | Interna (servicio desacoplado) | Empresa Tecnológica | RF-05; RNF-12; RNF-13 |
| APP-003 | Portal web de proveedores y usuarios internos | Interna (interfaz) | Empresa Tecnológica | RF-02, RF-04, RF-05, RF-06, RF-07; RNF-19 |
| APP-004 | API REST de integración (OpenAPI) | Contrato de interfaz | Empresa Tecnológica | RNF-18; INT-01 a INT-09 |
| APP-005 | WMS — gestión de bodegas y existencias | Interna (bodega) | Empresa de Negocio | RF-06 |
| APP-006 | ERP financiero | Externa | Tercero (INT-04) | INT-04; RF-07.3; SUP-003 |
| APP-007 | SAT / FEL — factura electrónica en línea | Externa | Tercero (SAT) | RF-02.2, RF-07.4, RF-07.5; INT-08 |
| APP-008 | Firma electrónica avanzada | Externa | Tercero (INT-09) | RF-07.7; INT-09 |
| APP-009 | SIEM — monitoreo de seguridad | Externa | Tercero (INT-07) | RNF-06; RF-01.11; INT-07 |
| APP-010 | BI — almacén de datos y reportería | Externa (analítica) | Tercero (INT-06) | RF-08.4, RF-08.5; INT-06 |
| APP-011 | BPM corporativo | Externa | Tercero (INT-05) | RF-04.14; RF-07.6; INT-05 |
| APP-012 | Active Directory / Microsoft Entra ID | Externa (directorio) | Tercero (INT-01) | RF-01.2, RF-01.9; INT-01 |
| APP-013 | Google — proveedor de identidad | Externa (IdP) | Tercero (INT-02) | RF-01.1, RF-01.7; INT-02 |
| APP-014 | Correo y SMS — notificaciones | Externa (mensajería) | Tercero (INT-03) | RF-01.5, RF-02.12; INT-03 |

Todas en estado **Activa**. Ambientes según `SUP-006`: Producción, Staging, Desarrollo y DR. Los sistemas externos reflejan el ambiente del contrato.

`APP-013` y `APP-014` se agregaron porque el RFP exige INT-02 e INT-03. Quedan sin vínculos CMS; si el Rol 4 las requiere en la CMDB, debe agregar sus CI y vínculos.

### 9.2 Matriz servicio–aplicación–módulo RF

La hoja `Servicio aplicación` contiene **50 filas**. Todos los servicios `SER-001` a `SER-016` tienen al menos una aplicación. La columna `ID módulo RF` nombra el módulo cuando la aplicación lo implementa; `N/A — transversal` se usa cuando la aplicación es plataforma, portal o extremo de integración.

Cobertura de los ocho módulos:

| Módulo | Servicios donde aparece | Aplicación principal |
|---|---|---|
| RF-01 Autenticación | SER-007, SER-001 | APP-001, APP-012, APP-013, APP-004 |
| RF-02 Portal de proveedores | SER-011, SER-004, SER-005, SER-001, SER-002 | APP-001, APP-003, APP-014 |
| RF-03 Categorías | SER-004, SER-012, SER-001, SER-002 | APP-001 |
| RF-04 Eventos | SER-008, SER-012, SER-013, SER-014, SER-003, SER-005, SER-001, SER-002 | APP-001, APP-003, APP-011 |
| RF-05 Subastas | SER-010, SER-013, SER-003, SER-001, SER-002 | APP-002, APP-003 |
| RF-06 Operaciones y bodegas | SER-015, SER-001, SER-002 | APP-001, APP-005, APP-003 |
| RF-07 Documentos | SER-016, SER-009, SER-014, SER-005, SER-001, SER-002 | APP-001, APP-003, APP-007, APP-008 |
| RF-08 Reportería | SER-006, SER-001, SER-002 | APP-001, APP-010, APP-004 |

**Resultado: RF-01 a RF-08, 8/8 cubiertos.** Cada módulo aparece en su servicio de negocio y en los servicios transversales de plataforma y respaldo.

Vínculos por aplicación: srm-core 15, srm-subastas 5, Portal web 8, API REST 3, WMS 1, ERP financiero 5, SAT/FEL 1, Firma electrónica 1, SIEM 2, BI 1, BPM 3, Active Directory 1, Google 1, Correo/SMS 1.

---

## 10. CMDB y CMS

### 10.1 Elementos de configuración

La hoja `Elementos CI` registra **16+ CI de 4 clases**. Cada CI tiene:

| Campo | Contenido |
|---|---|
| ID CI | `CI-xxx` |
| Nombre | Nombre del elemento |
| Clase | Componente de aplicación, instancia de base de datos, servicio de infraestructura, interfaz |
| Versión o configuración | Versión, configuración o parámetro |
| Ambiente | Producción, Staging, Desarrollo, DR |
| Estado | Activo, En mantenimiento, Planificado, Retirado |
| Responsable | Rol responsable |
| Criticidad | Alta / Media / Baja |
| Fecha de verificación | `dd/mm/aaaa` |
| Referencia RFP | RF / RNF / INT |

CI citados en los escenarios:

- `CI-008` Redis, afectado en `ESC-001`.
- `CI-015` interfaz ERP `INT-04`, cambia de `v1.2.0` a `v1.3.0` en `ESC-002`.
- `CI-005`, `CI-013`, `CI-020` dependencias de `CI-015`.
- `CI-019` interfaz WMS, se ejecuta en `CI-001` según `SUP-012`.

### 10.2 Relaciones CI

La hoja `Relaciones CI` registra **15+ relaciones dirigidas y tipificadas**. El sentido se define en `DEC-009`:

| Tipo | Significado | Propagación de impacto |
|---|---|---|
| A depende de B | Si B falla, A deja de funcionar | Desde B hacia A |
| A se ejecuta en B | A está desplegado sobre B | Desde B hacia A |
| A usa B | A invoca a B para una función; la falla de B degrada a A | Desde B hacia A |
| A replica a B | A envía copia de datos a B; B es copia secundaria; su falla no detiene a A | No detiene A |
| A se conecta con B | A y B se comunican por red o interfaz sin depender uno de otro para ejecutarse | No bloquea por sí solo |

Ejemplos:

- `CI-019` se ejecuta en `CI-001` (WMS sobre srm-core).
- `CI-015` usa `CI-005`, `CI-013`, `CI-020` (interfaz ERP con dependencias).
- `CI-008` es dependencia de `CI-001` (Redis para srm-core).

### 10.3 Vínculos CMS

La hoja `Vínculos CMS` conecta servicio, aplicación y CI, con función del CI y fuente de verificación. Los IDs `APP-001` a `APP-012` usados en CMS coinciden con el catálogo de aplicaciones. `APP-013` y `APP-014` no tienen vínculos CMS al cierre de esta entrega.

### 10.4 Vista de impacto CMS

La hoja `Vista impacto CMS` contiene casos fijos con:

- ID caso `IMP-xxx`.
- CI inicial.
- CI dependiente.
- Aplicación afectada.
- Servicio afectado.
- Impacto.
- Responsable.
- Ruta o evidencia.

Casos citados:

- `IMP-011` a `IMP-015` para el cambio de `CI-015` en `ESC-002`.
- Casos asociados a `CI-008` en `ESC-001`.

### 10.5 Consulta CMS

La hoja `Consulta CMS` parte de un servicio y se alimenta solo de `Vínculos CMS`, `Relaciones CI` y `Dependencias servicios`. `Vista impacto CMS` conserva casos fijos con su ruta. Esta separación queda en `DEC-010`.

### 10.6 Gobernanza CMS

| Actividad | Rol responsable | Cuándo | Evidencia | Registro |
|---|---|---|---|---|
| Alta de CI | Rol 4 | Al crear o descubrir un CI | Fila en `Elementos CI` con fecha de verificación | `Elementos CI` |
| Aprobación de cambio | Rol 1 | Antes de ejecutar cambio | Registro de cambio aprobado y plan de reversión | `Casos ITIL` / `Decisiones` |
| Actualización de CI | Rol 4 | Después de cambio aprobado | Versión/configuración actualizada y fecha | `Elementos CI` |
| Verificación periódica | Rol 4 | Mensual | Fecha de verificación y fuente | `Elementos CI` |
| Baja de CI | Rol 4 | Al retirar componente | Estado Retirado y justificación | `Elementos CI` |
| Revisión de relaciones | Rol 4 | Al cambiar dependencia | Fila en `Relaciones CI` con justificación | `Relaciones CI` |
| Actualización de vínculos CMS | Rol 4 | Al cambiar servicio, app o CI | Fila en `Vínculos CMS` y fuente de verificación | `Vínculos CMS` |
| Auditoría de duplicados y referencias | Rol 1 | Antes de entrega y en cada cierre | Resultado en `Validación` | `Validación` |

---

## 11. Base de conocimiento SKMS

La hoja `Conocimiento SKMS` registra **6+ artículos** con:

| Campo | Contenido |
|---|---|
| ID artículo | `KB-xxx` |
| Título | Nombre del artículo |
| Tipo | Procedimiento operativo, solución temporal, lección aprendida |
| Palabras clave | Índice de búsqueda |
| Síntomas o contexto | Cuándo se usa |
| Pasos o decisión | Qué hacer |
| Alcance | Servicios, CI o módulos |
| Fuente | RFP, Fase 1, caso operativo |
| Propietario | Rol responsable |
| Estado | Borrador, Vigente, En revisión, Obsoleto |
| Fecha de revisión | `dd/mm/aaaa` |
| Archivo asociado | Enlace o nombre de archivo |

Artículos citados en escenarios:

| Artículo | Uso | Estado |
|---|---|---|
| `KB-001` | Respuesta al incidente de cierre de licitación; pausa de reportes BI y cargas masivas por saturación de Redis | Vigente |
| `KB-003` | Respuesta al incidente; pausa de cargas masivas y verificación de Redis | Vigente |
| `KB-004` | Revisión del cambio de integración ERP `INT-04` | Vigente |
| `KB-007` | SAT/FEL; intervalo de reintento y acuerdo de nivel | En revisión por `PEND-003` |

La hoja `Vínculos SKMS` relaciona cada artículo con al menos un servicio o CI. No se dejan artículos sin vínculo. Los artículos usados en `ESC-001` y `ESC-002` están en estado **Vigente** al cierre.

---

## 12. Prácticas ITIL

La hoja `Prácticas ITIL` contiene las ocho prácticas. Cada una registra disparador, responsable, registro producido, criterio de verificación y escalamiento, incluyendo terceros.

| # | Práctica | Disparador | Responsable | Registro producido | Criterio de verificación | Escalamiento |
|---:|---|---|---|---|---|---|
| 1 | **Gestión del catálogo de servicios** | Alta, cambio o retiro de un servicio; cambio en módulo/aplicación que lo sostiene | Dueño del servicio (Empresa Tecnológica), con validación del Jefe de compras (Empresa de Negocio) si cambia el resultado de negocio | Fila en `Servicios`, `Dependencias servicios`, `Servicio aplicación` y `Decisiones` | Validación sin IDs duplicados ni referencias inexistentes; ficha completa con objetivo medible; revisión trimestral `[propuesto]` | Gerencia de TI (Empresa Tecnológica) y comité de servicios con Empresa de Negocio |
| 2 | **Gestión de niveles de servicio** | Cierre mensual de medición o incumplimiento de objetivo (p. ej. disponibilidad `< 99.5 %`, `RNF-08`) | Gestor de niveles de servicio (Empresa Tecnológica) y dueño de cada servicio | Informe mensual de objetivos vs. medición y acciones de mejora; casos `CAS` | Métrica comparada contra el objetivo de `Servicios` y desviación explicada | Dueño del servicio; si se incumple 2 meses seguidos `[propuesto]`, Gerencia de TI y Empresa de Negocio |
| 3 | **Gestión de solicitudes** | Solicitud de proveedor o usuario interno (alta de acceso, cambio de rol, credenciales, información) | Mesa de servicios TI (Empresa Tecnológica); aprobación de Jefe de admin. de proveedores o jefe del área solicitante | Caso `CAS` de tipo solicitud con aprobación y fecha de atención | Solicitante confirma atención y permiso registrado en bitácora (`RNF-06`) | Responsable de seguridad e identidad digital; **terceros:** Active Directory / Google |
| 4 | **Gestión de incidentes** | Alerta de monitoreo o reporte de usuario sobre servicio degradado/caído (p. ej. cierre de licitación) | Mesa de servicios TI y Administrador de plataforma (Empresa Tecnológica); Jefe de compras decide sobre el evento (Empresa de Negocio) | Caso `CAS` de incidente con servicio, CI, prioridad, hora, artículo SKMS y restauración | Servicio restablecido y comprobado con prueba; tiempo frente a `RNF-08` y `RNF-09` | **Terceros:** AWS (infraestructura), ERP financiero (`INT-04`), SAT/FEL (`INT-08`), firma electrónica (`INT-09`) |
| 5 | **Gestión de problemas** | Incidente de prioridad alta o repetido, o riesgo detectado al revisar incidentes | Gestor de problemas (Empresa Tecnológica) con responsable técnico del CI afectado | Registro de problema (`CAS`) con causa raíz, error conocido y acción correctiva; artículo SKMS actualizado | Causa raíz documentada y sin repetición del incidente en 30 días `[propuesto]`; cambio solicitado si aplica | Proveedor del componente o nube (**AWS**) si la causa está fuera del SRM |
| 6 | **Habilitación del cambio** | Solicitud de cambio (p. ej. nueva versión de interfaz con ERP `INT-04`) | Solicitante (Resp. integraciones), Aprobador de cambios (Empresa Tecnológica) y aprobación de negocio (Empresa de Negocio) | Solicitud de cambio (`CAS`) con dependencias, impacto, ventana, aprobación y plan de reversión | Dependencias consultadas en CMS, aprobación registrada, verificación posterior y CI actualizado | Comité de cambios; **terceros:** equipo ERP financiero (`INT-04`), SAT/FEL o firma electrónica |
| 7 | **Gestión de la configuración del servicio** | Cambio aprobado ejecutado, descubrimiento de CI nuevo, baja o verificación mensual | Gestor de configuración (Empresa Tecnológica) y responsable del CI según `Gobernanza_CMS` | Actualización de `Elementos CI`, `Relaciones CI` y `Vínculos CMS` con versión y fecha de verificación | Fecha de verificación vigente, sin IDs duplicados ni referencias inexistentes (`Validación`) y vistas CMS coherentes | Responsable del CI; **terceros** si el CI pertenece a AWS u otro proveedor |
| 8 | **Gestión del conocimiento** | Cierre de incidente, problema o cambio; revisión periódica; artículo desactualizado | Propietario del artículo (Empresa Tecnológica) con revisión del dueño del servicio | Artículo nuevo o revisado en `Conocimiento SKMS` con vínculos en `Vínculos SKMS` y fecha de revisión | Artículo en estado `Vigente`, vinculado a servicio o CI, con fecha de revisión posterior al caso origen | Dueño del servicio si el artículo no se revisa en plazo |

### 12.1 Flujo inter-empresas y escalamiento a terceros

El flujo completo entre **Empresa de Negocio, S.A.**, **Empresa Tecnológica, S.A.** y los **terceros externos** está documentado en la hoja `Flujo_ITIL` y representado en el siguiente diagrama:

![Flujo inter-empresas ITIL y escalamiento a terceros](evidencia/flujo_itil_holding.png)

*Figura 2. Flujo inter-empresas ITIL y escalamiento a terceros. Fuente editable en `Fase2/evidencia/flujo_itil_holding.dot`.*

---

## 13. Escenarios de demostración

### 13.1 ESC-001 · Incidente durante cierre de licitación

**Referencias:** `RNF-08`, `RNF-12`.  
**Contexto `[ficticio]`:** 14:48 del 14/12/2026, 12 minutos antes del cierre de licitación, el monitoreo detecta latencia `p95 > 3 s` y errores al enviar ofertas.

**Servicio afectado:** `SER-008`.  
**CI afectado:** `CI-008` Redis.  
**Servicios dependientes:** `SER-013` adjudicación, `SER-010` subastas, `SER-007`.  
**Responsable:** Mesa de servicios TI y Administrador de plataforma; Jefe de compras decide sobre el evento.  
**Artículos SKMS:** `KB-001`, `KB-003`.

**Separación restauración inmediata vs investigación de causa:**

1. **Restauración inmediata (`CAS-001`, `CAS-002`, `CAS-003`):** recuperar `SER-008` antes del cierre mediante `KB-001` y `KB-003`; pausa de reportes BI y cargas masivas por saturación en Redis `CI-008`; oferta de prueba aceptada a las 15:10, **22 minutos** de restauración; protege `SER-013` y `SER-010`.
2. **Investigación de causa raíz (`CAS-004`):** abierta después en Gestión de problemas para analizar dimensionamiento de Redis ante picos de cierre (`RNF-12`) y proponer cambio de capacidad.
3. **Actualización de conocimiento (`CAS-005`):** revisión de `KB-001` y `KB-003` el 16/12/2026, estado `Vigente`.

**Paso 1 · Detectar y registrar el incidente (`CAS-001`)**

![ESC-001 paso 1: registro del incidente CAS-001](evidencia/ESC-001_paso01.png)

*Figura 3. Registro del incidente `CAS-001` en `Casos ITIL`.*

**Paso 2 · Identificar servicio `SER-008` y CI `CI-008`**

![ESC-001 paso 2: consulta CMS desde SER-008](evidencia/ESC-001_paso02.png)

*Figura 4. Consulta CMS desde `SER-008`; muestra `CI-008` como CI afectado.*

**Paso 3 · Identificar servicios dependientes**

![ESC-001 paso 3: servicios dependientes de SER-008](evidencia/ESC-001_paso03.png)

*Figura 5. Servicios dependientes `SER-013`, `SER-010`, `SER-007` y vista de impacto de `CI-008`.*

**Paso 4 · Identificar dueño y responsable de restauración**

![ESC-001 paso 4: dueño del servicio y responsable](evidencia/ESC-001_paso04.png)

*Figura 6. Dueño del servicio y responsable de restauración según `Servicios` y `Casos ITIL`.*

**Paso 5 · Localizar artículo SKMS**

![ESC-001 paso 5: artículos KB-001 y KB-003](evidencia/ESC-001_paso05.png)

*Figura 7. Consulta SKMS que devuelve `KB-001` y `KB-003` para `SER-008` y `CI-008`.*

**Paso 6 · Ejecutar restauración inmediata**

![ESC-001 paso 6: restauración inmediata con KB-001 y KB-003](evidencia/ESC-001_paso06.png)

*Figura 8. Pasos de restauración inmediata usando `KB-001` y `KB-003`.*

**Paso 7 · Investigar causa raíz en Gestión de problemas**

![ESC-001 paso 7: problema CAS-004](evidencia/ESC-001_paso07.png)

*Figura 9. Problema `CAS-004` abierto para investigar dimensionamiento de Redis ante picos de cierre.*

**Paso 8 · Actualizar artículos SKMS tras el cierre**

![ESC-001 paso 8: revisión de KB-001 y KB-003](evidencia/ESC-001_paso08.png)

*Figura 10. Revisión de `KB-001` y `KB-003` el 16/12/2026, estado `Vigente`.*

---

### 13.2 ESC-002 · Cambio en integración con ERP INT-04

**Referencias:** `RNF-08`, `RNF-09`, `RNF-13`, `INT-04`.  
**Contexto `[ficticio]`:** actualización de la interfaz con ERP financiero `CI-015` de `v1.2.0` a `v1.3.0`.

**Dependencias identificadas:** `CI-005`, `CI-013`, `CI-020`.  
**Evaluación de impacto:** `IMP-011` a `IMP-015` sobre `SER-009`, `SER-011`, `SER-014`, `SER-015`, `SER-016`.  
**Aprobación:** técnica y de negocio el 15/12/2026 (`CAS-006`) para ventana **16/12/2026 22:00–23:00**, fuera de cierres (`RNF-08`), con plan de reversión a `v1.2.0` probado dentro del RTO de 4 h (`RNF-09`).  
**Pruebas:** `CAS-007` en `SER-016` y `CAS-008` en `SER-014`, verificando ausencia de duplicados y sincronización NTP (`RNF-13`).  
**Actualización de versión:** `CI-015` de `v1.2.0` a `v1.3.0`, verificado el 16/12/2026 (`CAS-009`).  
**Revisión SKMS:** `KB-004` (`CAS-010`).

**Paso 1 · Registrar solicitud de cambio `CAS-006`**

![ESC-002 paso 1: solicitud de cambio CAS-006](evidencia/ESC-002_paso01.png)

*Figura 11. Solicitud de cambio `CAS-006` en `Casos ITIL`.*

**Paso 2 · Identificar dependencias directas de `CI-015`**

![ESC-002 paso 2: consulta CMS desde SER-009](evidencia/ESC-002_paso02.png)

*Figura 12. Consulta CMS desde `SER-009`; muestra `CI-015` y dependencias `CI-005`, `CI-013`, `CI-020`.*

**Paso 3 · Evaluar impacto en servicios**

![ESC-002 paso 3: vista de impacto de CI-015](evidencia/ESC-002_paso03.png)

*Figura 13. Vista de impacto de `CI-015`: `IMP-011` a `IMP-015` sobre `SER-009`, `SER-011`, `SER-014`, `SER-015`, `SER-016`.*

**Paso 4 · Registrar aprobación y plan de reversión**

![ESC-002 paso 4: aprobación y plan de reversión](evidencia/ESC-002_paso04.png)

*Figura 14. Aprobación técnica y de negocio; plan de reversión a `v1.2.0` dentro del RTO de 4 h (`RNF-09`).*

**Paso 5 · Ejecutar y verificar en servicios dependientes**

![ESC-002 paso 5: pruebas en SER-016 y SER-014](evidencia/ESC-002_paso05.png)

*Figura 15. Pruebas `CAS-007` en `SER-016` y `CAS-008` en `SER-014`, con verificación de sincronización NTP (`RNF-13`).*

**Paso 6 · Cambiar versión del CI**

![ESC-002 paso 6: CI-015 de v1.2.0 a v1.3.0](evidencia/ESC-002_paso06.png)

*Figura 16. `CI-015` actualizado de `v1.2.0` a `v1.3.0`, verificado el 16/12/2026 (`CAS-009`).*

**Paso 7 · Revisar artículo SKMS relacionado**

![ESC-002 paso 7: revisión de KB-004](evidencia/ESC-002_paso07.png)

*Figura 17. Revisión de `KB-004` (`CAS-010`).*

**Paso 8 · Comprobar integridad sin referencias rotas**

![ESC-002 paso 8: validación sin referencias rotas](evidencia/ESC-002_paso08.png)

*Figura 18. Comprobación en `Validación` de integridad sin referencias rotas.*

---

## 14. Validación y trazabilidad

### 14.1 Controles reportados

| Control | Resultado reportado |
|---|---|
| IDs duplicados en `Aplicaciones` | 0 |
| `Servicio aplicación` → servicio inexistente | 0 |
| `Servicio aplicación` → aplicación inexistente | 0 |
| Cobertura RF-01 a RF-08 | 8/8 |
| Servicios sin aplicación asociada | 0 de 16 |
| Filas de la matriz `Servicio aplicación` | 50 |
| Coincidencia con IDs del CMS | 12/12 (`APP-001` a `APP-012`) |
| Prácticas ITIL revisadas | 8 |
| Casos ITIL revisados | 12 |
| Referencias `SER-`, `CI-`, `KB-` revisadas | Sin duplicados ni enlaces rotos en hojas revisadas |
| Escenarios con evidencia | 2 escenarios, 16 pasos con imagen |

La hoja `Validación` contiene los controles de duplicados, referencias inexistentes, cobertura, campos críticos y duplicados de relaciones/vínculos. El Rol 1 consolida el estado final `OK`/`Falla` antes de la entrega. Si un control falla, el dueño de la hoja corrige y se registra la corrección.

### 14.2 Evidencia de los escenarios

- `Fase2/evidencia/ESC-001_paso01.png` a `ESC-001_paso08.png`.
- `Fase2/evidencia/ESC-002_paso01.png` a `ESC-002_paso08.png`.
- `Fase2/evidencia/flujo_itil_holding.png`.
- `Fase2/evidencia/flujo_itil_holding.dot`.

### 14.3 Trazabilidad de requisitos

| Requisito | Dónde se evidencia |
|---|---|
| RF-01 a RF-08 | `Servicio aplicación`, matriz 8/8 |
| RNF-08 disponibilidad | `Servicios`, `Prácticas ITIL`, `ESC-001`, `ESC-002` |
| RNF-09 RTO/RPO | `ESC-002`, plan de reversión, `Prácticas ITIL` |
| RNF-12 picos de carga | `ESC-001`, `CI-008`, `KB-001`, `KB-003` |
| RNF-13 reloj único | `ESC-002`, pruebas `CAS-007`/`CAS-008`, NTP |
| INT-04 ERP financiero | `APP-006`, `CI-015`, `ESC-002`, `KB-004` |
| SKMS | `Conocimiento SKMS`, `Vínculos SKMS`, `KB-001`, `KB-003`, `KB-004` |
| CMS | `Elementos CI`, `Relaciones CI`, `Vínculos CMS`, `Vista impacto CMS`, `Consulta CMS` |
| Gobernanza | `Gobernanza_CMS` |
| Validación | `Validación` |

---

## 15. Anexo de uso de IA

El detalle exacto de prompts y correcciones está en la hoja `Anexo_IA`. Resumen:

| Rol | Prompt usado | Resultado aprovechado | Corrección humana |
|---|---|---|---|
| Rol 1 | Estructura del libro, IDs, hojas auxiliares y validaciones | Borrador de convenciones y controles | Ajuste de fechas, hojas auxiliares, fórmulas y reglas de revisión |
| Rol 2 | Catálogo de servicios por capa con SLO medibles | Borrador de fichas | Verificación de 3+ por capa, objetivos medibles y referencias RFP |
| Rol 3 | Catálogo de aplicaciones y matriz servicio–aplicación–módulo RF | 14 aplicaciones y 50 filas | Confirmación de `APP-001` a `APP-012`; alta de `APP-013` y `APP-014`; cobertura 8/8; propietarios y responsables |
| Rol 4 | CI, relaciones, vínculos CMS y vista de impacto | Borrador de CI y relaciones | Tipificación `DEC-009`, gobernanza, consulta CMS y validación de referencias |
| Rol 5 | Artículos SKMS y vínculos | Borrador de artículos | Estados Vigente/Revisión, vínculos a servicio/CI y revisión de fechas |
| Rol 6 | Prácticas ITIL, flujo y escenarios | Borrador de 8 prácticas y pasos de escenarios | Datos ficticios marcados, IDs reales, separación restauración/causa y revisión cruzada |

---

## 16. Conclusión

El libro `SA_G5_SKMS_CMS_Holding_SRM.xlsx` integra el catálogo de servicios, el catálogo de aplicaciones, la matriz RF, la CMDB/CMS, el SKMS, las prácticas ITIL y la evidencia de los dos escenarios. La vista de cuatro capas permite partir de un servicio y llegar a la aplicación, al CI y a su dependencia. La validación reportada no muestra duplicados ni referencias rotas en las hojas revisadas, y la cobertura de RF-01 a RF-08 es 8/8.

Los pendientes `PEND-001` a `PEND-005` quedan registrados en `Supuestos` y no bloquean la entrega, pero deben mencionarse en la defensa. Los artículos `KB-001`, `KB-003` y `KB-004` están vigentes y sostienen los escenarios; `KB-007` queda en revisión por `PEND-003`.

---

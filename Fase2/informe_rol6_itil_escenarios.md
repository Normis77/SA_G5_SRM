# Aporte del Rol 6 · Prácticas ITIL, Flujo Inter-Empresas y Escenarios (`ESC-001` y `ESC-002`)

**Proyecto:** Gestión de servicios de TI en un holding (Holding Group · Plataforma SRM)  
**Rol:** Persona 6 — Prácticas ITIL y escenarios  
**Fuente de verdad:** [SA_G5_SKMS_CMS_Holding_SRM.xlsx](SA_G5_SKMS_CMS_Holding_SRM.xlsx) (y respaldo sincronizado [SA_G5_SKMS_CMS_Holding_SRM_Roles4-5-6.xlsx](SA_G5_SKMS_CMS_Holding_SRM_Roles4-5-6.xlsx))

---

## 1. Resumen de las 8 prácticas ITIL

Implementadas en la hoja `Prácticas ITIL` del libro único, conectando la operación de **Empresa Tecnológica, S.A.** con la dirección de abastecimiento de **Empresa de Negocio, S.A.** y los terceros externos:

| # | Práctica ITIL | Disparador | Responsable | Registro producido | Criterio de verificación | Escalamiento (incluye terceros) |
|---|---|---|---|---|---|---|
| 1 | **Gestión del catálogo de servicios** | Alta, cambio o retiro de un servicio; cambio en módulo/aplicación que lo sostiene. | Dueño del servicio (*Empresa Tecnológica, S.A.*), con validación del Jefe de compras (*Empresa de Negocio, S.A.*) si cambia el resultado de negocio. | Fila en `Servicios`, `Dependencias servicios`, `Servicio aplicación` y `Decisiones`. | Validación sin IDs duplicados ni referencias inexistentes; ficha completa con objetivo medible; revisión trimestral `[propuesto]`. | Gerencia de TI (*Empresa Tecnológica, S.A.*) y comité de servicios con *Empresa de Negocio, S.A.* |
| 2 | **Gestión de niveles de servicio** | Cierre mensual de medición o incumplimiento de objetivo (p. ej. disponibilidad `< 99.5 %`, `RNF-08`). | Gestor de niveles de servicio (*Empresa Tecnológica, S.A.*) y dueño de cada servicio. | Informe mensual de objetivos vs. medición y acciones de mejora; casos `CAS`. | Métrica comparada contra el objetivo de `Servicios` y desviación explicada. | Dueño del servicio; si se incumple 2 meses seguidos `[propuesto]`, Gerencia de TI y *Empresa de Negocio, S.A.* |
| 3 | **Gestión de solicitudes** | Solicitud de proveedor o usuario interno (alta de acceso, cambio de rol, credenciales, información). | Mesa de servicios TI (*Empresa Tecnológica, S.A.*); aprobación de Jefe de admin. de proveedores o jefe del área solicitante. | Caso `CAS` de tipo solicitud con aprobación y fecha de atención. | Solicitante confirma atención y permiso registrado en bitácora (`RNF-06`). | Responsable de seguridad e identidad digital; **terceros:** Active Directory / Google. |
| 4 | **Gestión de incidentes** | Alerta de monitoreo o reporte de usuario sobre servicio degradado/caído (p. ej. cierre de licitación). | Mesa de servicios TI y Administrador de plataforma (*Empresa Tecnológica, S.A.*); Jefe de compras decide sobre el evento (*Empresa de Negocio, S.A.*). | Caso `CAS` de incidente con servicio, CI, prioridad, hora, artículo SKMS y restauración. | Servicio restablecido y comprobado con prueba; tiempo frente a `RNF-08` y `RNF-09`. | **Terceros:** AWS (infraestructura), ERP financiero (`INT-04`), SAT/FEL (`INT-08`), firma electrónica (`INT-09`). |
| 5 | **Gestión de problemas** | Incidente de prioridad alta o repetido, o riesgo detectado al revisar incidentes. | Gestor de problemas (*Empresa Tecnológica, S.A.*) con responsable técnico del CI afectado. | Registro de problema (`CAS`) con causa raíz, error conocido y acción correctiva; artículo SKMS actualizado. | Causa raíz documentada y sin repetición del incidente en 30 días `[propuesto]`; cambio solicitado si aplica. | Proveedor del componente o nube (**AWS**) si la causa está fuera del SRM. |
| 6 | **Habilitación del cambio** | Solicitud de cambio (p. ej. nueva versión de interfaz con ERP `INT-04`). | Solicitante (Resp. integraciones), Aprobador de cambios (*Empresa Tecnológica, S.A.*) y aprobación de negocio (*Empresa de Negocio, S.A.*). | Solicitud de cambio (`CAS`) con dependencias, impacto, ventana, aprobación y plan de reversión. | Dependencias consultadas en CMS, aprobación registrada, verificación posterior y CI actualizado. | Comité de cambios; **terceros:** equipo ERP financiero (`INT-04`), SAT/FEL o firma electrónica. |
| 7 | **Gestión de la configuración del servicio** | Cambio aprobado ejecutado, descubrimiento de CI nuevo, baja o verificación mensual. | Gestor de configuración (*Empresa Tecnológica, S.A.*) y responsable del CI según `Gobernanza_CMS`. | Actualización de `Elementos CI`, `Relaciones CI` y `Vínculos CMS` con versión y fecha de verificación. | Fecha de verificación vigente, sin IDs duplicados ni referencias inexistentes (`Validación`) y vistas CMS coherentes. | Responsable del CI; **terceros** si el CI pertenece a AWS u otro proveedor. |
| 8 | **Gestión del conocimiento** | Cierre de incidente, problema o cambio; revisión periódica; artículo desactualizado. | Propietario del artículo (*Empresa Tecnológica, S.A.*) con revisión del dueño del servicio. | Artículo nuevo o revisado en `Conocimiento SKMS` con vínculos en `Vínculos SKMS` y fecha de revisión. | Artículo en estado `Vigente`, vinculado a servicio o CI, con fecha de revisión posterior al caso origen. | Dueño del servicio si el artículo no se revisa en plazo. |

---

## 2. Flujo inter-empresas y escalamiento a terceros

El flujo completo entre **Empresa de Negocio, S.A.**, **Empresa Tecnológica, S.A.** y los **terceros externos** está documentado en la hoja `Flujo_ITIL` y representado en el siguiente diagrama:

![Flujo inter-empresas ITIL y escalamiento a terceros](evidencia/flujo_itil_holding.png)

---

## 3. Escenario 1 (`ESC-001`) · Incidente durante cierre de licitación (`RNF-08`, `RNF-12`)

- **Contexto `[ficticio]`:** A las 14:48 del 14/12/2026 (12 minutos antes del cierre de licitación), el monitoreo detecta latencia `p95 > 3 s` y errores al enviar ofertas.
- **Separación explícita entre restauración inmediata e investigación de causa raíz:**
  1. **Restauración inmediata (`CAS-001`, `CAS-002`, `CAS-003`):** priorizada para recuperar el servicio `SER-008` antes del cierre mediante `KB-001` y `KB-003` (pausa de reportes BI y cargas masivas por saturación en Redis `CI-008`), logrando oferta de prueba aceptada a las 15:10 (**22 minutos** de restauración), protegiendo `SER-013` (adjudicación) y `SER-010` (subastas).
  2. **Investigación de causa raíz (`CAS-004`):** abierta posteriormente en *Gestión de problemas* para analizar el dimensionamiento de Redis ante picos de cierre (`RNF-12`) y proponer un cambio de capacidad.
  3. **Actualización de conocimiento (`CAS-005`):** revisión de `KB-001` y `KB-003` el 16/12/2026 (estado `Vigente`).

| Paso | Acción | Registro / Consulta | Evidencia |
|---|---|---|---|
| 1 | Detectar y registrar el incidente (`CAS-001`) | `Casos ITIL` (`CAS-001`) | [ESC-001_paso01.png](evidencia/ESC-001_paso01.png) |
| 2 | Identificar el servicio (`SER-008`) y CI afectado (`CI-008`) | `Consulta CMS` (`B3 = SER-008`, sec. 1 y 2) | [ESC-001_paso02.png](evidencia/ESC-001_paso02.png) |
| 3 | Identificar servicios dependientes (`SER-013`, `SER-010`, `SER-007`) | `Consulta CMS` (sec. 3) + `Vista impacto CMS` (`CI-008`) | [ESC-001_paso03.png](evidencia/ESC-001_paso03.png) |
| 4 | Identificar al dueño del servicio y responsable de restauración | `Servicios` (`SER-008`) + `Casos ITIL` (`CAS-001`) | [ESC-001_paso04.png](evidencia/ESC-001_paso04.png) |
| 5 | Localizar el artículo del SKMS que guía la respuesta | `Consulta SKMS` (`SER-008` y `CI-008` -> `KB-001`, `KB-003`) | [ESC-001_paso05.png](evidencia/ESC-001_paso05.png) |
| 6 | Ejecutar restauración inmediata (`KB-001` y `KB-003`) | `Conocimiento SKMS` + `Casos ITIL` (`CAS-001`) | [ESC-001_paso06.png](evidencia/ESC-001_paso06.png) |
| 7 | Investigar causa raíz en Gestión de problemas (`CAS-004`) | `Casos ITIL` (`CAS-004`) | [ESC-001_paso07.png](evidencia/ESC-001_paso07.png) |
| 8 | Actualizar artículos SKMS tras el cierre (`CAS-005`) | `Conocimiento SKMS` (`KB-001`, `KB-003`) | [ESC-001_paso08.png](evidencia/ESC-001_paso08.png) |

---

## 4. Escenario 2 (`ESC-002`) · Cambio en integración con ERP `INT-04` (`RNF-08`, `RNF-09`, `RNF-13`)

- **Contexto `[ficticio]`:** Actualización de la interfaz con el ERP financiero (`CI-015`, `INT-04`) de `v1.2.0` a `v1.3.0`.
- **Control de cambio e impacto:**
  - Dependencias identificadas en CMS (`CI-005`, `CI-013`, `CI-020`) y evaluación de impacto (`IMP-011` a `IMP-015`) sobre `SER-009`, `SER-011`, `SER-014`, `SER-015` y `SER-016`.
  - Aprobación técnica y de negocio el 15/12/2026 (`CAS-006`) para ventana **16/12/2026 22:00–23:00**, fuera de cierres (`RNF-08`), con plan de reversión a `v1.2.0` probado dentro del RTO de 4 h (`RNF-09`).
  - Pruebas en servicios dependientes (`CAS-007` en `SER-016` y `CAS-008` en `SER-014`) verificando ausencia de duplicados y sincronización horaria NTP (`RNF-13`).
  - Actualización de versión de `CI-015` (`v1.2.0` -> `v1.3.0`, verificado el 16/12/2026, `CAS-009`) y revisión de `KB-004` (`CAS-010`).

| Paso | Acción | Registro / Consulta | Evidencia |
|---|---|---|---|
| 1 | Registrar solicitud de cambio (`CAS-006`) | `Casos ITIL` (`CAS-006`) | [ESC-002_paso01.png](evidencia/ESC-002_paso01.png) |
| 2 | Identificar dependencias directas del CI (`CI-015`) | `Consulta CMS` (`B3 = SER-009`, sec. 1 y 2) | [ESC-002_paso02.png](evidencia/ESC-002_paso02.png) |
| 3 | Evaluar impacto en servicios (`IMP-011` a `IMP-015`) | `Vista impacto CMS` (`CI-015`) | [ESC-002_paso03.png](evidencia/ESC-002_paso03.png) |
| 4 | Registrar aprobación y plan de reversión (`RTO 4 h`, `RNF-09`) | `Casos ITIL` (`CAS-006`) | [ESC-002_paso04.png](evidencia/ESC-002_paso04.png) |
| 5 | Ejecutar y verificar en servicios dependientes (`RNF-13`) | `Casos ITIL` (`CAS-007`, `CAS-008`) | [ESC-002_paso05.png](evidencia/ESC-002_paso05.png) |
| 6 | Cambiar versión del CI (`v1.2.0` -> `v1.3.0`) (`CAS-009`) | `Elementos CI` (`CI-015`) | [ESC-002_paso06.png](evidencia/ESC-002_paso06.png) |
| 7 | Revisar artículo SKMS relacionado (`KB-004`, `CAS-010`) | `Conocimiento SKMS` (`KB-004`) | [ESC-002_paso07.png](evidencia/ESC-002_paso07.png) |
| 8 | Comprobar integridad sin referencias rotas | `Validación` | [ESC-002_paso08.png](evidencia/ESC-002_paso08.png) |

---

## 5. Supuestos, decisiones, revisión cruzada y `Anexo_IA`

- **Decisiones y supuestos del Rol 6:**
  - `DEC-006`: IDs `ESC-001` y `ESC-002` para trazabilidad entre `Casos ITIL` y `Evidencia_Escenarios`.
  - `DEC-011` / `SUP-011`: fechas, horas y valores de demostración marcados con `[ficticio]`; configuración técnica tomada de Fase 1.
  - `PEND-001`: política para extender el cierre de una licitación tras un incidente (no especificada en RFP; decisión operativa asignada al Jefe de compras).
  - `PEND-005`: umbrales y mecanismo de autoescalado de nodos de subastas no especificados en el RFP.
- **Dependencia pendiente con Rol 3 (`SUP-009`):** `Vínculos CMS` y las consultas que muestran aplicaciones (`Consulta CMS` en `ESC-001_paso02` y `ESC-002_paso02`, y `Validación` en `ESC-002_paso08`) usan el ID provisional `APP-001` hasta que el Rol 3 complete las hojas `Aplicaciones` y `Servicio aplicación`. Si el Rol 3 modifica los IDs `APP-xxx`, se deberán refrescar esas capturas.
- **Revisión cruzada (17/12/2026):** verificados los 8 registros de `Prácticas ITIL`, los 12 casos de `Casos ITIL` (aclarando en `CAS-011` y `CAS-012` que son casos rutinarios sin artículo SKMS asociado), las referencias `SER-`/`CI-`/`KB-` sin duplicados ni enlaces rotos, y el registro completo en `Anexo_IA` (fila 4) y `Validación` (`D12`, `D19`, `D20`).

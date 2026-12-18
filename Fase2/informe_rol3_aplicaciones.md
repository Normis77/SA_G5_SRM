# Aporte del Rol 3 · Catálogo de aplicaciones y matriz Servicio–aplicación

**Proyecto:** Gestión de servicios de TI en un holding (Holding Group · Plataforma SRM)
**Rol:** Persona 3 — Catálogo de aplicaciones y matriz RF
**Fuente de verdad:** [SA_G5_SKMS_CMS_Holding_SRM.xlsx](SA_G5_SKMS_CMS_Holding_SRM.xlsx), hojas `Aplicaciones`, `Servicio aplicación`, `Supuestos` y `Anexo_IA`.

---

## 1. Resumen

Se completaron las dos hojas del rol dentro del libro único:

| Hoja | Contenido | Criterio del plan |
| :--- | :--- | :--- |
| `Aplicaciones` | 14 aplicaciones con propietario funcional, responsable técnico, tipo, estado, ambientes, datos gestionados, interfaces y referencia RFP | Mínimo 6 aplicaciones |
| `Servicio aplicación` | 50 filas que vinculan servicio, aplicación y módulo RF-01 a RF-08 con justificación | Cobertura RF 8/8 y servicios con aplicación |

Los módulos **RF-01 a RF-08 no se registraron como aplicaciones**: van en la columna `ID módulo RF` de `Servicio aplicación`. Las aplicaciones son los sistemas que los contienen (srm-core, srm-subastas, portal, sistemas externos).

---

## 2. Catálogo de aplicaciones

| ID | Aplicación | Tipo | Grupo | Referencia RFP |
| :--- | :--- | :--- | :--- | :--- |
| APP-001 | srm-core — plataforma SRM (monolito modular) | Interna | Empresa Tecnológica, S.A. + Empresa de Negocio, S.A. | RF-01 a RF-08; RNF-18 |
| APP-002 | srm-subastas — motor de subastas | Interna (servicio desacoplado) | Empresa Tecnológica, S.A. | RF-05; RNF-12; RNF-13 |
| APP-003 | Portal web de proveedores y usuarios internos | Interna (interfaz) | Empresa Tecnológica, S.A. | RF-02, RF-04, RF-05, RF-06, RF-07; RNF-19 |
| APP-004 | API REST de integración (OpenAPI) | Contrato de interfaz | Empresa Tecnológica, S.A. | RNF-18; INT-01 a INT-09 |
| APP-005 | WMS — gestión de bodegas y existencias | Interna (bodega) | Empresa de Negocio, S.A. | RF-06 |
| APP-006 | ERP financiero | Externa | Tercero (INT-04) | INT-04; RF-07.3; SUP-003 |
| APP-007 | SAT / FEL — factura electrónica en línea | Externa | Tercero (SAT) | RF-02.2, RF-07.4, RF-07.5; INT-08 |
| APP-008 | Firma electrónica avanzada | Externa | Tercero (INT-09) | RF-07.7; INT-09 |
| APP-009 | SIEM — monitoreo de seguridad | Externa | Tercero (INT-07) | RNF-06; RF-01.11; INT-07 |
| APP-010 | BI — almacén de datos y reportería | Externa (analítica) | Tercero (INT-06) | RF-08.4, RF-08.5; INT-06 |
| APP-011 | BPM corporativo | Externa | Tercero (INT-05) | RF-04.14; RF-07.6; INT-05 |
| APP-012 | Active Directory / Microsoft Entra ID | Externa (directorio) | Tercero (INT-01) | RF-01.2, RF-01.9; INT-01 |
| APP-013 | Google — proveedor de identidad | Externa (IdP) | Tercero (INT-02) | RF-01.1, RF-01.7; INT-02 |
| APP-014 | Correo y SMS — notificaciones | Externa (mensajería) | Tercero (INT-03) | RF-01.5, RF-02.12; INT-03 |

Todas en estado **Activa**. Ambientes según `SUP-006`: Producción, Staging, Desarrollo y DR (según criticidad de la aplicación; los sistemas externos solo reflejan el ambiente del contrato).

---

## 3. Matriz Servicio–aplicación–módulo RF

50 filas; **todos los servicios SER-001 a SER-016 tienen al menos una aplicación**. La columna `ID módulo RF` nombra el módulo cuando la aplicación lo implementa; **`N/A — transversal`** se usa cuando la aplicación es plataforma, portal o extremo de una integración y no implementa un módulo.

### Cobertura de los ocho módulos

| Módulo | Servicios donde aparece | Aplicación principal |
| :--- | :--- | :--- |
| RF-01 Autenticación | SER-007, SER-001 | APP-001 (srm-core), APP-012, APP-013, APP-004 |
| RF-02 Portal de proveedores | SER-011, SER-004, SER-005, SER-001, SER-002 | APP-001, APP-003, APP-014 |
| RF-03 Categorías | SER-004, SER-012, SER-001, SER-002 | APP-001 |
| RF-04 Eventos | SER-008, SER-012, SER-013, SER-014, SER-003, SER-005, SER-001, SER-002 | APP-001, APP-003, APP-011 |
| RF-05 Subastas | SER-010, SER-013, SER-003, SER-001, SER-002 | APP-002, APP-003 |
| RF-06 Operaciones y bodegas | SER-015, SER-001, SER-002 | APP-001, APP-005, APP-003 |
| RF-07 Documentos | SER-016, SER-009, SER-014, SER-005, SER-001, SER-002 | APP-001, APP-003, APP-007, APP-008 |
| RF-08 Reportería | SER-006, SER-001, SER-002 | APP-001, APP-010, APP-004 |

**Resultado: RF-01 a RF-08, 8/8 cubiertos**, y cada módulo aparece en su servicio de negocio y en los servicios transversales de plataforma y respaldo.

### Vínculos por aplicación

srm-core (15 filas) · srm-subastas (5) · Portal web (8) · API REST (3) · WMS (1) · ERP financiero (5) · SAT/FEL (1) · Firma electrónica (1) · SIEM (2) · BI (1) · BPM (3) · Active Directory (1) · Google (1) · Correo/SMS (1).

---

## 4. Decisiones y supuestos

- **DEC-001 / SUP-009 — IDs de aplicación.** Se confirmaron los **APP-001 a APP-012** que ya usaban `Vínculos CMS` y `Vista_Capas_Integrada`; no se renombró ninguno. La correspondencia con `Insumos_Fase1` es REF-APP-01 a REF-APP-12. El `SUP-009` de `Supuestos` quedó en estado `Confirmado` y la hoja de coordinación `Pendientes_Persona3` se retiró del libro una vez cerrado el pendiente.
- **Aplicaciones nuevas.** Se agregaron **APP-013 (Google)** y **APP-014 (Correo y SMS)** porque el RFP exige INT-02 e INT-03 (RF-01.1, RF-01.5, RF-02.12) y no tenían aplicación en el catálogo inicial. Quedaron **sin vínculos CMS**: si el Rol 4 quiere incluirlas en la CMDB, debe agregar sus CI y vínculos.
- **Aplicación ≠ módulo.** Los ocho módulos RF viven en la columna `ID módulo RF`, nunca en `Aplicaciones`. El portal (APP-003) y la API (APP-004) son aplicaciones sin módulo propio: exponen los módulos de srm-core.
- **Aplicaciones externas son las del RFP.** ERP (`INT-04`), SAT/FEL (`INT-08`), firma (`INT-09`), SIEM (`INT-07`), BI (`INT-06`), BPM (`INT-05`), AD (`INT-01`), Google (`INT-02`) y mensajería (`INT-03`); se registran con su propietario funcional de Empresa de Negocio y responsable técnico de Empresa Tecnológica.
- **Supuestos citados:** SUP-003 (el ERP es el sistema de registro financiero), SUP-006 (nombres de ambientes) y SUP-012 (WMS como CI de la CMDB), ya registrados en la hoja `Supuestos`.

---

## 5. Validación cruzada

| Control | Resultado |
| :--- | :--- |
| IDs duplicados en `Aplicaciones` | 0 |
| `Servicio aplicación` → servicio inexistente | 0 |
| `Servicio aplicación` → aplicación inexistente | 0 |
| Cobertura RF-01 a RF-08 | 8/8 |
| Servicios sin aplicación asociada | 0 de 16 |
| Filas de la matriz | 50 |
| Coincidencia con los IDs del CMS | 12/12 (APP-001 a APP-012) |

Los controles de `Validación` (filas 3, 6, 7 y 15) quedan en `OK` al abrir el libro en Excel, porque ya existe contenido en ambas hojas.

---

## 6. Uso de IA

Registrado en `Anexo_IA` (fila Rol 3):

- **Prompt:** completar el catálogo de aplicaciones y la matriz servicio–aplicación–módulo RF con los datos del libro del grupo y del RFP.
- **Resultado aprovechado:** borrador de 14 aplicaciones y 50 filas de matriz con justificación.
- **Corrección humana:** se confirmaron los IDs APP-001 a APP-012 ya usados por el CMS; se agregaron APP-013 y APP-014 por INT-02 e INT-03; se verificó la cobertura 8/8 y que los 16 servicios tuvieran aplicación; se ajustaron propietarios y responsables a los roles del grupo.
- **Fecha:** 17/12/2026.

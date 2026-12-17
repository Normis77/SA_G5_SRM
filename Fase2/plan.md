# Plan de trabajo · Tarea SKMS/CMS Holding SRM
## Grupo 5 · Software Avanzado

## 1. Decisión general

Trabajaremos sobre **un solo libro Excel**, usando la plantilla `Plantilla_SKMS_CMS_Holding_SRM.xlsx`. No se crean libros paralelos ni archivos “final_final_v2”. La fuente de verdad es el libro único.

La división NO será por las 5 actividades del enunciado. La división será por **productos/hojas**, con un integrador que controla IDs, validaciones y consolidación. Esto evita que servicios, aplicaciones, CMDB, SKMS y escenarios se contradigan.

## 2. Insumos que sí se usan de Fase 1

Del `Informe_Fase1_SRM_Grupo5.pdf` extraer solo esto a una hoja nueva `Insumos_Fase1`:

- Módulos: RF-01 a RF-08.
- Procesos: Inscripción de proveedores; Publicación de eventos; Adjudicación de eventos; Emisión de órdenes de compra; Recepción de productos en bodega; Recepción y conciliación de facturas.
- Roles: Proveedor, Comprador, Aprobador, Bodega, Área solicitante, Administrador de plataforma, Auditor.
- RNF clave: RNF-08 disponibilidad 99.5 % / 99.9 % en cierres; RNF-09 RTO 4 h / RPO 1 h; RNF-12 picos de carga; RNF-13 reloj único NTP UTC-6.
- Integración financiera: INT-04 ERP financiero.
- Aplicaciones/componentes: srm-core, srm-subastas, portal web, API REST, WMS, ERP financiero, SAT/FEL, firma electrónica, SIEM, BI, BPM, Active Directory, Google, PostgreSQL, Redis, S3, NTP.
- Decisión arquitectónica base: monolito modular hexagonal con motor de subastas desacoplado; Multi-AZ; reloj único NTP.

No se copia todo el informe. Solo el resumen anterior.

## 3. Convención de identificadores

Usar estos prefijos y no cambiarlos después del día 1:

| Entidad | Prefijo | Ejemplo |
|---|---|---|
| Servicio | SER- | SER-001 |
| Aplicación | APP- | APP-001 |
| CI | CI- | CI-001 |
| Relación CI | REL-CI- | REL-CI-001 |
| Vínculo CMS | VIN- | VIN-001 |
| Caso de impacto | IMP- | IMP-001 |
| Artículo SKMS | KB- | KB-001 |
| Caso ITIL | CAS- | CAS-001 |
| Práctica ITIL | ITIL- | ITIL-001 |
| Validación | VAL- | VAL-001 |
| Supuesto/pendiente | SUP- / PEND- | SUP-001 |
| Decisión | DEC- | DEC-001 |
| Escenario | ESC- | ESC-001 |

Regla: si un dato no está en el RFP, no se inventa en silencio. Se registra en la hoja `Supuestos` con `SUP-xxx` o `PEND-xxx` y se referencia en la justificación.

## 4. Asignación de roles y hojas

Cada hoja tiene **un dueño**. Los demás solo comentan; no editan la hoja ajena.

| Rol | Persona sugerida | Hojas que posee | Entregable principal |
|---|---|---|---|
| 1. Integrador / validador |  coordinación | `Insumos_Fase1`, `Vista_Capas_Integrada`, `Validación`, `Decisiones`, `Supuestos`, `Anexo_IA`; consolida informe | Libro integrado, IDs, validaciones, vista de 4 capas, informe final |
| 2. Catálogo de servicios | Persona 2 | `Servicios`, `Dependencias servicios` | 12+ servicios, mínimo 3 por capa, fichas completas y SLO medibles |
| 3. Aplicaciones y matriz RF | Persona 3 | `Aplicaciones`, `Servicio aplicación` | 6+ aplicaciones y matriz RF-01 a RF-08 ↔ servicio ↔ aplicación |
| 4. CMDB y CMS | Persona 4 | `Elementos CI`, `Relaciones CI`, `Vínculos CMS`, `Vista impacto CMS`, `Gobernanza_CMS` | 16+ CI de 4 clases, 15+ relaciones dirigidas, vista de impacto y gobernanza |
| 5. SKMS | Persona 5 | `Conocimiento SKMS`, `Vínculos SKMS` | 6+ artículos indexados y vinculados a servicios/CI |
| 6. ITIL y escenarios | Persona 6 | `Prácticas ITIL`, `Casos ITIL`, `Evidencia_Escenarios` | 8 prácticas ITIL, escenario de incidente y escenario de cambio con evidencia |

Si mantienen los roles de Fase 1, una asignación natural es: Persona 1 = coordinación/integración; Persona 2 = arquitectura empresarial; Persona 3 = arquitectura de software; Persona 4 = CMDB/CMS; Persona 5 = SKMS; Persona 6 = procesos/ITIL. Pueden intercambiar, pero no dejar hojas sin dueño.


## 6. Instrucciones por rol

### Persona 1 · Integrador / validador

Antes de que los demás avancen, hacer esto:

1. Crear en el mismo libro las hojas auxiliares:
   - `Insumos_Fase1`
   - `Supuestos`
   - `Decisiones`
   - `Anexo_IA`
   - `Vista_Capas_Integrada`
   - `Gobernanza_CMS`
   - `Evidencia_Escenarios`
2. Publicar la tabla de IDs y prefijos.
3. Crear las validaciones de duplicados y referencias inexistentes.
4. Definir la estructura de `Vista_Capas_Integrada`: ID servicio, capa, ID aplicación, ID CI, clase CI, relación/dependencia, impacto, evidencia.
5. Recibir hojas cerradas, no borradores permanentes.
6. Consolidar el informe breve y el anexo de IA.
7. Ejecutar la validación final y registrar resultados en `Validación`.

No debes reescribir el contenido de las hojas de otros. Si hay un error, lo devuelves al dueño con comentario y fecha.

### Persona 2 · Catálogo de servicios

- Registrar mínimo **12 servicios**, mínimo **3 por cada capa**:
  - Plataforma tecnológica
  - Arquitectura de datos
  - Arquitectura de aplicaciones
  - Arquitectura de negocio
- Cada fila debe tener: ID, capa, nombre, resultado esperado, proveedor, consumidor, dueño, horario, criticidad, canal de solicitud o soporte, métrica, objetivo, ventana de medición, estado y referencia RFP.
- Los objetivos deben ser medibles. Ejemplo: “Disponibilidad mensual ≥ 99.5 %” o “Tiempo de alta de proveedor ≤ 5 días hábiles”.
- En `Dependencias servicios` registrar relaciones dirigidas y justificadas. Usar tipos claros: “depende de”, “consume”, “habilita”.
- Cubrir el ciclo desde alta de proveedor hasta conciliación de factura.
- No dejar servicios sin aplicación asociada: Persona 3 los vincula en `Servicio aplicación`.

### Persona 3 · Catálogo de aplicaciones y matriz RF

- Registrar mínimo **6 aplicaciones**. No registrar los módulos RF-01 a RF-08 como aplicaciones; los módulos van en `Servicio aplicación` columna `ID módulo RF`.
- Incluir SRM y aplicaciones internas/externas: srm-core, srm-subastas, portal web, ERP financiero, WMS, SAT/FEL, firma electrónica, SIEM, BI, BPM, Active Directory, etc.
- Cada aplicación debe tener: ID, nombre, propietario funcional, responsable técnico, tipo, estado, ambientes, datos gestionados, interfaces y referencia RFP.
- En `Servicio aplicación` vincular servicio, aplicación, módulo RF y justificación.
- Verificar cobertura: **RF-01 a RF-08 deben aparecer al menos una vez**. Si un módulo no aparece, completar la matriz antes de cerrar.
- Distinguir claramente aplicación vs módulo interno.

### Persona 4 · CMDB y CMS

- Registrar mínimo **16 CI** de **4 clases**. Sugerencia: 4 componentes de aplicación, 4 instancias de base de datos, 4 servicios de infraestructura, 4 interfaces.
- Cada CI: ID, nombre, clase, versión o configuración, ambiente, estado, responsable, criticidad, fecha de verificación y referencia RFP.
- Registrar mínimo **15 relaciones dirigidas y tipificadas** en `Relaciones CI`. Definir el sentido de cada tipo en `Decisiones` o en la justificación:
  - “A depende de B”
  - “A se ejecuta en B”
  - “A usa B”
  - “A se conecta con B”
  - “A replica a B”
- En `Vínculos CMS` conectar servicio, aplicación y CI, indicando función del CI y fuente de verificación.
- Construir `Vista impacto CMS` con al menos 4 casos. Cada caso: CI inicial, CI dependiente, aplicación afectada, servicio afectado, impacto, responsable y ruta/evidencia.
- En `Gobernanza_CMS` documentar: quién aprueba, quién actualiza y quién verifica tras un cambio; frecuencia y evidencia.
- Incluir en `Validación` la verificación de IDs duplicados y referencias inexistentes de CI, relaciones y vínculos.

### Persona 5 · SKMS

- Registrar mínimo **6 artículos**. Tipos: procedimiento operativo, solución temporal, lección aprendida.
- Cada artículo: ID, título, tipo, palabras clave, síntomas o contexto, pasos o decisión, alcance, fuente, propietario, estado, fecha de revisión y archivo asociado.
- En `Vínculos SKMS` vincular cada artículo a por lo menos un servicio o CI. Justificar el vínculo.
- Debe existir al menos un artículo que sirva para el incidente de cierre de licitación y al menos uno para el cambio de integración ERP.
- Estado permitido: Borrador, Vigente, Revisión. Al cierre, los artículos usados en escenarios deben estar Vigentes.
- Indexar por servicio, CI y palabra clave. No dejar artículos sin vínculo.

### Persona 6 · Prácticas ITIL y escenarios

- Completar `Prácticas ITIL` con las 8 prácticas:
  1. Gestión del catálogo
  2. Niveles de servicio
  3. Solicitudes
  4. Incidentes
  5. Problemas
  6. Habilitación del cambio
  7. Configuración del servicio
  8. Conocimiento
- Cada práctica: disparador, responsable, registro producido, criterio de verificación y escalamiento. Incluir escalamiento a terceros: ERP, SAT/FEL, AWS, firma electrónica, etc.
- En `Casos ITIL` registrar los dos escenarios obligatorios:
  - **ESC-001 Incidente durante cierre de licitación**: servicio afectado, CI afectado, servicios dependientes, responsable, artículo SKMS que guía la respuesta, restauración inmediata vs investigación de causa. Usar RNF-08 y RNF-12.
  - **ESC-002 Cambio en integración con ERP INT-04**: dependencias, evaluación de impacto, aprobación, plan de reversión, cambio de versión del CI y revisión del artículo SKMS relacionado. Usar RNF-09 y RNF-13.
- En `Evidencia_Escenarios` registrar pasos, consulta/captura reproducible, resultado esperado, resultado obtenido, responsable y fecha. Nombrar archivos así: `ESC-001_paso03.png`.
- No dejar escenarios sin IDs reales de servicio, CI y artículo. Si faltan, solicitarlos a Persona 2, 4 o 5 antes de cerrar.

## 7. Validaciones obligatorias

En `Validación` registrar mínimo estos controles:

1. IDs duplicados en Servicios, Aplicaciones, CI, KB y Casos.
2. Referencias inexistentes:
   - `Servicio aplicación.ID servicio` existe en `Servicios.ID servicio`.
   - `Servicio aplicación.ID aplicación` existe en `Aplicaciones.ID aplicación`.
   - `Relaciones CI.ID CI origen/destino` existen en `Elementos CI.ID CI`.
   - `Vínculos CMS.ID servicio/app/CI` existen en sus hojas.
   - `Vínculos SKMS.ID artículo/servicio/CI` existen.
   - `Casos ITIL.ID servicio/CI/artículo` existen.
3. Cobertura:
   - 12+ servicios.
   - 3+ servicios por capa.
   - 6+ aplicaciones.
   - RF-01 a RF-08: 8/8 módulos cubiertos.
   - 16+ CI de 4 clases.
   - 15+ relaciones CI.
   - 6+ artículos SKMS.
   - 8 prácticas ITIL.
   - 2 escenarios con evidencia.
4. Campos críticos vacíos.
5. Duplicados de relaciones y vínculos.

Fórmulas de apoyo, adaptando separador `;` o `,` según Excel:

- Duplicado: `=SI(CONTAR.SI(Servicios!$A:$A;Servicios!A2)>1;"DUPLICADO";"OK")`
- Referencia inexistente: `=SI(CONTAR.SI(Servicios!$A:$A;'Servicio aplicación'!A2)=0;"NO EXISTE";"OK")`

Registrar en `Validación`: Control, Resultado, Evidencia y Corrección aplicada. Si un control falla, no se cierra la entrega.

## 8. Definición de terminado por fila

Una fila está terminada solo si:

- Tiene ID único.
- Tiene todos los campos obligatorios de su hoja.
- Tiene referencia RFP/RNF/INT o `SUP-xxx`/`PEND-xxx` justificado.
- Tiene estado y fecha.
- Tiene vínculo con al menos otra entidad cuando corresponda.
- Pasó revisión cruzada.
- No tiene referencia rota.



## 10. Uso de IA

Cada integrante registra en `Anexo_IA`:

- Prompt usado.
- Resultado que aprovechó.
- Corrección humana realizada.
- Fecha.




## 13. Checklist final de entrega

- [ ] Libro Excel único con todas las hojas de la plantilla.
- [ ] Hojas auxiliares creadas: Insumos, Supuestos, Decisiones, Anexo_IA, Vista_Capas_Integrada, Gobernanza_CMS, Evidencia_Escenarios.
- [ ] 12+ servicios, 3+ por capa.
- [ ] 6+ aplicaciones.
- [ ] Matriz RF-01 a RF-08 completa.
- [ ] 16+ CI de 4 clases.
- [ ] 15+ relaciones CI dirigidas y tipificadas.
- [ ] Vista impacto CMS con casos.
- [ ] 6+ artículos SKMS vinculados.
- [ ] 8 prácticas ITIL.
- [ ] Escenario incidente y escenario cambio con evidencia reproducible.
- [ ] Validación de duplicados y referencias inexistentes sin errores.
- [ ] Informe breve consolidado.
- [ ] Anexo de prompts y correcciones.
- [ ] Revisión cruzada registrada.
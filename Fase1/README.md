# SA_G5_SRM



## 1. Decisiones Técnicas y Estándares del Proyecto


### Herramientas y Versiones
* **ArchiMate:** Archi versión 5.12.0 (estándar ArchiMate 3.2). Todos deben usar la misma versión mayor para garantizar compatibilidad al copiar vistas.
https://www.archimatetool.com/

* **Modelado BPMN y DMN:** Camunda Modeler versión 5.53.0 configurado explícitamente para la plataforma **Camunda 7**. 
https://github.com/camunda/camunda-modeler/releases#release-v5.53.0



* **Ejecución BPMN (Motor local):** Camunda Platform 7.24 Run 
* **Diagramas UML, Componentes y Cadena de Valor:** draw.io. Guardar siempre el archivo fuente `.drawio` y exportar a `.png` 
* **Redacción del Informe:** Archivos  en Markdown (`.md`) dentro de `informe/` 

### Arquitectura de Referencia 
* **Estilo arquitectónico seleccionado:** Arquitectura Hexagonal (Puertos y Adaptadores) desplegada como Monolito Modular, desacoplando únicamente el motor de subastas en tiempo real (WebSockets) hacia un servicio independiente para soportar picos de concurrencia sin afectar el núcleo transaccional. Este estilo es el que se detalla en la Actividad 4 (4+1) y el que se recomienda al cierre de la Actividad 5.
* **Infraestructura estándar (Capa Tecnológica y Vista Física):**
  * Despliegue en nube pública (AWS o Azure).
  * Balanceador de carga con Proxy Inverso (Nginx / Application Load Balancer) y terminación TLS 1.3.
  * Clúster de aplicación stateless (mínimo 2 nodos activos para cumplir RNF-08 de 99.5 % / 99.9 % de disponibilidad).
  * Base de datos relacional **PostgreSQL**: nodo primario para escritura transaccional y réplica de solo lectura para el módulo de Reportería (RF-08).
  * **Redis** en alta disponibilidad: gestión de sesiones distribuidas (RF-01.10) y caché de catálogos/categorías.
  * Almacenamiento de objetos (tipo S3) cifrado con AES-256 (RNF-02) para expedientes de proveedores, cotizaciones y facturas FEL.
  * Sincronización de tiempo estricta mediante servidor **NTP** en zona horaria de Guatemala (UTC-6) como fuente única de verdad para cierres de eventos y subastas (RF-04.3, RNF-13).
  * Sitio secundario de recuperación ante desastres (DRP) para cumplir RTO de 4 horas y RPO de 1 hora (RNF-09).

### Supuestos de Dimensionamiento 
Todos los cálculos de capacidad, tiempos de respuesta y dimensionamiento en los diagramas deben usar exactamente estas cifras:
* **Usuarios internos:** 300 usuarios.
* **Proveedores registrados:** 2,000 actuales / proyección de 5,000 a 3 años.
* **Eventos de cotización/licitación:** 1,200 al año.
* **Subastas:** 150 al año.
* **Concurrencia habitual (RNF-11):** 500 usuarios simultáneos (tiempo de respuesta < 3 s en p95).
* **Concurrencia en subastas (RNF-12):** 100 participantes simultáneos por subasta.

### Glosario Obligatorio (Nombres Exactos del RFP)
* **Roles:** Proveedor, Aprobador de proveedores, Comprador, Área solicitante, Encargado de bodega, Administrador, Auditoría, Analista de datos, Sistema.
* **Módulos (RF-01 a RF-08):** Autenticación, Portal de proveedores, Categorías, Eventos, Subastas, Operaciones y bodegas, Documentos, Reportería.
* **Entidades principales:** Proveedor (ID interno como llave primaria, NIT o Registro Internacional), Familia, Subfamilia, Producto, Evento, Oferta (versionada), Subasta, Orden de compra, Contrato, Factura (autorización FEL), Entrega a bodega, Ubicación (8 niveles), Existencias.
* **Procesos BPMN:** Inscripción de proveedores, Publicación de eventos, Adjudicación de eventos, Emisión de órdenes de compra, Recepción de productos en bodega, Recepción de facturas.

---


## 2. Distribución de Roles y Tareas por Integrante

### Persona 1: Coordinación, Estrategia y Cadena de Valor

* **Tareas específicas:**
  1. Configurar el repositorio, subir el glosario, la tabla de supuestos y la plantilla base en Markdown a `admin/`.
  2. **Actividad 1.2 y 1.3 (ArchiMate):** Definir al menos 4 objetivos estratégicos con indicadores medibles (ej. 100 % de proveedores con expediente vigente, reducción de ciclo de abastecimiento). Modelar en `motivacion.archimate` la vista de Motivación/Estrategia y la vista de Migración (3 a 4 plateaus incluyendo la implantación del SRM según RI-01).
  3. **Actividad 2 (Cadena de Valor):** Construir el diagrama de Porter en `cadena-valor.drawio` (actividades primarias y de soporte de un e-commerce tipo Amazon). Redactar la explicación de 1 página detallando propósito, procesos clave, sistema habilitador, cobertura del SRM (RF-01 a RF-08), generación de margen y mapeo con los 6 procesos BPMN.
  4. **Actividad 6 (Integración):** Unificar las secciones de `informe/`, generar el PDF final con portada, consolidar el anexo de uso de IA y armar el paquete ZIP final.

### Persona 2: Arquitectura Empresarial (Modelo Maestro ArchiMate)
* **Tareas específicas:**
  1. Crear y mantener como único dueño el modelo maestro `srm-maestro.archimate` (y exportar `.exchange.xml`).
  2. **Actividad 1.1:** Modelar las vistas de Negocio, Aplicación (integrando SRM, tienda en línea, pagos, ERP financiero, WMS y las integraciones INT-01 a INT-09), Datos (modelo conceptual del RFP, repositorios y accesos), Tecnología (alineada a la vista física de P5) y Capas Integradas.
  3. Importar las vistas de Motivación y Migración creadas por la Persona 1 dentro del modelo maestro y exportar las 7 vistas requeridas.
  4. Redactar la memoria de ArchiMate (3 a 5 páginas) explicando decisiones arquitectónicas y trazabilidad entre capas.

### Persona 3: Procesos BPMN (1 al 3), Reglas DMN y Vista de Escenarios
* **Tareas específicas:**
  1. **Actividad 3 (Procesos 1 a 3):** Modelar en Camunda Modeler (Camunda 7) con piscinas y carriles por rol:
     * `p1-inscripcion.bpmn` (RF-02.1 a RF-02.10): invitación/autorregistro, carga de documentos, aprobación multinivel, flujo de estado *Observado* con reproceso y temporizador de vencimiento.
     * `p2-publicacion.bpmn` (RF-04.1 a RF-04.4, RF-04.14): selección de plantilla, categorías, invitados aprobados, tarea de regla de negocio por monto y apertura automática.
     * `p3-adjudicacion.bpmn` (RF-04.5 a RF-04.13): temporizador de cierre estricto, evaluación ponderada, cuadro comparativo, manejo de evento desierto, acta y notificación.
  2. Crear la tabla de decisión `aprobacion-monto.dmn` (compartida con P4) y redactar la ficha descriptiva (actores, entradas, salidas, reglas) de los procesos 1 al 3.
  3. **Actividad 4 (Vista +1 Escenarios):** Elaborar el diagrama de casos de uso clave en `escenarios.drawio` (aprobar proveedor, cotizar y versionar antes del cierre, adjudicar, recibir en bodega, conciliar factura) y redactar 1 página explicando cómo recorren las demás vistas.

### Persona 4: Procesos BPMN (4 al 6), Ejecución Camunda y Vista de Procesos
* **Tareas específicas:**
  1. **Actividad 3 (Procesos 4 a 6):** Modelar en Camunda Modeler (Camunda 7) con piscinas y carriles por rol:
     * `p4-orden-compra.bpmn` (RF-04.15, RF-07.6): generación desde adjudicación, aprobación por monto usando el DMN de P3, firma y envío.
     * `p5-recepcion-bodega.bpmn` (RF-06.4 a RF-06.6): recepción contra orden, entregas parciales, registro de diferencias, ubicación sugerida por clase de tamaño y documento de entrega.
     * `p6-facturas.bpmn` (RF-07.3 a RF-07.5): carga de factura FEL (XML/PDF), detección de duplicados, conciliación a tres vías y manejo de excepción por diferencias.
  2. **Despliegue y Ejecución:** Instalar Camunda 7.24 Run en local, desplegar `p4-orden-compra.bpmn` junto con `aprobacion-monto.dmn`, completar una instancia de inicio a fin en Tasklist y guardar capturas de Cockpit y de la API de historial en `bpmn/evidencia-camunda/`.
  3. Redactar la ficha descriptiva de los procesos 4 al 6.
  4. **Actividad 4 (Vista de Procesos):** Modelar en `procesos.drawio` la concurrencia en tiempo de ejecución (planificador de apertura/cierre sincronizado por NTP, colas de mensajes para integraciones y antimalware, canal WebSocket para subastas) y redactar su explicación de 1 página.

### Persona 5: Arquitectura 4+1 (Base) y Estilos Tradicionales
* **Tareas específicas:**
  1. **Actividad 4 (Vistas Base):** Elaborar en `.drawio` y redactar 1 página por cada vista:
     * `logica.drawio`: los 8 módulos del SRM, interfaces y entidades principales con sus llaves primarias/foráneas.
     * `desarrollo.drawio`: estructura de paquetes/capas bajo arquitectura hexagonal modular, repositorios y flujo CI/CD.
     * `fisica.drawio`: despliegue de infraestructura (balanceador, nodos app, PostgreSQL primario/réplica, Redis, S3, NTP, DRP y ambientes de prod/pruebas/capacitación según RNF-17).
  2. **Tabla de Trazabilidad (Act. 4):** Construir la matriz que vincula al menos 8 requisitos del RFP (incluyendo obligatoriamente RNF-08 disponibilidad, RNF-09 RTO/RPO, seguridad RNF-02 a RNF-06 y reloj único RF-04.3/RNF-13) con las decisiones de las 5 vistas.
  3. **Actividad 5 (Estilos 1 y 2):** Modelar los diagramas de componentes (`monolito.drawio` y `tres-capas.drawio`) y redactar su análisis (1 a 2 páginas por estilo) cubriendo organización de los 8 módulos, ubicación de caché/sesión/lectura-escritura/proxy, flujo de carga de cotización antes del cierre y evaluación frente a los RNF.

### Persona 6: Estilos Arquitectónicos Modernos y Comparativa Final
* **Tareas específicas:**
  1. Definir la plantilla de estructura de redacción para los 5 estilos y compartirla con P5 para mantener uniformidad.
  2. **Actividad 5 (Estilos 3, 4 y 5):** Modelar los diagramas de componentes (`microservicios.drawio`, `hexagonal.drawio` y `cebolla.drawio`) y redactar su análisis (1 a 2 páginas por estilo) cubriendo exactamente los mismos 4 puntos obligatorios que P5.
  3. **Cierre Comparativo:** Elaborar la tabla comparativa de los 5 estilos evaluando acoplamiento, escalabilidad, complejidad operativa, facilidad de prueba, tiempo de entrega y costo.
  4. Redactar la recomendación justificada del estilo elegido para el SRM, asegurando que coincida con la arquitectura descrita en la Actividad 4.

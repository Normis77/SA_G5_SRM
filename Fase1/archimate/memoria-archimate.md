# Memoria del modelo ArchiMate — Plataforma SRM

**Actividad 1.1 — Arquitectura empresarial de Organización, S.A.**
Modelo maestro: `srm-maestro.archimate` (Archivo Archi 5.x, ArchiMate 3.2). Exportación de intercambio: `srm-maestro.exchange.xml`.
Contenido: 132 elementos de modelo, 161 relaciones y 7 vistas.

---

## 1. Propósito y unidad de análisis

El modelo describe la arquitectura empresarial de una organización cuyo negocio es un **marketplace tipo Amazon** (proveedores, catálogo, logística y bodegas) y ubica al **SRM del RFP como un componente de la capa de aplicación**, no como el sistema completo. Esa distinción es la decisión estructurante de todo el modelo: si el SRM se modelara como la empresa, no habría forma de mostrar qué procesos de negocio habilita, de qué sistemas externos depende ni cómo se sostiene en infraestructura.

El alcance cubre las cuatro capas que pide el enunciado —negocio, aplicación, datos y tecnología— más estrategia y motivación, y el plan de implementación y migración. Las cinco vistas nuevas se construyeron para ser coherentes con el RFP (RF-01 a RF-08, RNF-01 a RNF-20, INT-01 a INT-09) y con las decisiones de las Actividades 4 y 5 del informe: monolito modular hexagonal con un servicio independiente de subastas, despliegue Multi-AZ en nube pública y reloj único por NTP.

## 2. Inventario de vistas

| # | Vista | Punto de vista ArchiMate | Qué responde | Elementos |
| :-: | :--- | :--- | :--- | :-: |
| 1 | Motivación y estrategia | Motivación / Estrategia | Por qué se hace el SRM: interesados, impulsores, metas, resultados medibles y capacidades | 20 |
| 2 | Negocio | Cooperación de procesos de negocio | Quién hace qué: actores, servicios, procesos, objetos e información de negocio | 32 |
| 3 | Aplicación | Estructura de aplicación | Con qué se hace: componentes, módulos, servicios, interfaces y sistemas externos | 33 |
| 4 | Datos | Estructura de información | Qué se guarda y dónde: entidades del RFP, repositorios y accesos | 26 |
| 5 | Tecnología | Infraestructura | Sobre qué corre: nodos, redes, software de sistema y servicios de infraestructura | 20 |
| 6 | Capas integradas | Por capas (Layered) | Cómo se conectan las capas en una cadena de servicio de extremo a extremo | 15 |
| 7 | Migración y plateaus | Implementación y migración | Cómo se llega: plateaus, paquetes de trabajo, entregables y dependencias | 12 |

Las siete vistas se exportan a PNG desde Archi y se insertan en la Actividad 1 del informe.

## 3. Decisiones arquitectónicas y su justificación

**D1. Un solo modelo maestro con siete vistas, no siete archivos.**
Un archivo por vista impide reutilizar elementos y garantiza que en dos semanas existan siete versiones de "Proveedor". El modelo maestro con carpetas por capa y una carpeta `Relations` permite que un elemento se dibuje en varias vistas sin duplicarse, y hace que la trazabilidad entre capas sea verificable: la misma entidad que aparece en la vista de datos es la que sirve al proceso en la vista de negocio.

**D2. El SRM se modela como dos componentes de aplicación, no como ocho.**
La Actividad 5 recomienda un monolito modular hexagonal con el motor de subastas desacoplado. El modelo refleja esa decisión: `srm-core` compone los módulos RF-01, RF-02, RF-03, RF-04, RF-06, RF-07 y RF-08, y `srm-subastas` contiene el módulo RF-05. Modelar ocho componentes independientes habría contradicho la arquitectura descrita en las Actividades 4 y 5 y habría sugerido un despliegue de microservicios que el equipo descartó.

**D3. Los nueve sistemas externos se modelan como componentes que sirven al núcleo.**
Las integraciones INT-01 a INT-09 no son "cajitas de interfaz": son sistemas con su propio ciclo de vida (ERP financiero, WMS, Active Directory, Google, SAT, firma electrónica, SIEM, BI y BPM). Se modelaron como `ApplicationComponent` externos con relaciones de servicio hacia el SRM, de modo que la dependencia externa quede visible y se pueda auditar el acoplamiento. La interfaz `API REST (OpenAPI, OAuth 2.0)` se modela aparte, como contrato, no como sistema.

**D4. La "capa de datos" es una vista, no una carpeta.**
ArchiMate 3.2 no tiene una capa de datos separada: los `DataObject` pertenecen a la capa de aplicación y los `BusinessObject` a la capa de negocio. Forzar una carpeta "Data" habría producido un modelo inválido respecto del estándar. La vista de datos, en cambio, muestra la información desde la perspectiva que pide el enunciado: las catorce entidades del RFP, sus llaves, los repositorios donde viven y qué componentes acceden a ellas. Cada `DataObject` **realiza** el `BusinessObject` equivalente, que es la forma correcta de mostrar que el dato persistido es la materialización de la información de negocio.

**D5. La tecnología replica la vista física de la Actividad 4.**
El enunciado exige que la capa tecnológica esté alineada con la vista física. Por eso los nodos son los mismos: WAF y balanceador con TLS 1.3, dos nodos de aplicación, dos nodos de subastas con autoescalado, workers asíncronos, PostgreSQL primario y réplica, Redis, S3 cifrado, NTP y región secundaria de recuperación. Los seis servicios de infraestructura (balanceo, cómputo, base de datos, caché, objetos y tiempo) se modelan como `TechnologyService` realizados por esos nodos, lo que permite razonar sobre capacidades sin bajar al detalle de servidores.

**D6. El reloj único se modela como servicio, no como nota al pie.**
RF-04.3 y RNF-13 hacen del tiempo una dependencia funcional: un cierre de evento no es válido si depende del reloj del cliente. El modelo lo representa como el `TechnologyService` "Servicio de sincronización de tiempo", realizado por el nodo NTP en UTC-6, y lo conecta con el nodo de base de datos y con el servicio de cómputo. Así, la trazabilidad del requisito llega hasta la infraestructura.

**D7. Las relaciones se eligieron por semántica, no por comodidad.**
Actor → proceso con **asignación** (quién ejecuta), proceso → servicio de negocio con **realización** (qué entrega), proceso → objeto con **acceso** (qué información toca), componente → servicio de aplicación con **realización** (qué expone), servicio de aplicación → proceso de negocio con **servicio** (a quién sirve), y `DataObject` → `BusinessObject` con **realización** (qué materializa). No se usaron asociaciones genéricas donde existía una relación con significado: la notación es parte de lo que se califica.

**D8. La vista de capas integradas usa una cadena, no un inventario.**
La vista integrada no repite las otras cinco: elige un recorrido —adjudicación de un evento— y muestra cómo una decisión de negocio baja hasta el nodo de base de datos pasando por el componente, el servicio y la entidad. Es la vista que se usa para explicar el modelo en la defensa, porque demuestra en una sola imagen que las capas no están pegadas.

**D9. Motivación y migración se importaron del modelo de la Persona 1 y se completaron.**
Las dos vistas existentes se incorporaron al modelo maestro conservando sus elementos y relaciones. Se hicieron dos correcciones: (a) la vista de migración declaraba el punto de vista de *estructura de aplicación*, que no corresponde a una vista de plateaus, y (b) los paquetes de trabajo no tenían duración estimada, que es un requisito explícito del plan de secuenciación. Se agregó la duración y la dependencia de cada uno en su documentación.

**D10. Las vistas no fijan la propiedad `viewpoint` del archivo.**
El archivo declara el punto de vista de cada vista en esta memoria (sección 2) en lugar de fijarlo como atributo. La razón es de portabilidad: el identificador de punto de vista depende de la versión de Archi, y un valor desconocido puede impedir que el archivo abra en una instalación distinta. La notación (tipos de elemento y de relación) sí es estrictamente ArchiMate 3.2.

## 4. Trazabilidad entre requisitos y elementos del modelo

| Requisito del RFP | Elemento del modelo | Vista donde se ve |
| :--- | :--- | :--- |
| RF-02.1 a RF-02.10 (alta y aprobación de proveedores) | `Proceso Inscripción de proveedores`, `Servicio de alta y aprobación`, módulo RF-02, entidad `Proveedor` | Negocio, Aplicación, Datos |
| RF-03 (categorías) | `Familia`, `Subfamilia`, `Producto`, módulo RF-03, proceso de catálogo | Negocio, Datos |
| RF-04.3 y RNF-13 (cierre por reloj NTP) | `Evento de negocio Cierre de evento`, nodo NTP, servicio de tiempo | Negocio, Tecnología, Integradas |
| RF-04.5 a RF-04.13 (adjudicación) | Proceso de adjudicación, `Oferta versionada`, módulo RF-04 | Negocio, Datos |
| RF-05 (subastas) | `srm-subastas`, módulo RF-05, canal WebSocket | Aplicación, Integradas |
| RF-06.4 a RF-06.6 (recepción y ubicación) | Proceso de recepción, `Ubicación (8 niveles)`, `Existencias`, WMS | Negocio, Datos |
| RF-07.3 (conciliación a tres vías) | Proceso de facturas, `Factura FEL`, `Expediente de compra`, S3 | Negocio, Datos |
| RF-08.4 y RF-08.5 (analítica) | Réplica de lectura, almacén de datos y BI, módulo RF-08 | Aplicación, Datos |
| RNF-02 (cifrado en reposo) | Nodo S3 cifrado AES-256, servicio de objetos | Tecnología |
| RNF-08 (99.5 % / 99.9 %) | Dos nodos de aplicación activos, dos nodos de subastas, balanceador | Tecnología |
| RNF-09 (RTO 4 h / RPO 1 h) | Región secundaria de recuperación, réplica de base de datos | Tecnología |
| RNF-11 y RNF-12 (concurrencia y picos) | Redis para sesiones, WebSocket dedicado, workers asíncronos | Aplicación, Tecnología |
| INT-01 a INT-09 | Nueve componentes externos y la interfaz API REST | Aplicación |
| RI-01 a RI-05 (implementación y migración) | Cuatro plateaus, cuatro paquetes de trabajo y sus entregables | Migración |

## 5. Convenciones de modelado

- **Nombres en español del glosario**: los ocho módulos, los seis procesos y las entidades usan los nombres oficiales del RFP. Los identificadores (RF-xx, RNF-xx, INT-xx, RI-xx) se conservan en la documentación de cada elemento para que la trazabilidad se pueda verificar desde Archi sin abrir el informe.
- **Carpetas por capa**: `Business`, `Application` y `Technology & Physical` contienen los elementos; `Strategy`, `Motivation` e `Implementation & Migration` conservan el contenido heredado; `Relations` agrupa las 161 relaciones del modelo para poder auditarlas en una sola lista.
- **Sin duplicados**: cada elemento se define una vez y se referencia en tantas vistas como haga falta. Un elemento que aparece en dos vistas es el mismo objeto, no una copia.

## 6. Validación realizada

1. **Integridad referencial**: se verificó por script que las 161 relaciones tengan origen y destino existentes y que las 7 vistas no referencien elementos inexistentes (0 referencias rotas).
2. **Unicidad de identificadores**: 605 identificadores en el archivo, sin duplicados.
3. **Geometría**: ninguna caja se superpone con otra dentro de una misma vista; todas las coordenadas son positivas.
4. **Coherencia con el informe**: los nombres de las vistas coinciden con las Figuras 2 y 3 de la Actividad 1, y los nodos de la vista de tecnología coinciden con la Figura 15 (vista física de la Actividad 4).
5. **Apertura del archivo**: pendiente de la verificación visual en Archi al exportar las imágenes (ver nota de entrega).

## 7. Uso de IA en esta actividad

El modelo se construyó con asistencia de IA para la generación del archivo `.archimate` (estructura XML, identificadores y coordenadas) y para la redacción de esta memoria. La validación fue humana en cuatro puntos: selección de los elementos exigidos por el RFP, elección de las relaciones ArchiMate, corrección de los puntos de vista declarados y verificación de que el contenido coincida con las Actividades 4 y 5 del informe.

**Correcciones aplicadas al resultado de la IA**

| Qué propuso la IA | Qué se corrigió | Por qué |
| :--- | :--- | :--- |
| Ocho componentes de aplicación, uno por módulo | Se agruparon en `srm-core` (siete) y `srm-subastas` (uno) | Coherencia con el monolito modular de la Actividad 5 |
| Una carpeta "Data" para la capa de datos | Los `DataObject` se movieron a la capa de aplicación y la capa de datos quedó como vista | ArchiMate 3.2 no tiene capa de datos |
| Vista de migración con punto de vista de estructura de aplicación | Se eliminó el punto de vista incorrecto y se documentó el correcto | La vista de plateaus es de implementación y migración |
| Paquetes de trabajo sin duración | Se agregó duración y dependencia en la documentación de cada paquete | Requisito 1.3 del enunciado |

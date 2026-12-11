# Tabla de Supuestos y Dimensionamiento

## 1. Dimensionamiento Operativo

| Variable del RFP | Valor Definido | Justificación Técnica y Operativa |
| :--- | :--- | :--- |
| Usuarios internos | 300 usuarios | Cubre compradores, aprobadores, personal de bodega, áreas solicitantes, finanzas, auditoría y analistas de datos |
| Proveedores registrados (hoy) | 2,000 proveedores | Base inicial a migrar desde las hojas de cálculo y el gestor documental legado (RI-04) |
| Proveedores registrados (a 3 años) | 5,000 proveedores | Proyección de crecimiento anual del 35 % en el catálogo del marketplace |
| Eventos de cotización y licitación al año | 1,200 eventos/año | Promedio de 100 eventos mensuales entre RFI, RFQ y RFP recurrentes |
| Subastas al año | 150 subastas/año | Promedio de 12 a 13 subastas mensuales para compras de alto volumen o liquidación de activos |
| Documentos nuevos al año | 45,000 documentos/año | Incluye expedientes de proveedores, versiones de cotización, órdenes de compra, contratos, entregas y facturas FEL |
| Productos en catálogo | 25,000 productos | Distribuidos en 40 familias y 350 subfamilias (RF-03) |
| Bodegas y ubicaciones | 4 bodegas / 12,000 ubicaciones | Centros de distribución regionales estructurados bajo la jerarquía de 8 niveles (RF-06) |

## 2. Parámetros No Funcionales y Concurrencia

| Requerimiento | Parámetro | Valor Definido | Impacto en la Arquitectura |
| :--- | :--- | :--- | :--- |
| RNF-04 | Plazo de parcheo de vulnerabilidades | Críticas: 7 días / Altas: 30 días | Automatización mediante pipeline CI/CD y escaneo de contenedores |
| RNF-06 | Retención de bitácora de auditoría | 5 años mínimo | Almacenamiento inalterable en Amazon S3 Glacier / Object Lock y exportación a SIEM (INT-07) |
| RNF-08 | Disponibilidad mensual | 99.5 % normal / 99.9 % en ventanas de cierre y subastas | Despliegue Multi-AZ en AWS con mínimo 2 nodos stateless detrás de un Application Load Balancer |
| RNF-09 | Continuidad del negocio | RTO: 4 horas / RPO: 1 hora | Supuesto adoptado con réplicas en región secundaria AWS y respaldos cada 60 minutos |
| RNF-11 | Usuarios simultáneos habituales | 500 usuarios concurrentes (p95 < 3 s) | Caché distribuida en Amazon ElastiCache (Redis) para consultas de catálogo y sesiones |
| RNF-12 | Picos de carga en subastas | 100 participantes simultáneos por subasta | Servicio dedicado de subastas basado en WebSockets con procesamiento en memoria y persistencia asíncrona |
| RNF-13 | Referencia única de tiempo | Sincronización NTP en zona UTC-6 (Guatemala) | Uso exclusivo de Amazon Time Sync Service en todos los servidores de aplicación y base de datos |
| RNF-15 | Plazo de ejecución del plan de salida | 30 días calendario | Exportación automatizada de datos en CSV/JSON/XML y descarga masiva de archivos originales desde S3 |
| RNF-17 | Ambientes separados | Producción, pruebas y capacitación | Entornos aislados en AWS sin costo adicional para pruebas UAT/carga y capacitación por rol |
| RNF-20 | Ventanas de mantenimiento | Fuera de horario laboral y cierres | Actualizaciones sin interrupción fuera de ventanas de eventos y subastas programados |

## 3. Reglas de Aprobación por Monto

Para los procesos BPMN 2 (Publicación de eventos), 3 (Adjudicación) y 4 (Emisión de órdenes de compra), se establecen los siguientes umbrales en quetzales (GTQ):

- Menor o igual a Q 25,000.00: aprobación automática del sistema o visto bueno simple del Comprador
- De Q 25,000.01 a Q 150,000.00: requiere aprobación de Jefatura de Compras (Nivel 1)
- Mayor a Q 150,000.00: requiere aprobación de Jefatura de Compras (Nivel 1) y Gerencia Financiera (Nivel 2)

## 4. Metas Internas del Equipo (no son cifras del RFP)

Estas metas se usan en la vista de motivación (Actividad 1.2) y en la cadena de valor (Actividad 2). **Deben citarse siempre como supuesto propio del grupo**, nunca como cifra publicada por la organización.

| Meta | Valor asumido | Cómo se mide | Uso |
| :--- | :--- | :--- | :--- |
| Ahorro frente al precio de referencia | 8 % a 12 % | Reporte RF-08.12 (ahorro frente al precio de referencia) | Objetivo de la Actividad 1.2 y generador de margen de la Actividad 2 |
| Reducción del tiempo de ciclo de compra y adjudicación | 30 % | Reporte RF-08.12 (tiempo de ciclo) | Objetivo de la Actividad 1.2 |
| Proveedores activos con expediente vigente y aprobado | 100 % | Reporte RF-08.11 (proveedores por estado y vencimiento) | Objetivo de la Actividad 1.2 |
| Disponibilidad | 99.5 % mensual / 99.9 % en cierres | Monitoreo de servicio (RNF-08) | Requisito del RFP, no meta propia |

> Nota de coherencia: la disponibilidad no es una meta del equipo sino un requisito (RNF-08); se listó para que no se confunda con los tres indicadores propios.

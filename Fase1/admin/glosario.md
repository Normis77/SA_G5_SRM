# Glosario

## 1. Roles del sistema

| Nombre oficial | Responsabilidad en la plataforma |
| :--- | :--- |
| Proveedor | Mantiene sus datos y documentos al dia en el portal, declara categorias, presenta cotizaciones versionadas y participa en subastas. |
| Aprobador de proveedores | Revisa, observa, aprueba o rechaza expedientes de proveedores y gestiona suspensiones o bloqueos. |
| Comprador | Administra categorias, crea y publica eventos (RFI, RFQ, RFP) y subastas, evalua ofertas y adjudica. |
| Area solicitante | Pide bienes o servicios y consulta disponibilidad de existencias en bodega. |
| Encargado de bodega | Recibe mercaderia contra orden de compra, registra diferencias, ubica productos segun su tamano y lleva existencias y kardex. |
| Administrador | Configura roles, permisos RBAC, catalogos, plantillas, reglas de aprobacion y parametros generales. |
| Auditoria | Consulta bitacoras y expedientes en modo de solo lectura. |
| Analista de datos | Crea reportes y tableros y extrae informacion hacia el almacen de datos de la organizacion. |
| Sistema | Ejecuta procesos automaticos como validacion antimalware, apertura y cierre por reloj NTP, deteccion de duplicados FEL, alertas de vencimiento y notificaciones[cite: 2, 26]. |

## 2. Modulos de la plataforma

| ID | Nombre oficial | Alcance |
| :--- | :--- | :--- |
| RF-01 | Autenticacion | SSO con Active Directory / Entra ID y Google, credenciales propias, MFA, RBAC y gestion de sesiones. |
| RF-02 | Portal de proveedores | Invitacion o autorregistro, expediente unico, carga de documentos con antimalware y aprobacion multinivel. |
| RF-03 | Categorias | Jerarquia de tres niveles (Familia, Subfamilia, Producto) y relacion muchos a muchos con proveedores aprobados. |
| RF-04 | Eventos | RFI, RFQ y RFP con apertura y cierre por reloj NTP, versionado de cotizaciones, cuadro comparativo y adjudicacion. |
| RF-05 | Subastas | Subastas (inversa inglesa, inglesa, holandesa, sobre cerrado, japonesa, rondas, multiatributo) con actualizacion en tiempo real y anti-sniping. |
| RF-06 | Operaciones y bodegas | Jerarquia de 8 niveles, clases de tamano, recepcion contra orden, kardex y alertas de reorden. |
| RF-07 | Documentos | Expediente de compra encadenado, conciliacion a tres vias, factura FEL (XML/PDF) y bitacora inalterable. |
| RF-08 | Reporteria | Constructor de reportes, capa semantica, seguridad por fila/columna y salida hacia BI o almacen de datos[cite: 2, 26]. |

## 3. Entidades de datos principales

| Entidad | Llave principal | Datos clave y relaciones |
| :--- | :--- | :--- |
| Proveedor | `ID interno de proveedor` (inmutable) | NIT o Registro Internacional como dato clave unico; se vincula con documentos, usuarios, subfamilias, ofertas y contratos. |
| Familia | `Codigo de familia` | Primer nivel del catalogo; agrupa subfamilias. |
| Subfamilia | `Codigo de subfamilia` | Segundo nivel del catalogo; pertenece a una familia y agrupa productos. |
| Producto | `Codigo de producto` | Tercer nivel del catalogo (bien o servicio); incluye clase de tamano y unidad de medida. |
| Evento | `Numero de evento` | Fechas de inicio y cierre, tipo (RFI, RFQ, RFP), categorias y proveedores invitados. |
| Oferta | `Numero de evento + ID proveedor + Version` | Cotizacion versionada; la ultima version vigente al cierre es la oferta oficial. |
| Subasta | `Numero de subasta` | Tipo de subasta, parametros, extensiones anti-sniping y ofertas ordenadas por hora del servidor. |
| Orden de compra | `Numero de orden` | Sale de la adjudicacion; se relaciona con contrato, entregas a bodega y facturas. |
| Contrato | `Numero de contrato` | Vigencia, montos, garantias, niveles de servicio y renovacion con el proveedor. |
| Factura | `Numero de autorizacion FEL` | NIT del emisor, serie, numero, montos e IVA; pasa por conciliacion a tres vias. |
| Entrega a bodega | `Numero de entrega` | Cantidades recibidas contra orden de compra, estado del bien y diferencias. |
| Ubicacion | `Codigo de ruta de 8 niveles` | Edificio, Nivel, Oficina, Bodega, Anaquel, Nivel de anaquel, Seccion y Ubicacion. |
| Existencias | `Codigo de producto + Codigo de ubicacion` | Saldo en bodega y movimientos del kardex. |
| Expediente de compra | `ID de expediente` | Agrupa y enlaza producto, cotizacion, orden de compra, contrato, factura y entrega a bodega[cite: 2, 26]. |

## 4. Procesos del ciclo de abastecimiento (BPMN)

- Inscripcion de proveedores
- Publicacion de eventos
- Adjudicacion de eventos
- Emision de ordenes de compra
- Recepcion de productos en bodega
- Recepcion de facturas[cite: 26]

## 5. Integraciones oficiales

- **INT-01:** Active Directory / Microsoft Entra ID (Entrada - SSO y grupos de usuarios internos).
- **INT-02:** Google (Entrada - SSO de proveedores).
- **INT-03:** Correo y SMS (Salida - MFA, alertas de vencimiento y notificaciones).
- **INT-04:** Sistema financiero / ERP (Ambos sentidos - proveedores aprobados, ordenes de compra, recepciones, facturas conciliadas y estado de pago).
- **INT-05:** BPM de la organizacion (Ambos sentidos - aprobaciones por monto).
- **INT-06:** Almacen de datos y BI (Salida - carga incremental y conexion de herramientas de BI).
- **INT-07:** SIEM de la organizacion (Salida - bitacoras de seguridad y auditoria).
- **INT-08:** SAT (Salida - validacion de NIT y verificacion de DTE/FEL).
- **INT-09:** Proveedor de firma electronica (Ambos sentidos - firma de ordenes de compra y contratos)[cite: 2].
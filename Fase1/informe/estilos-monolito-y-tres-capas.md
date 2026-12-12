## 5.1 Estilo monolítico

[Fuente editable](../estilos/monolito.drawio) | [Ver diagrama](../estilos/monolito.png)

### Organización de los módulos

En el estilo monolítico, los ocho módulos del SRM (Autenticación, Portal de proveedores, Categorías, Eventos, Subastas, Operaciones y bodegas, Documentos y Reportería) son paquetes de un mismo código fuente que se compila y despliega como una sola unidad. Todos comparten proceso, memoria y un único esquema de base de datos, y se comunican mediante llamadas directas en memoria: por ejemplo, Eventos invoca directamente las clases del Portal de proveedores para verificar que un proveedor está aprobado. La separación entre módulos depende solo de la disciplina del equipo, porque nada impide técnicamente que un módulo lea las tablas de otro. El módulo de Subastas, incluido su canal WebSocket, se ejecuta dentro del mismo proceso que el resto del sistema. Para atender la carga se ejecutan varias instancias idénticas del monolito detrás del balanceador.

### Caché, sesión, lectura/escritura y proxy inverso

- **Proxy inverso:** se ubica frente a todas las instancias. Termina TLS 1.3, aplica el WAF y reparte el tráfico; las conexiones WebSocket de subastas requieren sesión fija hacia una misma instancia.
- **Sesión:** se guarda en Redis y la usa la capa web del monolito. Si se guardara en la memoria de cada instancia, la caída de una instancia cerraría la sesión de sus usuarios.
- **Caché:** es local, en la memoria de cada instancia, y la usa principalmente Categorías. Cada instancia tiene su propia copia, por lo que puede haber diferencias temporales entre instancias cuando se modifica el catálogo.
- **Lectura/escritura:** la capa de acceso a datos compartida envía las escrituras al PostgreSQL primario y las consultas de Reportería a la réplica de solo lectura.

### Flujo: un proveedor sube una versión de cotización antes del cierre

1. El proveedor envía el archivo y los precios por HTTPS; el proxy termina TLS y envía la petición a cualquier instancia.
2. La capa web valida la sesión en Redis y llama al módulo Eventos.
3. Eventos llama directamente en memoria al Portal de proveedores para confirmar que el proveedor está aprobado e invitado.
4. Eventos obtiene la hora del servidor sincronizada por NTP y la compara con la fecha de cierre. Si el evento ya cerró, rechaza la carga (RF-04.5).
5. El archivo se analiza contra malware y se guarda cifrado en el almacenamiento de objetos con su hash.
6. En una sola transacción sobre el esquema compartido se inserta la nueva versión de la oferta con el sello de tiempo del servidor y se registra la bitácora (RF-04.6).
7. Se responde al proveedor con la confirmación y el número de versión.

Todo el flujo ocurre dentro de un mismo proceso, lo que lo hace simple y rápido. Sin embargo, el análisis antimalware y la carga del archivo consumen recursos de la misma instancia que atiende al resto de usuarios.

### Ventajas, desventajas y riesgos frente a los RNF

| RNF | Evaluación |
|---|---|
| **Disponibilidad (RNF-08)** | Se alcanza el 99.5 % con varias instancias y sesión en Redis. El riesgo es que un error en cualquier módulo, como una fuga de memoria en Reportería, puede detener toda la instancia, incluidas las subastas. Cada despliegue reinicia todo el sistema, lo que complica cumplir el 99.9 % en ventanas de eventos y RNF-20. |
| **Picos de carga al cierre (RNF-12)** | Solo se puede escalar el monolito completo. Para soportar 100 participantes en una subasta o muchos proveedores cargando archivos al cierre, hay que replicar también módulos que no lo necesitan, lo que aumenta el costo. Las conexiones WebSocket compiten por memoria e hilos con las peticiones normales. |
| **Seguridad (RNF-02 a RNF-06)** | Hay una sola superficie de despliegue que proteger y una sola configuración de cifrado. Pero una vulnerabilidad en una dependencia de cualquier módulo expone todo el sistema, y el parcheo (RNF-04) obliga a probar y redesplegar todo. |
| **Plan de salida (RNF-15)** | Al haber una sola base de datos, exportar todos los datos en formatos abiertos es directo. El riesgo es que el esquema compartido crece sin fronteras claras entre módulos, lo que dificulta documentar qué tabla pertenece a qué parte del negocio. |

**Ventajas generales:** es el estilo más simple de desarrollar, probar de extremo a extremo y operar, con el menor tiempo de entrega inicial. **Desventajas:** alto acoplamiento, escalado poco eficiente y despliegues de todo o nada. **Riesgo principal:** con el tiempo, la falta de fronteras entre módulos lo convierte en un sistema difícil de modificar.

---

## 5.4 Estilo de tres capas

[Fuente editable](../estilos/tres-capas.drawio) | [Ver diagrama](../estilos/tres-capas.png)

### Organización de los módulos

En el estilo de tres capas, el sistema se divide horizontalmente por responsabilidad técnica, no por módulo de negocio:

- **Capa 1, presentación:** la aplicación web adaptable (portal de proveedores y portal interno), un servidor web o BFF (backend for frontend) que gestiona la sesión y una pasarela WebSocket para las subastas.
- **Capa 2, lógica de negocio:** una API REST documentada con OpenAPI y autenticación OAuth 2.0 (RNF-18), con un servicio por módulo (ServicioEventos, ServicioProveedores, etc.) y el planificador de cierres.
- **Capa 3, datos:** la capa de acceso a datos, PostgreSQL primario y réplica, y el almacenamiento de objetos.

Cada módulo del SRM queda repartido en las tres capas: por ejemplo, Eventos tiene pantallas en la capa 1, un servicio en la capa 2 y repositorios en la capa 3. La regla del estilo es que cada capa solo llama a la capa inmediatamente inferior. Cada capa puede desplegarse y escalarse en servidores distintos.

### Caché, sesión, lectura/escritura y proxy inverso

- **Proxy inverso:** se ubica frente a la capa de presentación. Termina TLS 1.3, aplica el WAF y envía las conexiones WebSocket con sesión fija a la pasarela de subastas. La capa de negocio y la de datos no son accesibles desde Internet.
- **Sesión:** vive en la capa de presentación. El BFF la guarda en Redis y envía a la capa de negocio un token OAuth 2.0, por lo que los servidores de aplicación no guardan estado.
- **Caché:** vive en la capa de negocio, en Redis compartido. La usa principalmente ServicioCategorias para el catálogo, y es consistente entre todos los servidores.
- **Lectura/escritura:** la capa de acceso a datos envía las escrituras al primario y las consultas de ServicioReportes a la réplica.

### Flujo: un proveedor sube una versión de cotización antes del cierre

1. El proveedor envía la cotización desde la aplicación web; el proxy termina TLS y la dirige al BFF de la capa de presentación.
2. El BFF valida la sesión en Redis y llama a la API de negocio con el token del usuario.
3. ServicioEventos consulta a ServicioProveedores si el proveedor está aprobado e invitado.
4. ServicioEventos compara la hora NTP del servidor con la fecha de cierre y rechaza la carga si el evento ya cerró (RF-04.5).
5. ServicioEventos pide a la capa de datos guardar el archivo cifrado con su hash y registrar la nueva versión de la oferta con sello de tiempo y bitácora (RF-04.6).
6. La respuesta regresa por la capa de negocio y la de presentación hasta el proveedor.

El flujo es claro y predecible, pero cada petición atraviesa tres capas y al menos dos saltos de red, lo que agrega latencia que hay que considerar en el objetivo de p95 menor a 3 segundos (RNF-11).

### Ventajas, desventajas y riesgos frente a los RNF

| RNF | Evaluación |
|---|---|
| **Disponibilidad (RNF-08)** | Cada capa se replica de forma independiente y los servidores de aplicación no guardan estado, lo que favorece el 99.5 %. Pero la capa de negocio sigue siendo un solo bloque: una falla en un servicio afecta a toda la capa, incluidas las subastas. |
| **Picos de carga al cierre (RNF-12)** | Se puede escalar por separado la capa de presentación, por ejemplo la pasarela WebSocket durante una subasta. Pero no se puede escalar solo ServicioEventos o ServicioSubastas; hay que escalar toda la capa de negocio. |
| **Seguridad (RNF-02 a RNF-06)** | Es su punto más fuerte: la separación en capas permite zonas de red distintas, de modo que la base de datos solo es accesible desde la capa de negocio (defensa en profundidad, RNF-05). La API de negocio con OAuth 2.0 centraliza la autorización. |
| **Plan de salida (RNF-15)** | La capa de datos está centralizada y bien delimitada, lo que facilita la exportación. Sin embargo, como los módulos no son dueños de sus datos, el esquema puede volverse compartido y acoplado, igual que en el monolito. |

**Ventajas generales:** es un estilo muy conocido, fácil de entender para cualquier equipo, con buena separación de responsabilidades técnicas y de seguridad por red. **Desventajas:** los cambios de negocio suelen tocar las tres capas a la vez, y la lógica de negocio tiende a depender de la tecnología de la capa de datos, lo que dificulta las pruebas aisladas. **Riesgo principal:** que la capa de negocio se convierta en un monolito interno, con servicios que se llaman entre sí sin fronteras claras entre módulos.
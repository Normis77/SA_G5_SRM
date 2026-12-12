# Actividad 5 · Plantilla de análisis por estilo

Cada estilo se presenta con un diagrama de componentes y una explicación de 1 a 2 páginas. Para redactar una sección, copia el bloque Markdown de abajo, sustituye los campos entre llaves y desarrolla las indicaciones con los nombres de tu diagrama. Los dos análisis de la Persona 5 sirven como ejemplo de extensión y detalle. [Monolito y tres capas](estilos-monolito-y-tres-capas.md)

| Sección | Estilo | Nombre de archivo para el diagrama y el PNG |
|---|---|---|
| 5.1 | Monolítico | `monolito` |
| 5.2 | Microservicios | `microservicios` |
| 5.3 | Hexagonal | `hexagonal` |
| 5.4 | Tres capas | `tres-capas` |
| 5.5 | Cebolla | `cebolla` |

```markdown
## {Sección} Estilo {nombre del estilo}

[Fuente editable](../estilos/{archivo}.drawio) | [Ver diagrama](../estilos/{archivo}.png)

### Organización de los módulos

{Ubica Autenticación, Portal de proveedores, Categorías, Eventos, Subastas, Operaciones y bodegas, Documentos y Reportería en el diagrama. Explica qué componentes se despliegan juntos y cómo se comunican. Usa la consulta de Eventos al Portal de proveedores como ejemplo de dependencia.}

### Caché, sesión, lectura/escritura y proxy inverso

- **Proxy inverso.** {¿Dónde recibe la conexión del proveedor, dónde termina TLS y a qué componente dirige la petición?}
- **Sesión.** {¿Quién valida la sesión, dónde se guarda y qué ocurre si la siguiente petición llega a otra instancia?}
- **Caché.** {¿Quién consulta el catálogo en caché y cómo se actualiza esa copia cuando cambia una categoría?}
- **Lectura/escritura.** {¿Quién registra una versión de oferta y de dónde obtiene Reportería los datos para sus consultas?}

### Flujo: un proveedor sube una versión de cotización antes del cierre

1. {Sigue el archivo y los precios desde el navegador hasta el componente que recibe la petición.}
2. {Identifica quién valida la sesión y comprueba que el proveedor esté aprobado e invitado al evento.}
3. {Explica dónde se decide si la oferta llegó a tiempo, usando la hora del servidor sincronizada por NTP. Indica la respuesta si el plazo venció.}
4. {Describe el análisis antimalware, el almacenamiento cifrado del archivo y el registro de su hash.}
5. {Indica quién conserva las versiones previas, registra la nueva versión con su sello de tiempo y deja constancia en la bitácora.}
6. {Muestra cómo vuelve la confirmación con el número de versión. Identifica qué paso puede retrasarla bajo carga.}

### Ventajas, desventajas y riesgos frente a los RNF

| RNF | Evaluación |
|---|---|
| Disponibilidad (RNF-08) | {¿Qué componente puede fallar, qué funciones seguirían disponibles y cómo influye esto en las metas de 99,5 % mensual y 99,9 % durante eventos y subastas?} |
| Picos de carga al cierre (RNF-12) | {Si muchos proveedores suben archivos al cierre o participan 100 usuarios en una subasta, ¿qué componente se satura y cuál se puede escalar por separado?} |
| Seguridad (RNF-02 a RNF-06) | {Vincula el cifrado, el desarrollo seguro, el parcheo, los privilegios y la auditoría con los componentes responsables. Identifica un riesgo concreto del estilo.} |
| Plan de salida (RNF-15) | {¿Cómo se reúnen datos y documentos para exportarlos en formatos abiertos y entregar los originales en 30 días? ¿Qué dificulta completar la entrega y el borrado certificado posterior?} |

**Ventaja principal.** {Decisión del estilo y beneficio para el SRM.}

**Desventaja principal.** {Costo o limitación que introduce esa decisión.}

**Riesgo principal.** {Situación concreta y consecuencia para el proveedor o la organización.}
```

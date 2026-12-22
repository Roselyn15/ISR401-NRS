# Registro de correcciones

Este archivo conserva, fuera del PDF, el registro de correcciones que pide la guía. Se mantiene en paralelo con la sección 2 del documento (`TA-PFC-02/secciones/02_correcciones.tex`).

## Observaciones del docente sobre la entrega 1

| Observación | Corrección | Dónde | Estado |
|---|---|---|---|
| Frases de asistente en `INTEGRIDAD.md` y el manifiesto | Jeanpierre reescribió los dos archivos | `ed92857`, `88f6e40`, `9e1c533` | Parcial: falta revisar frases parecidas |
| `ENTR-03` anterior a su grabación | Quedó anulada: se subió por error el archivo de una simulación. No se usó para los requisitos | C-02; `7f0e00a` | Anulada |
| Registro de contacto llenado el 21/11 | La reunión fue el 18, pero los datos se llenaron el 21 | C-06; `REGISTRO_CONTACTO.md` | No hay registro hecho el mismo día |
| Consentimientos firmados antes de cada entrevista | Se declaró la limitación, sin cambiar fechas | Sección 3.3 del informe | Abierta: las fechas escritas no demuestran que la firma fuera previa |
| Videos titulados «Reunión con…» | Se explicó que es el nombre que pone Teams a la grabación | `MANIFIESTO.md`, videos | Cerrada |

## A. Correcciones de la entrega 1 que se arrastran

| ID | Hallazgo | Corrección | Respaldo | Estado |
|---|---|---|---|---|
| C-01 | El cliente figuraba como «Anaranjoa-UX» (una cuenta de GitHub) | Se fijó El Balcón Restaurant en portada, pie, ficha y README | `INTEGRIDAD.md` §1; `ed92857` | Cerrada |
| C-02 | La transcripción `ENTR-03` es anterior a su grabación | Se descartó `ENTR-03` como evidencia (se conserva como antecedente) | `INTEGRIDAD.md` §3 y §4; `88f6e40`, `1434f23` | Cerrada |
| C-03 | El cierre de caja se reportaba como «unas 12 h» sin respaldo | Se cambió por «aproximadamente una hora o más» | `INTEGRIDAD.md` §5.1; `f8190f6` | Cerrada |
| C-04 | Fechas de sesión distintas a las de los archivos | Se documentó la fecha real de cada sesión | `INTEGRIDAD.md` §2 y §5; `ed92857` | Cerrada |
| C-05 | Etiquetas de consentimiento distintas del rol declarado | Se aclaró el rol declarado en cada transcripción | `MANIFIESTO.md`; `9e1c533` | Cerrada |
| C-06 | Registro de primer contacto llenado el 21/11 con información del 18/11 | Se añadió nota de transparencia | `REGISTRO_CONTACTO.md`; `1434f23` | Cerrada |
| C-07 | Afirmaciones sobre los PDF sin contrastar con los videos | Se comparó fecha interna del PDF con el fin de la grabación | `INTEGRIDAD.md` §5; `2c9df78` | Cerrada |
| C-08 | Desbordes y márgenes ajustados en el PDF | Se ampliaron márgenes y se ajustaron tablas | `1904549` | Cerrada |
| C-09 | Plan e instrumentos no integrados al documento | Se integraron en las secciones 6 a 8 | `4b3cb19` | Cerrada |

## B. Correcciones hechas en esta entrega

Estas salieron de nuestra revisión interna del borrador contra la guía-rúbrica, con asistencia de una herramienta de IA (ver la declaración en el documento). **No provienen de observaciones del docente.**

La columna «Commit» indica dónde se ve el texto ya corregido en este repositorio. Antes citaba identificadores que no existen aquí (de C-10 a C-17) o decía «este día» (C-18 y C-19).

| ID | Hallazgo | Corrección | Commit | Estado |
|---|---|---|---|---|
| C-10 | RF-25 mezclaba auditoría de inventario y de decisiones de IA | Se separó en RF-25 (inventario) y RF-26 (decisiones sobre sugerencias) | `cda4225` | Cerrada |
| C-11 | El módulo de IA aparecía como actor externo; faltaba el caso de modificar un pedido enviado | Se retiró como actor y se creó CU-04 | `c39e02e` | Cerrada |
| C-12 | CU-05 cerraba el pedido antes de cobrar; CU-07 no admitía pago mixto | Se corrigieron ambos flujos | `c39e02e` | Cerrada |
| C-13 | MoSCoW sin columnas separadas de valor y riesgo | Se añadieron ambas columnas | `c39e02e` | Cerrada |
| C-14 | La tabla y la figura de dependencias no coincidían | Se igualaron y la figura se dividió en tres áreas | `cda4225` (tabla), `314e641` (figura) | Cerrada |
| C-15 | Actores de CU-05 y CU-15 distintos entre texto, tabla y diagrama | Se igualaron | `c39e02e` (texto y tabla), `314e641` (diagrama) | Cerrada |
| C-16 | Afirmaciones sin respaldo en las fuentes | Se reformularon o retiraron las identificadas | `cda4225` | Parcial: falta comprobar el resto (ver `evidencias/COMPROBACION_FUENTES.md`) |
| C-17 | La matriz de trazabilidad no coincidía con los casos de uso | Se alinearon cinco requisitos | `cda4225`, `a6fb9df` | Cerrada |
| C-18 | Faltaban referencias para UML y MoSCoW | Se agregaron las dos. La cita de MoSCoW se perdió al editar la sección 6 y se volvió a poner | `c39e02e`, `185f9d8` | Cerrada |
| C-19 | No había glosario | Se agregó la sección Glosario | `c6dd855` | Cerrada |
| C-20 | CU-14 dejaba la compra en manos de inventario, contra la resolución de C-6 | Se añadió la aprobación de `AD-01` en el caso, la tabla de actores y la figura 2 | `2981036` | Cerrada; falta validar con `AD-01` |
| C-21 | Las prioridades de RF-18, RF-21 y RF-22 no estaban bien justificadas | Se corrigió el riesgo y se explicó cada caso | `3d2b4fc` | Cerrada |
| C-22 | Había funciones supuestas en los casos de uso sin requisito | Se declararon pendientes, con lo que falta preguntar | `8752974` | Parcial: falta la respuesta de `AD-01` |

## C. Abierto

- Añadir las correcciones que se suban después del commit `185f9d8`.
- Comprobar cada fuente contra transcripciones y consentimientos.
- Evidencias que el docente pueda abrir, sin publicar lo que no tiene permiso.
- Validación con la administradora, observación de un turno y un segundo conflicto real.

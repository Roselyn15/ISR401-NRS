# Nota de integridad de las evidencias — TA-PFC-E1

Esta nota la escribo yo, Jeanpierre Robinson, líder del equipo. La actualizo
después de volver a revisar los archivos. No es una defensa: es lo que encontré,
incluido lo que no puedo sostener.

## 1. El nombre del cliente

«Anaranjoa-UX» era el nombre de una cuenta de GitHub de un integrante, no el
nombre del restaurante. El cliente es **El Balcón Restaurant**, en Quevedo, Los
Ríos. Ya corregí el nombre en la portada, el pie de página, la ficha del
proyecto y el README.

Para dejar ese nombre corregido se reescribió el historial antes de esta
entrega. No lo vuelvo a tocar: los push y force-push reales quedan en los
registros de GitHub y no los he borrado.

## 2. Las horas de Teams: están en hora de Ecuador

El nombre de la grabación de Teams trae la fecha y la hora. Dudaba si estaba en
UTC, porque 23:18 en UTC serían las 18:18 de Ecuador. Lo comprobé dentro del
propio MP4: el campo `creation_time` de la cabecera del video dice
`2026-11-19 04:18:24 UTC`, que en Ecuador (UTC-5) es el **18/11 a las
23:18:24**. La otra grabación dice `2026-11-21 19:47:09 UTC`, que aquí es el
**21/11 a las 14:47:09**. Es decir, el nombre del archivo está en hora local,
no en UTC.

Eso confirma que ENTR-02 fue el 18/11 a las 23:18 y ENTR-03 el 21/11 a las
14:46. La duda del UTC queda descartada con el archivo, no con mi memoria.

## 3. ENTR-03: la transcripción es anterior a la grabación

Aquí está el problema que no había resuelto. El PDF `ENTR-03.pdf` tiene fecha
interna de creación del **20/11 a las 22:48:12** y el archivo se guardó a las
22:48:46. La grabación de Teams de ENTR-03 empieza el **21/11 a las 14:47:09** y
dura 19:28. Entre una y otra hay casi dieciséis horas. Un archivo no puede
transcribir una sesión que todavía no ha ocurrido. Por eso el PDF no es la
transcripción de esa grabación, y no puedo presentarlo como si lo fuera.

Seguí la pista de los archivos de esa noche. En `Downloads` están `files.zip`
(descargado el 20/11 a las 22:49) y `files (1).zip` (22:52). El primero trae
`ENTR-03 (2).pdf`, del 20/11 a las 22:24: es una entrevista **simulada** de un
mesero, con las mismas respuestas de ejemplo de `003.pdf`; no es una sesión de
El Balcón. El segundo trae el `ENTR-03.pdf` actual, de 8 páginas y 2.949
palabras, con una auxiliar de cocina. Los dos PDF son anteriores a la grabación
del 21/11.

También encontré `ensayo_entrevista_SH01_20261120.mp3`, creado el 20/11 a las
22:05 y de 10:35. Por el nombre y la hora es un ensayo de esa noche, no una
entrevista de campo. No puedo demostrar que ese ensayo sea la fuente del PDF,
pero sí que esa noche se estaba produciendo material de práctica, no una sesión
con la participante.

El manifiesto que se subió el 21/11 dice que el 20/11 hubo un intento que no se
guardó y que la sesión se repitió el 21/11. Eso es un relato del equipo. Los
archivos no lo demuestran: del 20/11 no queda grabación, solo el PDF; y del
21/11 queda el video, pero no hay ninguna transcripción hecha a partir de él.
Los archivos de ENTR-03 muestran que el adendum se guardó el 21/11 a las 14:17
y la foto del consentimiento a las 17:54. Eso es el orden de los archivos, no
la fecha de firma: la fecha manuscrita del formulario no se lee con fiabilidad
en la copia digital, así que no afirmo que el consentimiento haya sido firmado
antes ni después de la sesión. Lo único que sostengo es que el PDF de la
transcripción es del 20/11 y la grabación del 21/11, y que no hay una
transcripción hecha de esa grabación.

## 4. Qué hago con ENTR-03

La descarto como evidencia válida y la dejo para repetir. No le pongo una fecha
nueva ni la doy por buena con el video del 21/11, porque el video no tiene
transcripción y el PDF no sale de él. Para repetirla necesito consentimiento
firmado antes de grabar, grabación de audio y video, y transcripción hecha de
esa grabación. Cuando exista, la registro con su fecha, duración y huella.

Mientras tanto, el informe no puede seguir usando los datos de ENTR-03 (45
pedidos, 85 en día de mayor movimiento, conteo de insumos, domicilio y seis
proveedores) como hallazgos. Esos datos salen del PDF del 20/11. Roselyn tiene
que reescribir los hallazgos y la trazabilidad con ENTR-01, ENTR-02 y ENTR-04;
si luego se repite ENTR-03, se agrega. La ficha de alcance ya no dice «cuatro
entrevistas»: dice tres verificadas y una por repetir.

> **Nota añadida el 2026-12-22 (Robinson Espinoza Jeanpierre).** ENTR-03 queda anulada. La entrevista se realizó dos veces y, por error, quedó registrada la transcripción que no correspondía (la que no debía usarse). Por eso ENTR-03 no se utilizó en los hallazgos, requisitos ni trazabilidad de este trabajo. No se repetirá ni se incorporará. El texto anterior se conserva sin cambios.

## 5. Lo que sí queda en pie

ENTR-01 (18/11), ENTR-02 (18/11 a las 23:18) y ENTR-04 (20/11) tienen video,
audio, transcripción y consentimiento. La fecha manuscrita de los
consentimientos no se lee y no afirmo que fueran anteriores a las sesiones.

> **Nota añadida el 2026-12-22.** El texto anterior se conserva como se escribió.
> Robinson Espinoza Jeanpierre volvió a abrir los formularios originales y leyó estas fechas
> manuscritas: ENTR-01, 18/11/2026; ENTR-02, 19/11/2026; ENTR-04, 20/11/2026. No se
> cambió ninguna fecha. La consecuencia para cada sesión está en la sección 3
> del informe de la entrega 2 (`TA-PFC-02/secciones/03_ejecucion.tex`).

Para comprobar que cada PDF no es anterior a su video, comparé la fecha interna
de creación de cada PDF con el fin de la grabación. Los tiempos locales están
en hora de Ecuador (UTC-5).

| Código | Inicio del video | Duración | Fin del video (local) | PDF (fecha interna) | Resultado |
|---|---|---|---|---|---|
| ENTR-01 | 2026-11-18 04:11:57 UTC = 17/11 23:11:57 | 21:26 | 17/11 23:33:23 | 20/11 22:19:21 | PDF posterior |
| ENTR-02 | 18/11 23:18:24 | 17:23 | 18/11 23:35:47 | 20/11 22:19:21 | PDF posterior |
| ENTR-04 | sin marca en el MP4 | 14:43 | no determinable | 20/11 22:19:21 | no comparable |

La fecha 18/11 de ENTR-01 es la etiqueta del archivo y del manifiesto; la
cabecera del video está en UTC y, en hora local, la sesión empezó el 17/11 a
las 23:11:57. Lo dejo anotado para que no se lea como una fecha distinta.

Los tres PDF tienen la misma fecha interna (20/11 a las 22:19:21), lo que
indica que se generaron en un mismo lote. Eso descarta que sean anteriores a
los videos de ENTR-01 y ENTR-02, pero no prueba por sí solo que cada PDF se
haya transcrito de esa grabación. En ENTR-04 el MP4 no trae marca de creación
(`mvhd`, `tkhd` y `mdhd` en cero) y el MP3 no trae fecha, así que la
comparación no es posible; queda como limitación, no como descarte.

Por eso el informe ya no dice «tres entrevistas verificadas»: dice «tres
entrevistas de campo», y esta nota es la que sostiene qué se comprobó y qué no.

### 5.1. El cierre de caja de ENTR-04

La cifra anterior decía «unas 12 h» y el texto nuevo dice «aproximadamente una
hora o más». La transcripción de ENTR-04 dice: «Cerrar la caja de manera diaria
y pasar todo al Excel, lo cual me toma aproximadamente una hora o más». La
cifra de 12 h no tenía respaldo en la transcripción; por eso se corrigió y se
conserva la formulación de la participante.

## 6. La declaración de inteligencia artificial

La declaración de la sección 4 de la ficha de alcance quedó actualizada con las
tres sesiones registradas: OpenCode el 19/11/2026, OpenAI Codex el 5/12/2026 y
la revisión con OpenCode y Claude el 12/12/2026. Las herramientas no realizaron
entrevistas, no autenticaron archivos privados y no generaron evidencia de
campo. El contenido técnico, las decisiones de alcance y la responsabilidad de
lo publicado son del equipo; esta nota no sustituye esa declaración.

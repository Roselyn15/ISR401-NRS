# Nota de integridad de las evidencias — TA-PFC-E1

Esta nota la escribo yo, Jeanpierre Robinson, líder del equipo. No es una
defensa ni un trámite: es la explicación de cómo quedaron las fechas y las
grabaciones, para que se puedan comprobar contra los archivos.

## 1. El nombre del cliente

«Anaranjoa-UX» era el nombre de una cuenta de GitHub de un integrante, no el
nombre del restaurante. El cliente es **El Balcón Restaurant**, en Quevedo, Los
Ríos. Ya corregí el nombre en la portada, el pie de página, la ficha del
proyecto y el README.

Para dejar ese nombre corregido se reescribió el historial antes de esta
entrega. No lo vuelvo a tocar: los push y force-push reales quedan en los
registros de GitHub y no los he borrado.

## 2. Las fechas de las entrevistas

Las fechas no las fijé por conveniencia ni por acuerdo. Salen de los archivos.
Dos entrevistas las hice por Teams y la grabación original sigue en mi OneDrive
con la fecha y la hora en el nombre; esa es la referencia que uso.

| Entrevista | Rol | Fecha real de la sesión | Archivo que lo prueba |
|---|---|---|---|
| `ENTR-01` | Administradora | 2026-11-18 | video y audio guardados con `20261118` |
| `ENTR-02` | Cocinera | 2026-11-18, 23:18 | grabación de Teams `…-20261118_231804-…mp4` |
| `ENTR-03` | Auxiliar de cocina | 2026-11-21, 14:46 | grabación de Teams `…-20261121_144654-…mp4` |
| `ENTR-04` | Cajera | 2026-11-20 | video y audio guardados con `20261120` |

En el manifiesto anterior `ENTR-02` figuraba como 19/11. La corregí al **18/11 a
las 23:18**, que es la fecha del archivo original de Teams. El audio y el
consentimiento conservan `19/11` en el nombre porque ya estaban guardados así;
la huella SHA-256 es la que identifica el archivo, no el nombre.

En `ENTR-03` el PDF de la transcripción tiene fecha de guardado del 20/11 a las
22:48, anterior a la sesión. Esa es la fecha del archivo, no la de la
entrevista: la sesión fue el **21/11 a las 14:46**, como muestra la grabación
original de Teams. No uso la fecha del PDF para fechar la sesión.

## 3. Las grabaciones

`ENTR-02` y `ENTR-03` las hice por Teams con mi cuenta. Por eso la grabación
original aparece como «Reunión con JEANPIERRE ROBINSON ESPINOZA»: ese es el
nombre de la reunión, no el de la persona entrevistada.

Comparé las huellas y los videos `EV-11` y `EV-12` son byte a byte iguales a esas
dos grabaciones originales de Teams. Eso es lo que permite fechar la sesión sin
depender del nombre que le puse al video después:

| Grabación original de Teams | SHA-256 |
|---|---|
| `Reunión con JEANPIERRE ROBINSON ESPINOZA-20261118_231804-…mp4` | `4D1FF87FE2BD9112DE725765084B8BE099ED7BE42CFBCE39008377D86C53670C` |
| `Reunión con JEANPIERRE ROBINSON ESPINOZA-20261121_144654-…mp4` | `03713F4334838FFCAD17ABC97F7B6979F10C37E8C7310A25499396C21D4C7535` |

`ENTR-01` y `ENTR-04` no salieron de Teams; las grabé de otra forma y por eso no
aparecen en esa carpeta.

## 4. Consentimientos y audios

Los cuatro consentimientos me llegaron como fotografías el 21/11. La fecha
manuscrita no se lee bien en la copia digital, así que no afirmo que fueran
antes de las entrevistas. Lo que sí hago es no publicar las fotos, porque traen
cédulas y firmas.

Los audios me llegaron el 21/11 en el ZIP `audio.p.zip`. Los guardé con el
código de cada entrevista y las duraciones que registro son las del archivo.

Los adendums `EV-07` a `EV-09` documentan ítems que la herramienta de
transcripción no incluyó en el PDF original. No los presento como consentimiento
obtenido después: solo documentan esos ítems. El ítem de
depósito en repositorio abierto de `ENTR-03` quedó sin respuesta y no lo completé
con un «sí» supuesto.

## 5. Cómo se comprueba

Todo lo que está en el manifiesto lo saqué de los archivos. Si alguien recalcula
las huellas con `Get-FileHash -Algorithm SHA256` sobre los originales de
`@uteq.edu.ec`, le tienen que dar iguales a las que dejé escritas. En el
repositorio público solo quedan el nombre, la fecha, la duración y la huella; los
archivos con datos personales no se publican.

La declaración de uso de inteligencia artificial está en la sección 4 del
informe. Esta nota no la modifica.

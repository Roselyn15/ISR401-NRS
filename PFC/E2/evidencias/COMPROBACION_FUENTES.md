# Comprobación de fuentes contra transcripciones y consentimientos

**Quién la completa:** quien suba este commit, leyendo los originales privados (transcripción, audio o video y consentimiento). Nada se llena de memoria ni se copia de otro documento.

**Cómo:** para cada requisito, buscar en la transcripción la frase que lo respalda y anotar la frase textual corta y el minuto o la página. Marcar *Sí* (la fuente lo dice), *Parcial* (lo dice con otro alcance) o *No* (no lo dice). Si es *Parcial* o *No*, corregir el requisito, la fuente o la redacción en el `.tex` y anotar la acción.

**Regla:** no se borra ninguna evidencia. Si una afirmación no tiene respaldo, se corrige el texto, no el archivo.

## 1. Afirmaciones que hay que comprobar primero

| # | Afirmación del documento | Dónde está | Qué hay que mirar | Resultado |
|---|---|---|---|---|
| A1 | RF-13: `ENTR-01` habla de «avisos de días sin servicio» | `04_requisitos.tex`, RF-13 | ¿Se refiere a falta de insumos o a días en que el local no atiende? |  |
| A2 | RF-02: la transcripción manual de pedidos sale de `ENTR-01` | `04_requisitos.tex`, RF-02 | ¿Lo dice `ENTR-01`? ¿Lo dicen otras entrevistas? |  |
| A3 | RF-04: los cambios verbales de un pedido enviado son frecuentes | `04_requisitos.tex`, RF-04 | ¿Con qué frecuencia lo dicen `ENTR-01` y `ENTR-04`? |  |
| A4 | RF-07: las reservas se anotan por mesa | `04_requisitos.tex`, RF-07 | ¿Lo dice `ENTR-02`? ¿Da algún volumen? |  |
| A5 | RF-11: el resumen semanal al dueño | `04_requisitos.tex`, RF-11 | ¿Lo describe `ENTR-04` como práctica o como pedido? |  |
| A6 | RF-23: los cinco estados del pedido | `04_requisitos.tex`, RF-23 | ¿Cuáles estados mencionan las tres entrevistas? |  |
| A7 | Fotografías: negativa registrada solo para `ENTR-03` | `03_ejecucion.tex`, `MANIFIESTO.md` | Abrir cada consentimiento y anotar qué autorizó cada participante sobre fotografías |  |
| A8 | La observación del turno no se ejecutó | `05_analisis.tex` | Confirmar que no existe ninguna sesión de observación |  |
| A9 | Cierre de caja «aproximadamente una hora o más» | `02_correcciones.tex`, C-03 | Ubicar la frase en `ENTR-04` |  |

## 2. Requisito por requisito

| RF | Fuente declarada | Resumen del requisito | Evidencias (EV) | Frase textual | Minuto o página | ¿Sostiene? | Acción |
|---|---|---|---|---|---|---|---|
| RF-01 | ENTR-01, ENTR-02, ENTR-04 | El sistema debe registrar un pedido de sala con identificador único, mesa, hora de apertura e ítems con cantidad y precio. | EV-03/10/14/18, EV-04/11/15/19, EV-06/13/17/21 |  |  |  |  |
| RF-02 | ENTR-01: comanda en papel que pasa por una ventanilla | Al guardar un pedido, el sistema debe remitir la comanda a la pantalla de cocina con los ítems y observaciones, sin que el personal la vuelv… | EV-03/10/14/18 |  |  |  |  |
| RF-03 | ENTR-01, ENTR-02: aviso con campanita o de palabra | Cuando cocina marque un ítem como listo, el sistema debe avisar al mesero que registró el pedido y conservar la hora del aviso. | EV-03/10/14/18, EV-04/11/15/19 |  |  |  |  |
| RF-04 | ENTR-04: cambios verbales y errores por letra poco clara | El sistema debe permitir agregar, quitar o modificar ítems de un pedido ya enviado a cocina, exigiendo motivo y registrando usuario y hora d… | EV-06/13/17/21 |  |  |  |  |
| RF-05 | ENTR-01: domicilio por WhatsApp o llamada, anotado en una hoja | El sistema debe registrar un pedido a domicilio con nombre o referencia del cliente, dirección, teléfono, ítems y estado, y debe distinguirl… | EV-03/10/14/18 |  |  |  |  |
| RF-06 | ENTR-01: estados que solo se conocen al preguntar | El sistema debe permitir consultar el estado de un pedido a domicilio (tomado, en preparación, listo, en reparto, entregado) a sala, caja y … | EV-03/10/14/18 |  |  |  |  |
| RF-07 | ENTR-02: reservas anotadas por mesa | El sistema debe registrar una reserva con fecha, hora, número de personas y mesa asignada, y debe impedir dos reservas activas para la misma… | EV-04/11/15/19 |  |  |  |  |
| RF-08 | ENTR-04: solicitudes avisadas de palabra, a veces sin registro | El sistema debe permitir registrar una solicitud especial (alergia, celebración, preferencia) asociada a un pedido o reserva y mostrarla en … | EV-06/13/17/21 |  |  |  |  |
| RF-09 | ENTR-04: efectivo, transferencia y tarjeta | El sistema debe registrar el pago de un pedido con uno o varios medios (efectivo, transferencia o tarjeta), calcular el cambio en efectivo y… | EV-06/13/17/21 |  |  |  |  |
| RF-10 | ENTR-04: cierre de aproximadamente una hora o más | El sistema debe generar un cierre de caja por turno con el total cobrado por cada medio de pago, el número de pedidos y la diferencia entre … | EV-06/13/17/21 |  |  |  |  |
| RF-11 | ENTR-04: cuadernos que pasan a Excel y resumen semanal al dueño | El sistema debe generar reportes diarios y semanales de ventas por producto, incluidos los platos más vendidos, sin transcripción manual adi… | EV-06/13/17/21 |  |  |  |  |
| RF-12 | ENTR-01: inventario semanal; ENTR-02: diario y semanal | El sistema debe registrar cada entrada y salida de un insumo con fecha, cantidad, unidad y responsable, y debe mostrar la existencia resulta… | EV-03/10/14/18, EV-04/11/15/19 |  |  |  |  |
| RF-13 | ENTR-01: avisos de días sin servicio; ENTR-02: reposición | El sistema debe emitir una alerta cuando la existencia de un insumo llegue al mínimo definido, identificando el insumo y la cantidad faltant… | EV-03/10/14/18, EV-04/11/15/19 |  |  |  |  |
| RF-14 | ENTR-01 y ENTR-02: frecuencias distintas (conflicto C-1) | El sistema debe permitir definir por insumo si el conteo es diario o semanal y registrar la conciliación entre existencia del sistema y cont… | EV-03/10/14/18, EV-04/11/15/19 |  |  |  |  |
| RF-15 | ENTR-02: comparación de precios; ENTR-01: la compra la decide la jefa | El sistema debe registrar compras con proveedor, insumo, cantidad, precio y fecha, y mostrar el último precio por proveedor para comparar an… | EV-03/10/14/18, EV-04/11/15/19 |  |  |  |  |
| RF-16 | ENTR-02: recetas no escritas | El sistema debe registrar por plato sus ingredientes y cantidades por porción, y usar esa información para calcular el consumo teórico de in… | EV-04/11/15/19 |  |  |  |  |
| RF-17 | Alcance de la entrega 1, pendiente de validar con AD-01 | El sistema debe sugerir la reposición de un insumo a partir del consumo registrado y la existencia actual, mostrando los datos que sostienen… | — (decisión de alcance) |  |  |  |  |
| RF-18 | Alcance de la entrega 1, pendiente de validar con AD-01 | El sistema debe sugerir productos complementarios al registrar un pedido; la sugerencia se aplica solo si el mesero la acepta y queda regist… | — (decisión de alcance) |  |  |  |  |
| RF-19 | Alcance de la entrega 1 y restricción de supervisión humana | El sistema debe autenticar a cada usuario y asignarle permisos según su rol (mesero, cocina, caja, inventario, administrador), de modo que u… | EV-01, EV-02 |  |  |  |  |
| RF-20 | ENTR-04: cobros, cierres y cambios sin registro; restricción de supervisión de la entrega 1 | El sistema debe registrar en una bitácora consultable cada cambio de pedido y cada cobro o cierre, con usuario, fecha y hora. | EV-06/13/17/21 |  |  |  |  |
| RF-21 | Alcance de la entrega 1: respaldo de la información operativa | El sistema debe generar un respaldo de la información operativa con frecuencia configurable y permitir restaurarlo, informando la fecha del … | — (decisión de alcance) |  |  |  |  |
| RF-22 | Riesgo R5 y restricción tecnológica de la entrega 1: conectividad del local | El sistema debe permitir registrar pedidos y cobros cuando se pierda la conexión, guardarlos en el equipo y sincronizarlos cuando la conexió… | — (riesgo, no entrevista) |  |  |  |  |
| RF-23 | ENTR-01, ENTR-02 y ENTR-04: seguimiento del pedido | El sistema debe permitir actualizar el estado de un pedido de sala entre tomado, en preparación, listo, servido y cobrado, conservando la ho… | EV-03/10/14/18, EV-04/11/15/19, EV-06/13/17/21 |  |  |  |  |
| RF-24 | ENTR-01: comanda en papel; ENTR-04: cambios sin registro | El sistema debe actualizar la comanda de cocina cuando se modifica un pedido ya enviado, conservando la versión anterior. | EV-03/10/14/18, EV-06/13/17/21 |  |  |  |  |
| RF-25 | ENTR-01: inventario; ENTR-04: cambios sin registro | El sistema debe registrar en la bitácora cada ajuste de inventario, con usuario, fecha y hora. | EV-03/10/14/18, EV-06/13/17/21 |  |  |  |  |
| RF-26 | Alcance de la entrega 1: supervisión humana, pendiente de validar con AD-01 | El sistema debe registrar en la bitácora cada decisión sobre una sugerencia de reposición (aceptar, ajustar o rechazar), con usuario, fecha … | — (decisión de alcance) |  |  |  |  |

## 3. Cierre

- [ ] Las 9 afirmaciones de la sección 1 tienen resultado.
- [ ] Los 26 requisitos tienen una marca en «¿Sostiene?».
- [ ] Cada *Parcial* o *No* generó un cambio en el `.tex` o en el manifiesto.
- [ ] El PDF se recompiló después de los cambios.

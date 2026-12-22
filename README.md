# Repositorio ISR401-NRS — Proyecto Fin de Curso

Proyecto Fin de Curso: **Sistema de Gestión para Restaurante con Módulo de
Inteligencia Artificial**, organización cliente: Restaurante El Balcón
(Quevedo, Los Ríos).

**Nombre del repositorio (norma 7.1):** `ISR401-NRS`, público en GitHub.
Corresponde al Paralelo B; la sigla `NRS` identifica al equipo por las iniciales
de los apellidos Naranjo, Robinson y Sánchez.

**URL del repositorio:** https://github.com/Roselyn15/ISR401-NRS

## Entregas

| Entrega | Carpeta | Documento | Instrucciones |
|---|---|---|---|
| Entrega 1 (TA-PFC-E1) | `PFC/E1/` | `PFC/E1/main.pdf` | En este archivo |
| Entrega 2 (TA-PFC-02) | `TA-PFC-02/` | `TA-PFC-02/main.pdf` | `TA-PFC-02/README.md` |

La entrega 2 contiene la elicitación con evidencias, 26 requisitos funcionales,
el análisis de conflictos y dependencias, la priorización MoSCoW y los casos de
uso. Para compilarla, desde la carpeta `TA-PFC-02`:

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

El resto de este archivo describe la entrega 1, salvo los integrantes y las
normas del repositorio, que valen para las dos.

## Integrantes y roles

- **Robinson Espinoza Jeanpierre** — líder; visión, alcance, gestión del
  proyecto, carta de aceptación, consentimiento y custodia LOPDP, integración
  final y compilación.
- **Naranjo Alfonzo Anthony Alexander** — elicitación y modelado; técnicas por
  fuente, instrumentos, diagrama de contexto y matriz poder–interés (fuentes
  `.puml`), tabla de las ocho perspectivas.
- **Sánchez Centeno Roselyn Andreina** — análisis y calidad documental; partes
  interesadas, estrategia de participación, coherencia y trazabilidad,
  referencias IEEE y revisión del PDF.

## Estructura del repositorio

```
PFC/E1/
├── main.tex
├── main.pdf
├── referencias.bib
├── secciones/
│   ├── 01_ficha_alcance.tex
│   ├── 02_partes_interesadas.tex
│   ├── 03_contexto.tex
│   ├── 03_plan_elicitacion.tex
│   ├── 04_gestion_proyecto.tex
│   ├── 05_trazabilidad.tex
│   └── 06_analisis_critico.tex
├── instrumentos/
│   ├── guion_entrevista.tex
│   ├── cuestionario.tex
│   ├── guia_observacion_taller.tex
│   └── guia_entrevista_restaurante1_corregida.pdf
├── modelos/
│   ├── contexto.puml
│   └── poder_interes.puml
├── figuras/
│   ├── contexto.png
│   ├── contexto.tex
│   ├── poder_interes.png
│   └── poder_interes.tex
└── evidencias/
    ├── MANIFIESTO.md
    ├── REGISTRO_CONTACTO.md
    ├── MODELO_CARTA_ACEPTACION.md
    ├── MODELO_CONSENTIMIENTO_INFORMADO.md
    ├── MODELO_CONSENTIMIENTO_INFORMADO_SGR1.tex
    └── MODELO_CONSENTIMIENTO_INFORMADO_SGR1.pdf
```

Los nombres de los archivos de `secciones/` no coinciden de forma consecutiva
con el orden del PDF: `03_contexto.tex` y `03_plan_elicitacion.tex` se incluyen
en ese orden y producen las secciones 6 y 7 del documento. El orden real de
`\input` está en `main.tex`.

## Matriz de aportes por sección

| Sección del PDF | Contenido | Responsable principal | Apoyo |
|---|---|---|---|
| 1 | Ficha del proyecto: nombre, problema, objetivos | Robinson | Sánchez (revisión) |
| 2 | Alcance del sistema: dentro y fuera | Robinson | Naranjo |
| 3 | Restricciones principales | Robinson | — |
| 4 | Declaración de uso de inteligencia artificial | Robinson | — |
| 5 | Partes interesadas y matriz poder–interés | Sánchez | Naranjo (fuentes `.puml`) |
| 6 | Contexto, participantes y ocho perspectivas | Naranjo | Robinson y Sánchez |
| 7 | Plan de elicitación e instrumentos | Naranjo | Robinson |
| 8 | Gestión del proyecto, ética y verificación | Robinson | Sánchez (custodia) |
| 9 | Trazabilidad de la evidencia y del análisis | Sánchez | Naranjo |
| 10 | Análisis crítico y limitaciones | Sánchez | Robinson |
| A–C | Instrumentos: guion, cuestionario y guía de observación | Naranjo | — |

## Compilación reproducible

**Compilador:** MiKTeX actualizado o TeX Live 2023 en adelante (`pdflatex` + `biber`).

**Archivo principal:** `PFC/E1/main.tex`.

**Orden de comandos** (ejecutar desde la carpeta `PFC/E1`):

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

> **Usar `biber`, NO `bibtex`.** El preámbulo carga
> `\usepackage[backend=biber,style=ieee]{biblatex}` y el documento cierra con
> `\printbibliography`. Con `bibtex` no se genera el `.bbl` y la bibliografía
> queda vacía o con referencias sin resolver.

**Dependencias LaTeX:** `babel-spanish`, `geometry`, `array`, `tabularx`,
`booktabs`, `colortbl`, `xcolor`, `enumitem`, `multirow`, `fancyhdr`,
`lastpage`, `tcolorbox` (opción `most` y librería `breakable`), `csquotes`,
`inputenc`, `fontenc`, `hyperref`, `biblatex` con estilo IEEE y el ejecutable
`biber`.

## Evidencia de campo

Las transcripciones `ENTR-01`, `ENTR-02` y `ENTR-04` son la evidencia de campo
válida. Sus originales, audios, videos y consentimientos firmados permanecen en
la carpeta privada `@uteq.edu.ec` y no se publican. `ENTR-03` se descartó porque
su PDF es anterior a la grabación y no existe una transcripción hecha de esa
sesión; se repite y no se usa como hallazgo.

Para `ENTR-01` y `ENTR-02` se comparó la fecha interna de creación de cada PDF
con el fin de su grabación: en ambos casos el PDF es posterior. En `ENTR-04` el
video no trae marca de creación y el audio no trae fecha, así que esa
comparación no es posible y queda anotada como limitación, no como descarte. El
detalle de fechas, huellas, custodia y esta verificación está en
`PFC/E1/evidencias/MANIFIESTO.md` y en `INTEGRIDAD.md`, en la raíz del
repositorio.

## Normas del repositorio

- Compilar siempre el árbol fusionado de cada entrega (`PFC/E1/` o `TA-PFC-02/`), nunca las carpetas de reparto
  de commits por integrante.
- Si se inserta una figura, el nombre y la extensión en `\includegraphics{}`
  deben coincidir exactamente con el archivo real subido.
- No publicar datos personales, grabaciones, actas ni consentimientos firmados.
  Las evidencias privadas se registran solo en `evidencias/MANIFIESTO.md`.
- Cada integrante sube su propia parte desde su cuenta, con mensajes de commit
  en español que describan el cambio (por ejemplo, «Agrega consentimiento de
  ENTR-01»).

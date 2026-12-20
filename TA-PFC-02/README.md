# TA-PFC-02 — Entrega 2 (TA-PFC-02)

Informe LaTeX de la Entrega 2: elicitación con evidencias, análisis, priorización y casos de uso.

## Compilación

Desde esta carpeta (`TA-PFC-02`):

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

El PDF generado es `main.pdf`. Se necesita una distribución TeX completa (TeX Live o MiKTeX) con `biber` y el paquete de idioma español.

## Contenido

| Ruta | Qué contiene |
|---|---|
| `main.tex`, `secciones/` | Documento y sus secciones (`01` a `10`) |
| `figuras/` | Figuras TikZ: dependencias, casos de uso y relaciones |
| `referencias.bib` | Referencias en estilo IEEE (biblatex con biber) |
| `evidencias/` | Trazabilidad, comprobación de fuentes y afirmaciones con su respaldo |
| `CORRECCIONES.md` | Registro de correcciones de la entrega 1 |
| `SGA/` | Hoja de una página para el SGA, con la URL del repositorio |

## Notas

- Las evidencias originales (audio, video, consentimientos firmados) no se publican en este repositorio por los consentimientos; se entregan al docente por el medio que indique.
- No subir archivos auxiliares de LaTeX (`.aux`, `.log`, `.bbl`, `.bcf`, `.blg`, `.out`, `.run.xml`, `.toc`).

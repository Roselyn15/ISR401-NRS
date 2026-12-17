# TA-PFC-02 — Entrega 2 (PFC/E2)

Informe LaTeX de la Entrega 2: elicitación con evidencias, análisis, priorización y casos de uso.

## Compilación

Desde esta carpeta (`PFC/E2`):

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

El PDF generado es `main.pdf`.

## Notas

- No subir archivos auxiliares de LaTeX (`.aux`, `.log`, `.bbl`, `.bcf`, `.blg`, `.out`, `.run.xml`, `.toc`).
- La declaración de IA está en `secciones/09_declaracion_ia.tex`; no modificar su contenido sin indicación del equipo.

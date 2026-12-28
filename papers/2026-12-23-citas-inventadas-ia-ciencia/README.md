# ¿Cuántas citas de la ciencia apuntan a artículos que no existen?

Al final de cada artículo científico hay una lista de referencias. Un equipo buscó las de cuatro grandes repositorios y encontró que, después de la llegada de ChatGPT, se dispararon las que apuntan a trabajos que no aparecen por ningún lado.

**El hallazgo:** **se estiman más de 100.000 citas inventadas solo en 2025.** Es una estimación del exceso sobre el nivel previo, no un conteo de citas falsas una por una, y el estudio es observacional.

## Gráfica clave

![Referencias sin verificar por mes en arXiv, bioRxiv, SSRN y PMC, 2020-2025](figuras/citas_sin_verificar.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-23-citas-inventadas-ia-ciencia/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/tasa_mensual.csv` — Referencias sin verificar y exceso estimado por mes y repositorio, 2020-2025 (288 filas)
- `datos/exceso_2025.csv` — Citas inventadas estimadas en 2025 por repositorio, con rango (4 filas)
- `datos/uso_ia_por_paper.csv` — Exceso según el puntaje del detector de IA en el resumen, arXiv (10 filas)
- `datos/subcampos_arxiv.csv` — Aumento del uso de IA y exceso en 148 subcampos de arXiv (148 filas)
- `datos/autores_citados.csv` — Autores de citas inventadas y reales contra el grupo de comparación, arXiv (14 filas)
- `datos/papers_por_fraccion.csv` — Cambio en la proporción de artículos según qué parte de su lista queda sin verificar (44 filas)
- `datos/arxiv_moderacion.csv` — Citas inventadas estimadas por mes en envíos aceptados y rechazados por arXiv (24 filas)
- `datos/autores_que_citan.csv` — Publicaciones previas de quienes citan, contra el control (8 filas)
- `datos/campos.csv` — Exceso por repositorio y campo (28 filas)
- `datos/equipo.csv` — Tasa según el tamaño del equipo (12 filas)
- `datos/google_scholar_solo_cita.csv` — Entradas de Google Scholar que son solo cita, por trimestre (16 filas)
- `datos/proporcion_inventada.csv` — Parte inventada estimada de las citas sin verificar, por trimestre (96 filas)
- `datos/revistas_por_impacto.csv` — Exceso por decil de impacto de la revista, PMC (10 filas)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/bMjV_-2zyiU)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11457-9](https://doi.org/10.1038/s41586-026-11457-9)
- **Datos originales:** [Zenodo 24733016](https://zenodo.org/records/24733016) (CC BY 4.0)

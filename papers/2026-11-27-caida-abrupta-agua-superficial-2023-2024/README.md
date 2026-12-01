# La caída de agua de 2023–2024: ¿cuánta agua dejaron de llevar los ríos del mundo?

En 2023, los ríos del planeta llevaron 2.356 km³ menos de agua que en un año promedio de 1991–2020: el año más bajo de los 35 que cubre la reconstrucción de Zhang et al. (Science, 2026). 2024 quedó tercero, y ninguna pareja de años entre 1991 y 2022 llega tan abajo como la media de ambos. Sudamérica pone el 72,6 % de la caída del caudal (paper: 70,4 ± 4,2 %); en 2023–2024, lagos y embalses perdieron en promedio un 9,5 % de su volumen activo, con Norteamérica a la cabeza.

**El hallazgo:** **la media de 2023–2024 quedó 2.038 km³/año por debajo de la media (−5,72 %), y quitando la tendencia, 2.057 km³/año bajo lo esperado (paper: −2.061).**

## Gráfica clave

![Anomalía anual del caudal global, 1991–2025](figuras/caudal_global_anual.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-11-27-caida-abrupta-agua-superficial-2023-2024/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/serie_global_anual.csv` — suma anual de caudal, precipitación, temperatura media y volumen activo de lagos y embalses, 1991–2025 (35 filas)
- `datos/serie_continental_anual.csv` — lo mismo por continente (210 filas)
- `datos/anomalias_por_cuenca.csv` — anomalía 2023–2024 de 986 cuencas HydroSHEDS nivel 4 con su índice de aridez
- `datos/atribucion_continentes_1991.csv` y `datos/atribucion_continentes_2003.csv` — balance hídrico de los autores por continente (referencias 1991–2020 y 2003–2020)
- `datos/atribucion_cuencas_l3.csv` — balance hídrico y factor dominante de 193 cuencas nivel 3

Los CSV son agregados de los 986 archivos anuales por cuenca que publicaron los autores. Los caudales son la reconstrucción de un ensemble (cinco modelos de aprendizaje automático apoyados en diez modelos hidrológicos globales), no mediciones directas.

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/286YlkZsp5U)
- **Paper:** [Science — DOI: 10.1126/science.aei2575](https://doi.org/10.1126/science.aei2575)
- **Datos originales:** [Zenodo — 10.5281/zenodo.24117426](https://doi.org/10.5281/zenodo.24117426)

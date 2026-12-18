# ¿Qué tan rápido creció el dengue en el mundo?

En 1990 los países con dengue reportaron unos 433.000 casos; en 2024, 14,7 millones. Un equipo reconstruyó mes a mes 35 años de vigilancia en 143 países y midió que los casos reportados crecen un 9,0 % al año una vez descontada la población, cerca de un 60 % más que la única estimación previa a largo plazo (que modela carga, no casos reportados). Parte del aumento es, probablemente, mejor vigilancia. El crecimiento es más rápido donde el dengue llegó hace poco, y las epidemias de distintos países van cada vez más al compás.

**El hallazgo:** **74 millones de casos reportados entre 1990 y 2024, con un crecimiento de 9,0 % al año (IC 95 % 6,8–11,3 %); 10,7 millones no estaban en las bases digitales de la OMS.**

## Gráfica clave

![Casos de dengue reportados por año, 1990–2024, con la tendencia de 9,0 % anual](figuras/crecimiento_global.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-09-dengue-crecimiento-global-sincronia/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/serie_global_anual.csv` — casos anuales globales 1990–2024 con intervalo de incertidumbre 95 % y población de los 143 países (35 filas)
- `datos/casos_region_anio.csv` — casos, población y cuota del total por región y año (280 filas)
- `datos/crecimiento_regional.csv` — crecimiento anual por región, con y sin ceros asumidos (8 regiones)
- `datos/crecimiento_pais.csv` — crecimiento anual de 108 países y años desde sus primeros casos
- `datos/comparacion_oms.csv` — acumulado reconstruido frente a las fuentes de la OMS, global y 4 regiones OMS
- `datos/sincronia_pares.csv` — sincronía media por par de países, ciclos anual y multianual (2.025 filas)
- `datos/tendencias_ciclos.csv` — tendencias de potencia y sincronía de los ciclos (modelo del paper)
- `datos/temporada_baja_vs_pico.csv` — incidencia del mes más bajo y del mes pico por década
- `datos/casos_mensuales_region.csv` — casos mensuales por región, 1990–2024 (3.360 filas)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/YHIYUai8Imk)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11419-1](https://doi.org/10.1038/s41586-026-11419-1)
- **Datos originales:** [Zenodo — 10.5281/zenodo.23973357](https://doi.org/10.5281/zenodo.23973357) · [OpenDengue](https://doi.org/10.6084/m9.figshare.24259573.v5)

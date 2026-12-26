# ¿Se calienta igual el aire bajo los árboles?

Un modelo entrenado con 4.373 series de temperatura medidas dentro de bosques europeos reconstruyó 40 veranos bajo las copas. Este notebook abre esos datos para ver cuánto más lento se calienta el sotobosque, a qué hora del día pasa y qué queda cuando el bosque se abre.

**El hallazgo:** la máxima de verano sube **0,30 °C por década bajo bosque sin perturbar, contra 0,51 a cielo abierto: un 41 % más lento**. En la media del día la diferencia es de solo 2,7 % y la mínima sube un 34 % más rápido bajo los árboles. Es una reconstrucción con modelo, no 40 años de termómetros.

## Gráfica clave

![Máxima de verano dentro y fuera del bosque, 1984-2023](figuras/maxima_dentro_fuera.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-22-bosques-frenan-calentamiento-sotobosque/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/tendencia_anual.csv` — Media de verano por año, bioma y variable, dentro y fuera del bosque, 1984-2023 (480 filas)
- `datos/pendientes_por_pixel.csv` — Tendencia en °C por década de 5.342 puntos sin perturbar, para máxima, media y mínima (16.026 filas)
- `datos/perturbaciones.csv` — 7.861 sitios perturbados: diferencia dentro - fuera con y sin perturbación, ambas modeladas
- `datos/area_perturbada.csv` — Superficie perturbada por año y tipo, 1986-2020 (105 filas)
- `datos/offsets_medidos.csv` — Diferencia dentro - fuera medida en 4.373 series, para máxima, media y mínima (13.119 filas)
- `datos/mapa_histograma.csv` — Histograma de la diferencia de ritmo en 2.119.879 píxeles del mapa europeo (180 filas)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/xAFaDfAKrEs)
- **Paper:** [Nature Climate Change — DOI: 10.1038/s41558-026-02824-5](https://doi.org/10.1038/s41558-026-02824-5)
- **Datos originales:** [Zenodo 18390903](https://zenodo.org/records/18390903) (CC BY 4.0)

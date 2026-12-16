# ¿Aguantan las celdas solares tándem el día a día de un auto?

Una celda tándem de perovskita sobre silicio pasó 1.622 horas a 85 °C y 85 % de humedad: ninguna de las 16 pruebas de calor húmedo que los autores reunieron de la literatura duró tanto (la más larga, 1.100 h). Pero salió conservando el 86,8 % de su eficiencia, y 13 de esas 16 conservan más. Este notebook pone los resultados del paper contra la tabla de comparación de los propios autores y rehace las cuentas del módulo que montaron en el techo de un auto.

**El hallazgo:** la prueba más larga de la tabla (**1,47 veces** la de la literatura), con una pérdida por cada 1.000 h (**8,14 %**) en la zona media; las autonomías de **20,2 km al día** (SUV) y **38,5** (camión pesado) son simulaciones.

## Gráfica clave

![Duración de la prueba de calor húmedo frente a la eficiencia conservada](figuras/calor_humedo_duracion_retencion.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-09-tandem-perovskita-silicio-autos/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy
jupyter execute notebook.ipynb
```

## Datos

- `datos/benchmark_tandem_estabilidad.csv` — Table S1: 99 tests de estabilidad (54 tándem de la literatura y 4 de este trabajo)
- `datos/vehiculos_superficies.csv` — Table S2: 12 superficies con celdas de 4 vehículos simulados
- `datos/cifras_paper_vipv.csv` — 71 cifras del texto, del SI y del Peer Review File

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/pOlv08deOsM)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11296-8](https://doi.org/10.1038/s41586-026-11296-8)
- **Datos originales:** [Supplementary Information (MOESM1)](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11296-8/MediaObjects/41586_2026_11296_MOESM1_ESM.pdf)

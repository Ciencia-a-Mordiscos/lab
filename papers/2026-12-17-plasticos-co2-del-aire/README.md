# ¿Se puede hacer plástico con el CO₂ del aire?

Una mezcla de aminas y guanidinas atrapa CO₂ y en segundos se encadena en un plástico que se sostiene por atracción entre cargas, no por enlaces covalentes. Este notebook abre las tablas del material suplementario del paper para ver qué tan rápido es, cuánto CO₂ atrapa, qué tan raro es su endurecimiento con el impacto y qué le hace la humedad.

**El hallazgo:** la mezcla polimeriza en **10 segundos a 1 atm y 25 °C**, 1.080 veces más rápido que la síntesis covalente más rápida de la tabla de los autores. Con CO₂ puro atrapa 2,20 mmol/g, la primera de 3; en aire queda última de 4 (0,60 mmol/g). Sin recubrir, 5 de 6 plásticos se vuelven fluidos tras 1 día a 80 % de humedad.

## Gráfica clave

![Tiempo y presión de síntesis: este trabajo frente a 7 polímeros covalentes con CO₂](figuras/sintesis_tiempo_presion.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-17-plasticos-co2-del-aire/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/condiciones_sintesis.csv` — Table S2: tiempo, presión y temperatura de 8 síntesis (este trabajo + 7 covalentes de otros papers)
- `datos/captura_co2_absorbentes.csv` — Table S1: captura de CO₂ (mmol/g), 8 medidas de 5 materiales
- `datos/contenido_co2.csv` — Table S3 + leyendas de figuras: contenido calculado de CO₂ y conversión por qNMR de 7 plásticos
- `datos/propiedades_sp.csv` — Tables S6 y S7: propiedades térmicas, mecánicas y frente al agua de 7 plásticos
- `datos/endurecimiento_impacto.csv` — Table S9: rigidez a 0,1 y 100 Hz de 10 materiales
- `datos/impacto_bola.csv` — leyenda de la Fig. S54: placas rotas con y sin protección (12 por condición)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/mSJFfAxvLLQ)
- **Paper:** [Science — DOI: 10.1126/science.aeg3072](https://doi.org/10.1126/science.aeg3072)
- **Datos originales:** [Supplementary Materials (PDF)](https://www.science.org/doi/suppl/10.1126/science.aeg3072/suppl_file/science.aeg3072_sm.pdf)

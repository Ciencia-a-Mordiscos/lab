# Neumáticos que oscurecen la nieve

Cada frenada deja polvo de neumático que puede subir al aire y caer sobre la nieve y el hielo. Combinando mediciones de laboratorio y 60 simulaciones de un modelo climático, Liu et al. (2026) estiman cuánto oscurece ese polvo la criosfera. Este notebook reproduce sus cifras globales desde el Source Data y mira cómo se reparten.

**El hallazgo:** según el modelo, el polvo de neumático aporta un forzamiento de **0,015 W/m² sobre nieve y hielo, el 17,1 % del que causa el carbono negro** (el paper reporta 17,4 %). Solo iguala o supera al carbono negro en 33 de 5.783 celdas (1,15 % del área), y la nieve típica tiene mucho menos que la media: mediana de 0,0007 ng/g frente a 1,22 ng/g.

## Gráfica clave

![Forzamiento del polvo de neumático en % del carbono negro, sobre nieve y hielo](figuras/mapa_neumatico_vs_carbono_negro.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-11-28-neumaticos-oscurecen-nieve-hielo/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/mapas_criosfera.csv` — rejilla del modelo CESM2 (13.824 celdas, ~1,9° × 2,5°; vacías fuera de la nieve y el hielo): concentración, reducción de albedo, forzamiento y derretimiento del polvo de neumático, y su cociente frente al carbono negro (Source Data Figs. 2e-f y 3a-f)
- `datos/escenarios_ensemble.csv` — 7 escenarios del ensemble, media ± desviación estándar (Extended Data Table 1)
- `datos/propiedades_opticas_por_tamano.csv` — absorción, dispersión y extinción por masa, albedo de dispersión simple y asimetría de 205 a 1.005 nm, para 4 modos de tamaño (Source Data Extended Data Fig. 2)
- `datos/generacion_por_pais.csv` — generación anual de polvo de neumático en 180 países, Mt/año (Source Data Extended Data Fig. 3)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/JfiGfKnPDuE)
- **Paper:** [Nature Climate Change — DOI: 10.1038/s41558-026-02800-z](https://doi.org/10.1038/s41558-026-02800-z)
- **Datos originales:** [Zenodo 10.5281/zenodo.23299235](https://doi.org/10.5281/zenodo.23299235)

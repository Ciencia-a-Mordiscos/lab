# ¿Quién se comió al elefante hace 2,6 millones de años?

En Ali Toyta 2 (Afar, Etiopía) quedaron juntos el esqueleto de un solo elefante, 513 herramientas de piedra y 788 fragmentos de hueso y diente. Abrimos el inventario fragmento por fragmento: casi todo lo identificable es elefante, los carnívoros mordieron el 18,2 % de los huesos de talla 5, y el lado derecho del animal (el que quedó arriba) salió peor parado.

**El hallazgo:** **de 777 fragmentos, uno solo tiene marcas de corte**: una costilla derecha de 640 mm con 4 rayas paralelas, más larga que el 97,9 % de los fragmentos de talla 5.

## Gráfica clave

![Los 777 fragmentos de hueso de AT2, uno por cuadro, con la costilla cortada en rojo](figuras/fragmentos_waffle.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-09-elefante-descuartizado-mas-antiguo/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/fauna_at2.csv` — 788 fragmentos de hueso y diente >10 mm, uno por fila (21 de las 76 columnas de la Tabla Suplementaria 5): taxón, talla, parte del esqueleto, lado, marcas de diente, corte y cocodrilo, meteorización, costra, erosión y medidas
- `datos/liticos_por_tipo.csv` — 513 herramientas de piedra por tipo (Extended Data Table 1, transcrita)
- `datos/costillas_mne.csv` — número mínimo de costillas por segmento y lado (Tabla Suplementaria 6, transcrita)
- `datos/marcas_por_elemento_paper.csv` — marcas de diente por parte del esqueleto según el paper (Extended Data Table 2, transcrita)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/xIDhmWL7sDA)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11386-7](https://doi.org/10.1038/s41586-026-11386-7)
- **Datos originales:** [Supplementary Information del paper (Nature, mismo DOI)](https://www.nature.com/articles/s41586-026-11386-7#Sec-supplementary-information)

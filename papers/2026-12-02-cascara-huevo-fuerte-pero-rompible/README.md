# La cáscara de huevo aguanta más empujada desde dentro que desde fuera

Una tira de cáscara de huevo de emú cargada desde dentro aguanta 1,60 veces más que una cargada desde fuera, y ninguna de las 37 tiras ensayadas se solapa entre los dos lados. Entonces, ¿por qué el huevo no se rompe al primer golpe? Desde fuera, la membrana interna sujeta los pedazos y absorbe la mayor parte de la energía; desde dentro, se rasga con un corte diminuto. Con las tablas del material suplementario de Stoddard et al. (Nature, 2026) reproducimos los ensayos y la relación entre la capa de conos y el grosor de la cáscara en 61 especies de aves.

**El hallazgo:** **36,09 frente a 22,54 MPa: la cáscara resiste 1,60 veces más desde dentro, pero romperla desde fuera cuesta 2,23 veces más energía, y el 71 % lo pone la membrana.**

## Gráfica clave

![Resistencia a la flexión de las tiras de cáscara de emú según el lado de carga](figuras/resistencia_por_direccion.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-02-cascara-huevo-fuerte-pero-rompible/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/flexion_emu_por_muestra.csv` — flexión a tres puntos de 37 tiras de cáscara de emú (4 condiciones: lado de carga × membrana), Tabla S3
- `datos/microestructura_especies.csv` — grosor de cáscara y de la capa de conos en 61 especies de aves (62 filas), Tabla S6
- `datos/materiales_blandos_fractura.csv` — energía de fractura y resistencia de 16 materiales blandos (literatura + membrana del emú), Tabla S7
- `datos/parametros_emu_pollo.csv` — parámetros del emú y la gallina (18 filas), Tablas S5 y S8

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/-tWTREWMKr0)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11323-8](https://doi.org/10.1038/s41586-026-11323-8)
- **Datos originales:** [Supplementary Information (MOESM1)](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11323-8/MediaObjects/41586_2026_11323_MOESM1_ESM.pdf)

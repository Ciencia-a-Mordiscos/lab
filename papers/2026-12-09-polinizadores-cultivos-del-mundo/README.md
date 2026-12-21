# ¿Cuánto de lo que comemos le debemos a los polinizadores?

Un meta-análisis de experimentos de exclusión (flores tapadas frente a flores visitadas) reunió 436 cultivos, de los que 254 son regionales, como el açaí o el níger. Casi 9 de cada 10 rinden más o salen de mejor calidad cuando abejas, moscas, murciélagos o aves llegan a sus flores. En 2007 la cifra de referencia era 75 %. Este notebook abre las tablas suplementarias, rehace las medias, compara los estimados nuevos con las clases de 2007 y vuelve a sumar la parte de la cosecha mundial que ponen los polinizadores.

**El hallazgo:** sin polinizadores el rendimiento cae en promedio **55,3 %** por cultivo, **60,5 %** en los regionales frente a **48,3 %** en los globales. Es un techo, no la pérdida esperada en un campo. La parte de la producción mundial que ponen los polinizadores es **13,4 %** con la tabla del paper y **12,0 %** contando China una sola vez.

## Gráfica clave

![Contribución de los polinizadores al rendimiento, cultivo por cultivo, regionales frente a globales](figuras/rendimiento_regional_global.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-09-polinizadores-cultivos-del-mundo/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/cultivos.csv` — Supplementary Table 1: 436 cultivos con su contribución al rendimiento y a la calidad, clase y origen del estimado
- `datos/observaciones.csv` — Supplementary Table 3 (recortada): 6.681 efectos medidos en los estudios
- `datos/estudios.csv` — Supplementary Table 6 (recortada): 908 estudios de 80 países, 1925-2020
- `datos/paises.csv` — Supplementary Table 2 sumada por país, 2012-2022: 199 países, sin el agregado «China»
- `datos/produccion_mundial_anual.csv` — Supplementary Table 9 y recálculo contando China una vez, 2012-2022
- `datos/polinizadores_manejados.csv` — Supplementary Table 4: 307 combinaciones de polinizador manejado y cultivo
- `datos/visitantes_florales.csv` — Supplementary Table 5 (recortada): 3.359 registros de visitantes florales

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/66KfnYsn9mg)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11389-4](https://doi.org/10.1038/s41586-026-11389-4)
- **Datos originales:** [Supplementary Tables (MOESM3)](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11389-4/MediaObjects/41586_2026_11389_MOESM3_ESM.zip) · [Figshare](https://doi.org/10.6084/m9.figshare.30277033)

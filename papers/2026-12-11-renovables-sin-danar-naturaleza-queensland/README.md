# ¿Cuánto cuesta construir renovables sin pisar a las especies amenazadas?

Un modelo de la transición eléctrica de Queensland (Australia) a 2050 prueba qué pasa si las granjas solares, eólicas y sus líneas de transmisión no pueden instalarse en las zonas más valiosas para 545 especies y comunidades ecológicas amenazadas. Este notebook abre la Table 1, las Extended Data Tables y el Source Data del paper para ver cuánto se protege, cuánto sube la factura proyectada y de dónde sale el sobrecosto.

**El hallazgo:** excluir el **30 %** del territorio más valioso deja fuera de la zona edificable, en promedio, el **91 %** de las distribuciones de esas especies, y el modelo proyecta que la factura de 2050 sube entre **0,85 % y 2,35 %**. Lo que encarece es la transmisión, no la energía. Pasado el 50 %, cada punto extra de protección sale mucho más caro: del 70 % al 90 % se gana 1 punto de cobertura por 2,99 puntos de factura de un hogar.

## Gráfica clave

![Cobertura de las especies amenazadas y aumento de la factura según el territorio excluido](figuras/hero_cobertura_vs_factura.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-11-renovables-sin-danar-naturaleza-queensland/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy
jupyter execute notebook.ipynb
```

## Datos

- `datos/cobertura_biodiversidad.csv` — Table 1: cobertura media (IC 95 %) y conteos de cobertura total, 5 escenarios, 545 especies y comunidades
- `datos/aumento_factura.csv` — Source Data Fig. 4: aumento de la factura de 2050 frente a BAU, 5 escenarios × 2 costos de transmisión × 2 clientes
- `datos/costo_electricidad_2050.csv` — Extended Data Table 2: precio de 2050 por componente (AUD/MWh), 10 escenarios
- `datos/transmision_longitud.csv` — Source Data Fig. 3: km de red existente y nueva, 10 escenarios
- `datos/npv_por_escenario.csv` — Source Data Fig. 2: valor presente de la inversión en generación y transmisión (miles de millones AUD, enteros), 2030–2050
- `datos/solapamiento_tx1_tx2.csv` — Extended Data Table 1: solapamiento de los proyectos entre los dos costos de transmisión
- `datos/servidumbre_existente.csv` — Extended Data Table 6a: franjas de la red existente por categoría de valor para la biodiversidad

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/mbUpinmuRLU)
- **Paper:** [Nature Ecology & Evolution — DOI: 10.1038/s41559-026-03241-9](https://doi.org/10.1038/s41559-026-03241-9)
- **Datos originales:** [Source Data (MOESM5–7)](https://static-content.springer.com/esm/art%3A10.1038%2Fs41559-026-03241-9/MediaObjects/41559_2026_3241_MOESM5_ESM.xlsx) · [Figshare](https://doi.org/10.26188/29604590.v2)

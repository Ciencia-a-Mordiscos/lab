# Cuando el agua llega otro día: agua impredecible y diarrea infantil en India

En Hubli–Dharwad (India), muchos hogares reciben agua por turnos. Con datos de casi 2.000 hogares seguidos en cuatro rondas, el paper encuentra que lo que se asocia con más diarrea en niños menores de 5 años no es que el agua llegue a otra hora, sino que llegue otro día del esperado.

**El hallazgo:** **cuando el agua llegó otro día, los niños tenían 47 % más odds de diarrea (OR 1,47; IC 95 % 1,25–1,74); a otra hora, no se detectó aumento (OR 1,09; 0,90–1,32).** Es una asociación de un estudio observacional.

## Gráfica clave

![Odds ratio de diarrea según el agua llegue otro día, a otra hora o el día esperado frente al agua continua](figuras/or_dia_vs_hora.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-11-30-agua-impredecible-diarrea-infantil-india/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy
jupyter execute notebook.ipynb
```

## Datos

- `datos/prevalencia_y_or_principal.csv` — 9 grupos de suministro (Table 1): observaciones, casos de diarrea, prevalencia y OR ajustados con IC 95 %.
- `datos/or_por_especificacion.csv` — 52 OR ajustados en 4 versiones del modelo (Table 1 y Tables S2–S4).

Los N cuentan observaciones repetidas (hogar × ronda, con varios niños por hogar), no hogares.

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/MDAideidLSU)
- **Paper:** [Nature Water — DOI: 10.1038/s44221-026-00744-4](https://doi.org/10.1038/s44221-026-00744-4)
- **Datos originales:** [Table 1](https://www.nature.com/articles/s44221-026-00744-4/tables/1) y [material suplementario (MOESM1)](https://static-content.springer.com/esm/art%3A10.1038%2Fs44221-026-00744-4/MediaObjects/44221_2026_744_MOESM1_ESM.pdf). Depósito anunciado en Figshare: [10.6084/m9.figshare.30350953](https://doi.org/10.6084/m9.figshare.30350953) (no publicado al 2026-11-30).

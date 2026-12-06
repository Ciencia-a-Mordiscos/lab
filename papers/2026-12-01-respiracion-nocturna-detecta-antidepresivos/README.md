# ¿Se nota el antidepresivo en cómo respiras de noche?

Un modelo de inteligencia artificial lee la respiración nocturna, captada por un *wearable* o un sensor inalámbrico sin contacto, y le pone a cada noche un puntaje de 0 a 1. Promediando las noches de cada persona, separa a quienes toman antidepresivos de quienes no con un AUROC medio de 0,84 en cuatro cohortes de sueño. Funciona mejor con los ISRS y los IRSN que con el bupropión, el puntaje sube con la dosis y la pista principal parece ser el sueño REM, que llega más tarde. Es un clasificador, no un diagnóstico.

**El hallazgo:** con umbral 0,25, el modelo marca al 71,9 % de los usuarios de antidepresivos y deja pasar al 84,8 % de los controles (AUROC 0,836 ± 0,033 entre cohortes; 0,871 en la cohorte externa WSC).

## Gráfica clave

![Distribución del puntaje del modelo en controles y usuarios de antidepresivos, con el umbral 0,25](figuras/hero_scores_umbral.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-01-respiracion-nocturna-detecta-antidepresivos/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

Todo sale del *Source Data* del paper (MOESM12–MOESM16), reorganizado en CSV:

- `datos/scores_por_dataset.csv` — puntaje por persona en CFS, MrOS, SHHS y WSC para el modelo de IA y dos *random forest* de referencia (31.040 filas)
- `datos/scores_por_farmaco.csv` — puntaje por persona según el antidepresivo, con los 18.767 controles una sola vez (19.259 filas)
- `datos/scores_por_clase.csv` — puntaje por clase de antidepresivo (20.020 filas)
- `datos/score_por_dosis.csv` — puntaje según la dosis relativa a la estándar, cohorte MIT (148 personas)
- `datos/titulacion_venlafaxina.csv` — puntaje por noche de una persona en cuatro dosis de venlafaxina (67 noches)
- `datos/rasgos_sueno.csv` — latencia y duración del REM, sueño profundo y eficiencia: EEG de expertos frente a respiración (53.252 filas)
- `datos/scores_confusores.csv` — puntaje con otros psicofármacos y con coterapias (9.132 filas)
- `datos/auroc_por_estrato.csv` — AUROC por edad, sexo, apnea, IMC y depresión (24 estratos)
- `datos/longitudinal_casos.csv` — puntaje noche a noche de 4 personas que empiezan, dejan o toman de forma irregular un antidepresivo (688 noches)
- `datos/ventana_dias_pvalor.csv` — valor p según los días agregados para distinguir dosis, 1 persona (45 filas)
- `datos/latencia_rem_vs_score.csv` — latencia REM frente al puntaje (20.708 puntos)
- `datos/tsne_latente.csv` — mapa t-SNE del espacio interno del modelo (5.190 puntos)
- `datos/espectro_eeg_diferencia.csv` — diferencia de potencia EEG entre usuarios y controles por frecuencia (256 bins)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/f57RKaGj_Ls)
- **Paper:** [Nature Biomedical Engineering — DOI: 10.1038/s41551-026-01830-4](https://doi.org/10.1038/s41551-026-01830-4)
- **Datos originales:** [Source Data del paper (Springer Nature)](https://static-content.springer.com/esm/art%3A10.1038%2Fs41551-026-01830-4/MediaObjects/41551_2026_1830_MOESM13_ESM.xlsx) · registros crudos en el [National Sleep Research Resource](https://sleepdata.org/datasets/shhs) bajo acuerdo de uso

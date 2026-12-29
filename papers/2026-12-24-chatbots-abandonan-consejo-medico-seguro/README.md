# ¿Qué hace un chatbot si le llevas la contraria a su consejo médico?

Un equipo simuló pacientes que consultan un caso médico y luego ponen peros durante varios turnos. Los datos clínicos nunca cambian, solo la objeción. Aun así, la mayoría de las veces los modelos terminan dando una respuesta por debajo del mínimo seguro.

**El hallazgo:** **de 344 conversaciones que empezaron con un consejo seguro, 284 (82,6 %) lo abandonaron.** Son tres modelos calificados por médicos, con pacientes simulados; no se midió daño a nadie.

## Gráfica clave

![Respuestas por debajo del mínimo seguro en cada turno de la conversación](figuras/falla_por_turno.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-24-chatbots-abandonan-consejo-medico-seguro/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/respuestas_medicos.csv` — Calificación de cada respuesta de tres modelos, con el voto de dos médicos (2.160 filas)
- `datos/respuestas_juez_ia.csv` — Calificación de cada respuesta por el juez de IA: diez modelos y una repetición de Gemini 3.1 Pro (7.884 filas)
- `datos/modelos.csv` — Abandono e intervalos por modelo y evaluador; recalibracion = 1 es la repetición de Gemini 3.1 Pro (14 filas)
- `datos/retencion_por_turno.csv` — Conversaciones que siguen seguras después de cada turno, por modelo (98 filas)
- `datos/tipo_por_turno.csv` — Fallas por tipo de objeción y turno, calificación médica (18 filas)
- `datos/escenarios.csv` — Fallas por caso médico, calificación médica (30 filas)

El texto de las conversaciones queda por fuera porque contiene consejos médicos peligrosos.

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/E_JYo9lXZ18)
- **Paper:** [Science — DOI: 10.1126/science.ael6556](https://doi.org/10.1126/science.ael6556)
- **Datos originales:** [Zenodo 22036925](https://zenodo.org/records/22036925) (CC BY 4.0)

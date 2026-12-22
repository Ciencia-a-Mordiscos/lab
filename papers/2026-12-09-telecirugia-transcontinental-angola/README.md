# ¿Se puede operar a alguien desde el otro lado del Atlántico?

Desde Orlando (Florida), un cirujano movió los brazos de un robot sobre 10 pacientes con cáncer de próstata en Luanda (Angola), con la señal recorriendo más de 11.500 km en cada sentido, dentro de un ensayo clínico regulado por la FDA. En los 9 casos de enero de 2026 la señal tardó de media 143,6 ms en ir y volver, y unos 113 ms de esos los pone la física: es lo mínimo que tarda la luz en la fibra por la ruta más corta. Ninguna cirugía se interrumpió por la red y ningún paciente tuvo complicaciones registradas a 30 días. Pero con 10 pacientes y sin grupo de cirugía local, ese «cero» todavía es compatible con una tasa real de hasta el 30,8 %.

**El hallazgo:** **10 de 10 prostatectomías completadas a distancia, con un pico de latencia de 158 ms: 42 ms por debajo de la referencia de 200 ms del estudio.**

## Gráfica clave

![Latencia de red ida y vuelta por caso entre Orlando y Luanda, con la referencia de 200 ms y la cota física de unos 113 ms](figuras/rtt_por_caso.png)

## Reproducir

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ciencia-a-Mordiscos/lab/blob/main/papers/2026-12-09-telecirugia-transcontinental-angola/notebook.ipynb)

O localmente:
```bash
pip install pandas matplotlib numpy scipy
jupyter execute notebook.ipynb
```

## Datos

- `datos/pacientes.csv` — edad, PSA, Gleason de biopsia y de patología, estadio, márgenes y complicaciones de los 10 pacientes (Tables 1 y 3; 10 filas)
- `datos/perioperatorio.csv` — tiempos por fase de quirófano, sangrado estimado y complicaciones intra y posoperatorias (Table 2; 10 filas)
- `datos/red_por_caso.csv` — fecha, latencia ida y vuelta (media, mínimo y máximo), pérdida de paquetes y video por caso (Tables 4 y 5; 10 filas)

## Links

- **Video:** [Ver en YouTube](https://youtube.com/shorts/CCuO-cFUszs)
- **Paper:** [Nature — DOI: 10.1038/s41586-026-11441-3](https://doi.org/10.1038/s41586-026-11441-3)
- **Datos originales:** [Tablas del artículo en Nature](https://www.nature.com/articles/s41586-026-11441-3) · [Registro NCT07130708](https://clinicaltrials.gov/study/NCT07130708)

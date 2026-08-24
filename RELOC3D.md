# RELOC3D — Tomografía sísmica 3D y relocalización de catálogos

Pipeline para obtener un modelo de velocidad tridimensional (Vp, Vp/Vs) y
relocalizar un catálogo sísmico completo usando **SIMUL2023**
(Eberhart-Phillips, 2024).

Es el paso natural después de **RELOC1D**: toma el mejor modelo 1D de VELEST
y lo usa como punto de partida para la inversión tomográfica.

---

## ¿Qué hace?

1. **Inversión tomográfica** — ajusta simultáneamente el modelo de velocidades
   3D y las posiciones de los hipocentros, usando los eventos de mayor calidad
   del catálogo como datos de entrenamiento.

2. **Relocalización iterativa** — relocaliza todos los eventos del catálogo con
   el modelo 3D fijo, eliminando en cascada los picks con residuales altos hasta
   alcanzar la convergencia.

3. **Ángulos de mecanismo focal** — para cada pick del catálogo final calcula
   el azimuth y el ángulo de take-off (desde la vertical), listos para ser
   usados como input en herramientas de inversión de mecanismos focales.

---

## Flujo de trabajo

```
inputs/
  preliminar.txt          ← catálogo (salida de AUTOLOC o RELOC1D)
  station_corrections.sta ← correcciones de estación (salida de RELOC1D)
  velocity_model.mod      ← modelo 1D óptimo (salida de RELOC1D)

    ↓  job1  Preparar estaciones (formato SIMUL)
    ↓  job2  Inicializar grilla 3D desde modelo 1D
    ↓  job3  Convertir catálogo a formato CNSP (P y S por separado)
    ↓  job4  Inversión tomográfica (Vp y Vp/Vs, ~4 iteraciones)
    ↓  job5  Relocalización + cascada de eliminación de picks ruidosos
    ↓  job6  Exportar catálogo final

outputs/
  catalog_relocated.txt   ← catálogo relocalizado con az y take-off angle
  catalog_relocated.csv   ← versión tabular para análisis
  figures/                ← mapas, perfiles, modelo de velocidades
```

---

## Formato del catálogo de salida

Cada evento contiene:

```
2024-12-13T17:15:47.65  -33.783  -70.037  8.37  0.11  7  233.0  D
LMEL   P   3.65  -0.10  242  110
LMEL   S   6.64   0.15  246   --
MT08   P   7.21   0.03    9   82
FAR1   P  10.57   0.24  337   76
...
```

| Campo | Descripción |
|-------|-------------|
| `datetime` | Tiempo de origen (UTC) |
| `lat lon depth` | Hipocentro relocalizado |
| `rms` | Residual RMS del evento (s) |
| `nphases` | Número de fases usadas |
| `gap` | Gap azimutal (°) |
| `quality` | Código de calidad SIMUL (A–E) |
| `STA phase tt res` | Estación, fase, tiempo de viaje desde origen, residual |
| `az toa` | Azimuth (°) y ángulo de take-off desde la vertical (°; `--` para S) |

---

## Herramienta utilizada

**SIMUL2023** — Eberhart-Phillips, D. (2024). *Simultaneous inversion for 3-D
velocity structure and hypocenters using local earthquake travel-time data.*
Zenodo. https://doi.org/10.5281/zenodo.10695070

---

## Dependencias

- Python ≥ 3.10, numpy, pandas, matplotlib, cartopy, obspy
- gfortran (para compilar SIMUL2023 desde el código fuente incluido)

---

## Orden de uso recomendado

```
AUTOLOC  →  RELOC1D  →  RELOC3D
```

AUTOLOC detecta y localiza sismos automáticamente en datos continuos.
RELOC1D obtiene el modelo de velocidad 1D óptimo para la región.
RELOC3D refina las localizaciones usando un modelo 3D ajustado a los datos.

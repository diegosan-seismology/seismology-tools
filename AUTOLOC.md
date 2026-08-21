# AUTOLOC — Detección y localización automática de sismos

## ¿Qué hace?

AUTOLOC procesa datos sísmicos continuos almacenados en formato SDS (SeisComP Data Structure) y produce automáticamente un catálogo de sismos localizados. El pipeline completo va desde la señal cruda hasta coordenadas hipocentrales con estimación de error.

El diseño central es una **eliminación en cascada de falsos positivos**: cada etapa descarta detecciones espurias con mayor confianza, de modo que solo los eventos bien constrenidos llegan al catálogo final.

---

## Pipeline

```
Datos continuos SDS
        │
   [Job 1]  Detección de fases
        │   EQTransformer (deep learning) → picks P y S
        │   PyOcto → asociación de picks en eventos candidatos
        ▼
  1__detections_{modelo}/   (archivos diarios)
        │
   [Job 2]  Localización probabilística
        │   3× NonLinLoc con filtrado iterativo de residuos
        │   Eliminación de picks con residuo > 0.5 s
        │   Control de calidad: error < 30 km, profundidad < 40 km
        ▼
  2__origins_{modelo}/      (archivos diarios)
        │
   [Job 3]  Fusión multi-modelo
        │   Agrupa orígenes dentro de ventanas de 3 s
        │   Selecciona el origen preferido por calidad (nfases, gap, error, RMS)
        ▼
  3__events_all.txt         ← catálogo principal
        │
   [Job 4]  Exportación CSV
        ▼
  3__events_all.csv         ← catálogo final para análisis
```

---

## Tecnologías

| Componente | Herramienta |
|------------|-------------|
| Lectura de datos | ObsPy SDS Client |
| Detector de fases | EQTransformer vía SeisBench (PyTorch) |
| Asociador de fases | PyOcto |
| Localizador | NonLinLoc (método Oct-tree, probabilístico) |
| Modelo de velocidades | 1D por capas (configurable) |
| Modelo 3D opcional | Incorporación de topografía SRTM vía PyGMT |

---

## Inputs necesarios

- **Archivo SDS**: datos continuos organizados como `YEAR/NET/STA/CHA.D/...`
- **`stations.csv`**: lista de estaciones (red, nombre, lat, lon, elevación, canal)
- **`inventory.xml`**: metadatos de instrumentos (StationXML)
- **`nonlinloc/LOC/nlloc.in`**: configuración de grilla y modelo de velocidades

---

## Modelos de picking disponibles

| Clave | Conjunto de entrenamiento |
|-------|--------------------------|
| `instance` | INSTANCE (Italia) |
| `stead` | STEAD (global) |
| `original` | Artículo original EQTransformer |
| `lendb` | LenDB |
| `scedc` | Sur de California |
| `volpick` | Zonas volcánicas |

Se puede correr con múltiples modelos en paralelo y luego fusionar los catálogos con Job 3.

---

## Scripts de visualización

- `plot_seismicity.py` — mapa + secciones de profundidad
- `plot_statistics.py` — histogramas de control de calidad (residuos, gap, error, RMS)
- `plot_time_serie.py` — serie temporal de eventos por día
- `plot_wadati.py` — diagrama de Wadati (regresión Vp/Vs)
- `plot_waveforms.py` — browser interactivo de formas de onda por evento

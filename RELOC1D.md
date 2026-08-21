# RELOC1D — Relocalización sísmica con modelos de velocidad 1D

## ¿Qué hace?

RELOC1D relocaliza un catálogo sísmico existente usando VELEST, buscando el modelo de velocidad 1D que mejor explica los tiempos de llegada observados. El pipeline corre miles de modelos aleatorios en paralelo, selecciona el mejor y relocaliza todos los eventos del catálogo con ese modelo óptimo.

El objetivo es reducir los errores de localización que provienen de usar un modelo de velocidades incorrecto o genérico.

---

## Pipeline

```
Catálogo de entrada (tiempos de llegada P y S)
        │
[Paso 0]  Análisis del catálogo (opcional)
        │   Estadísticas, ranking de estación de referencia
        │
[Job 1]  Archivo de estaciones
        │   Convierte stations.csv al formato VELEST
        │
[Job 2]  Selección de eventos de calidad
        │   Filtra eventos bien constrenidos para la inversión del modelo
        │
[Job 3]  Búsqueda masiva de modelos 1D
        │   N modelos aleatorios en paralelo
        │   Inversión simultánea (modo simultáneo, 2 iteraciones)
        ▼
[Job 4]  Selección del mejor modelo
        │   Ranking interactivo por RMS
        │   El usuario selecciona el modelo final
        │
[Job 5]  Relocalización completa
        │   Todos los eventos con el modelo óptimo
        │   Lotes de ≤999 eventos, 4 iteraciones (modo single-event)
        │
[Job 6]  Exportación
        ▼
  outputs/relocalized.csv   ← catálogo relocalizado
```

---

## Tecnologías

| Componente | Herramienta |
|------------|-------------|
| Localizador | VELEST (binario Fortran 32-bit) |
| Inversión del modelo | Modo simultáneo de VELEST |
| Relocalización | Modo single-event de VELEST |
| Paralelización | Python multiprocessing |

---

## Inputs necesarios

- **Catálogo de entrada**: tiempos de llegada P y S por evento y estación
- **`stations.csv`**: lista de estaciones con coordenadas
- **Modelo de velocidades inicial**: configurado en `config.py`

---

## Scripts de visualización

- `plot_seismicity.py` — mapa de sismicidad relocalizada
- `plot_statistics.py` — distribución de residuos y calidad
- `plot_time_serie.py` — serie temporal de eventos
- `plot_wadatti.py` — diagrama de Wadati
- `plot_velocity_models.py` — comparación de modelos 1D candidatos
- `plot_best_inversions.py` — convergencia de las mejores inversiones
- `plot_cnv.py` — análisis de los archivos CNV de VELEST

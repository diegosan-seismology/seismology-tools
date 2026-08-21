# TREMOR — Detección y localización de tremor volcánico

## ¿Qué hace?

TREMOR detecta y localiza episodios de tremor volcánico en datos sísmicos continuos usando matrices de covarianza espectral. A diferencia de los sismos (señales impulsivas con fases P y S claras), el tremor es una señal emergente y continua que no puede detectarse con métodos clásicos de picking.

El pipeline usa la librería [`covseisnet`](https://github.com/leonard-seydoux/covseisnet) para caracterizar el campo de ondas en frecuencia y luego localizar la fuente por retroproyección 3D de la energía coherente.

---

## Pipeline

```
Datos continuos SDS
        │
[Job 1]  Matrices de covarianza espectral
        │   STFT por ventanas de tiempo
        │   Matrices de covarianza entre pares de estaciones
        ▼
  1__COVARIANCE_MATRIX/   (matrices diarias)
        │
        ├──────────────────────────────────────────┐
        │ Rama A                                    │ Rama B
[Job 2]  Ancho espectral               [Job 3]  Verosimilitud 3D
        │   Indicador de coherencia              │   Retroproyección por ventana
        │   del campo de ondas                   │   Procesamiento en paralelo
        ▼                                        ▼
  2__COHERENCE/                        3__LIKELIHOOD/
        │                                        │
        └──────────────────┬───────────────────┘
                           │
                    [Job 4]  Catálogo clasificado
                           │   Tremor / Sismo / Rechazado
                           ▼
                    4__CATALOG/
                           │
                    [Job 5]  Densidades de verosimilitud
                           │   Mapas 3D apilados por episodio
                           ▼
                    5__OUTPUTS/
```

---

## Tecnologías

| Componente | Herramienta |
|------------|-------------|
| Análisis espectral | covseisnet (matrices de covarianza) |
| Detección de tremor | Ancho espectral (network covariance) |
| Localización | Retroproyección 3D (back-projection) |
| Modelo de velocidades 3D | Grilla de velocidades interpolada desde perfil 1D |
| Topografía | DEM recortado con GMT |

---

## Inputs necesarios

- **Archivo SDS**: datos continuos
- **`stations.csv`**: lista de estaciones con coordenadas
- **`inventory.xml`**: metadatos de instrumentos
- **`velocity_model_1D.csv`**: perfil de velocidades 1D de referencia

---

## Setup previo (una vez por área de estudio)

- `cut_dem.py` — recorta el DEM digital del área (requiere GMT)
- `build_3D_velocity_model.py` — construye la grilla 3D de velocidades interpolando el perfil 1D sobre la topografía

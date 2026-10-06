# DEQIN-dev — Monitor volcánico en tiempo real

## ¿Qué hace?

DEQIN-dev es un sistema de monitoreo volcánico en tiempo real para la red GEMA-UdeC en el Alto Biobío, Chile. Integra tres fuentes de información en un pipeline modular y autónomo:

- **Sismicidad**: detecta, localiza y calcula magnitudes de sismos automáticamente
- **Tremor volcánico**: SSAM (espectro de amplitud) o amplitud wavelet en una estación por volcán; alternativamente, ancho espectral de la matriz de covarianza de un grupo de estaciones
- **Cámaras**: monitoreo visual con IA para análisis de fumarolas (en desarrollo)

El sistema corre en producción de forma continua (loop sin intervalo fijo — reinicia al terminar cada ciclo) y está diseñado para operar de forma autónoma y no supervisada.

---

## Arquitectura modular

```
DEQIN-dev/
├── live-jobs/          ← orquestador: lanza los módulos activos en orden
├── seis/               ← módulo sísmico + tremor
└── cam/                ← módulo cámaras (en desarrollo)
```

Cada módulo tiene su propio `config_*.py` — el único archivo que hay que editar para ajustar parámetros.

---

## Pipeline sísmico

```
Archivo SDS (últimas N horas en realtime / rango de fechas en histórico)
        │
   [Job 1 — run_detect_earthquakes.py]
        │   EQTransformer (SeisBench) → picks P/S
        │   PyOcto → asociación de picks en eventos
        │   3× NonLinLoc (cascada con filtrado de residuos)
        │   SourceSpec → Mw, Ml, Mo
        ▼
   outputs/origins/*.txt     ← una detección por evento (puede haber duplicados entre runs)
        │
   [Job 2 — run_origins_to_event.py]
        │   Agrupa detecciones del mismo sismo (dt ≤ 5 s)
        │   Selecciona la mejor (prioridad: magnitud → score)
        ▼
   outputs/events/*.txt      ← catálogo: un archivo por sismo único, sin duplicados
```

---

## Pipeline de tremor volcánico

Un método a la vez, elegido con `tremor_method` en `config_tremor.py`:

```
Archivo SDS (día actual en realtime / rango en histórico)
        │
   [Job 3 — run_detect_tremor.py]
        │
        ├── 'ssam' (por defecto) — una estación por volcán, componente vertical
        │     Remuestreo a 25 Hz, ventanas de 600 s con 50 % de traslape
        │     Espectro de amplitud (promedio de segmentos FFT de 1024 muestras)
        │     → 512 frecuencias, amplitud calibrada con armónicos sintéticos
        │     → outputs/ssam/<volcán>/<NET.STA.CHA>/YYYYMMDD.pickle
        │
        ├── 'wavelet' — misma estación y ventanas, wavelet de Morlet
        │     → outputs/wavelet/<volcán>/<NET.STA.CHA>/YYYYMMDD.pickle
        │
        └── 'spectral_width' — por grupo de estaciones
              Matriz de covarianza (covseisnet) → ancho espectral
              → outputs/spectral_width/<grupo>/YYYYMMDD.pickle
```

Los resultados se grafican en dB (RSAM por banda + espectrograma SSAM) en `seis/plot_tremor.py` y en el reporte PDF (`report/`).

---

## Tecnologías

| Componente | Herramienta |
|------------|-------------|
| Lectura de datos | ObsPy SDS Client |
| Detector de fases | EQTransformer vía SeisBench (PyTorch) |
| Asociador de fases | PyOcto |
| Localizador | NonLinLoc (Oct-tree, probabilístico) |
| Magnitudes | SourceSpec (espectral, Mw/Ml/Mo) |
| Tremor — SSAM / wavelet | NumPy / SciPy (FFT, Morlet) |
| Tremor — spectral width | covseisnet ≥ 1.0 |
| Modelo de velocidades | 1D por capas (red GEMA-UdeC) |

---

## Modos de operación

| Modo | Descripción |
|------|-------------|
| **Realtime** | Analiza desde medianoche hasta ahora menos `delta_sec` de latencia; loop continuo |
| **Histórico** | Procesa un rango de fechas; los módulos se corren directamente sin el orquestador |

---

## Outputs

| Archivo | Descripción |
|---------|-------------|
| `outputs/origins/*.txt` | Detecciones sísmicas (13 campos: tiempo, hipocentro, magnitudes, picks) |
| `outputs/events/*.txt` | Catálogo final — un sismo único por archivo |
| `outputs/ssam/<volcán>/<NET.STA.CHA>/YYYYMMDD.pickle` | SSAM diario por estación (512 frecuencias × 287 ventanas) |
| `outputs/wavelet/<volcán>/<NET.STA.CHA>/YYYYMMDD.pickle` | Amplitud wavelet diaria por estación |
| `outputs/spectral_width/<grupo>/YYYYMMDD.pickle` | Spectral width diario por grupo de estaciones |

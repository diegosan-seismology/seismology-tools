# DEQIN-dev — Monitor volcánico en tiempo real

## ¿Qué hace?

DEQIN-dev es un sistema de monitoreo volcánico en tiempo real diseñado para la red GEMA-UdeC en el Alto Biobío. Integra múltiples fuentes de datos — sismicidad, tremor volcánico y cámaras — para caracterizar automáticamente la actividad de los volcanes de la zona. El módulo sísmico procesa datos continuos desde un archivo SDS y produce localizaciones hipocentrales y magnitudes automáticas; los módulos de tremor y cámaras están en desarrollo activo.

El sistema corre en producción como servicio systemd (timer cada 1 minuto) y está diseñado para operar de forma autónoma y no supervisada.

---

## Pipeline

```
Datos en vivo (últimas N horas, archivo SDS)
        │
   [Job 1]  Detección de fases
        │   EQTransformer (SeisBench, modelo instance) → picks P y S
        │   PyOcto → asociación de picks en eventos candidatos
        ▼
        │
   [Job 1]  Localización
        │   3× NonLinLoc con filtrado iterativo de residuos
        │   Filtro de calidad: error < 50 km, profundidad < 40 km
        ▼
        │
   [Job 1]  Magnitudes
        │   SourceSpec → Mw, Ml, Mo (espectral)
        ▼
  outputs/origins/*.txt   ← un archivo por evento (localización + magnitudes)
```

---

## Tecnologías

| Componente | Herramienta |
|------------|-------------|
| Lectura de datos | ObsPy SDS Client |
| Detector de fases | EQTransformer vía SeisBench (PyTorch) |
| Asociador de fases | PyOcto |
| Localizador | NonLinLoc (método Oct-tree, probabilístico) |
| Magnitudes | SourceSpec (espectral) |
| Modelo de velocidades | 1D por capas (red GEMA-UdeC) |

---

## Inputs necesarios

- **Archivo SDS**: datos continuos en tiempo real (`/store4/archive`)
- **`inventory/inventory.xml`**: metadatos de instrumentos de la red GEMA (StationXML)
- **`nonlinloc/LOC/`**: configuración, grillas y tablas de tiempos de viaje para NLL
- **`sourcespec/source_spec.conf`**: configuración de SourceSpec para la red GEMA

---

## Modo de operación

| Modo | Descripción |
|------|-------------|
| **Realtime** | Procesa las últimas N horas de datos en vivo; corre en loop via systemd |
| **Histórico** | Procesa un día completo pasado; útil para reprocesar o comparar |

---

## Outputs

Cada evento detectado y localizado genera un archivo `.txt` en `outputs/origins/` con 13 campos:

```
evti  evla  evlo  evde  evrms  n_picks  evgap  errx  erry  errz  Mw  Ml  Mo
STA   fase  tiempo_llegada  residuo
...
```

Las magnitudes aparecen como `--` si no pudieron calcularse (pocas estaciones o evento muy pequeño).

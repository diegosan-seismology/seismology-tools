# MAGNITUDES

Pipeline automatizado para calcular parámetros espectrales de fuente sísmica — Mw, Ml, frecuencia de esquina (fc), t\*, caída de esfuerzos estática (ssd), radio de fuente y momento escalar (Mo) — a partir de registros de redes sísmicas locales.

---

## ¿Qué hace?

1. Lee un catálogo sísmico en formato NonLinLoc y convierte cada evento a QuakeML.
2. Extrae formas de onda desde un archivo SDS local para todas las estaciones.
3. Corre [SourceSpec](https://github.com/seismicsource/sourcespec) en paralelo (inversión espectral de ondas S).
4. Compila los resultados en un único CSV con todos los parámetros de fuente.
5. Exporta el catálogo de entrada, con sus picks, junto a las magnitudes calculadas.

Los catálogos finales incluyen solo eventos en que Mw o Ml tiene un mínimo de estaciones (`MIN_STATIONS` en `config.py`, 4 por defecto). La magnitud que no lo alcanza se escribe como `nan`, y sin Mw válido también quedan en `nan` Mo, fc, t\*, ssd y radio.

---

## Pipeline (4 pasos)

| Paso | Script | Descripción |
|------|--------|-------------|
| 1 | `job1__export_quakeml.py` | Convierte el catálogo a archivos QuakeML individuales por evento |
| 2 | `job2__compute_magnitudes.py` | Extrae formas de onda y corre SourceSpec en paralelo |
| 3 | `job3__export_csv.py` | Compila los resultados en `outputs/catalog_magnitudes.csv` |
| 4 | `job4__export_catalog.py` | Une el catálogo con picks y las magnitudes en `outputs/catalog_magnitudes.txt` |

Scripts adicionales de visualización: `plot_magnitudes.py` (diagramas Gutenberg-Richter) y `plot_seismicity.py` (mapa con secciones cruzadas).

---

## Inputs requeridos

| Archivo | Descripción |
|---------|-------------|
| `inputs/catalog.txt` | Catálogo sísmico en formato NonLinLoc |
| `inputs/inventory.xml` | Respuesta instrumental en formato StationXML |
| `inputs/stations.csv` | Lista de estaciones (`network,station,latitude,longitude,altitude,channel`) |
| Archivo SDS | Archivo de formas de onda local (ruta configurable en `config.py`) |

---

## Tecnologías

- **[SourceSpec](https://github.com/seismicsource/sourcespec)** — inversión espectral de ondas S
- **[ObsPy](https://docs.obspy.org/)** — lectura de formas de onda y QuakeML
- **cartopy / matplotlib** — visualización
- Python 3.10, 3.11 o 3.12 (SourceSpec 1.8 requiere `matplotlib < 3.9` y `scipy < 1.14`), multiprocessing (20 workers por defecto)

---

## Parámetros de fuente calculados

| Columna | Descripción |
|---------|-------------|
| `Mw` | Magnitud de momento |
| `Ml` | Magnitud local |
| `fc` | Frecuencia de esquina (Hz) |
| `t_star` | Parámetro de atenuación t\* (s) |
| `ssd` | Caída de esfuerzos estática (MPa) |
| `radius` | Radio de fuente (m) |
| `Mo` | Momento sísmico escalar (N·m) |

---

## Acceso

Repositorio privado. Si eres estudiante o colaborador y necesitas acceso, contáctame directamente.

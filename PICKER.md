# PICKER — Picking manual de fases sísmicas y polaridades

## ¿Qué hace?

PICKER es una herramienta para la revisión manual de formas de onda y el picking interactivo de fases P/S y polaridades, usando **SeisGram2K** como visor. Lee datos directamente desde un archivo SDS y un `inventory.xml`, por lo que el único input necesario del catálogo es el **tiempo de origen** (`evti`) — sin necesidad de saber de antemano qué estaciones tienen picks.

---

## Pipeline

```
Catálogo de eventos (solo evti necesario)
        │
        ▼
Menú interactivo en terminal
  (eventos marcados ✓ a medida que se van picando)
        │
        ▼
Lee waveforms de TODAS las estaciones del inventory
desde el archivo SDS (ventana configurable: ±N segundos del origen)
        │
        ▼
SeisGram2K — picking interactivo por estación
  → los picks existentes se cargan automáticamente al reabrir
        │
        ▼
outputs/<evid>.pick   ← formato NonLinLoc
```

---

## Tecnologías

| Componente | Herramienta |
|------------|-------------|
| Lectura de datos | ObsPy SDS Client |
| Visor interactivo | SeisGram2K (Java) |
| Metadatos de red | StationXML (ObsPy) |

---

## Formatos de catálogo soportados

| Format | Descripción |
|--------|-------------|
| `nonlinloc` | 10 campos: evti + hipocentro + errores + picks opcionales |
| `catalog` | 7 campos: evti + hipocentro + nph + gap |
| `basic` | 5 campos: evti + hipocentro + n_picks |
| `simul` | Formato SIMUL2023 |

En el futuro: `csv` para catálogos con solo tiempos de origen.

---

## Outputs

Archivo `outputs/<evid>.pick` en formato NonLinLoc, compatible con AUTOLOC y RELOC1D.

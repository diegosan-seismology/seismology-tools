# Seismology Tools — Diego González-Vidal

Herramientas de procesamiento sísmico desarrolladas para investigación y docencia en el grupo de sismología de la Universidad de Concepción.

Cada herramienta está diseñada como un pipeline independiente y autocontenido: clona el repositorio, edita un único archivo de configuración (`config.py`) y corre los scripts en orden.

> **Acceso:** Los repositorios son de acceso libre previa solicitud personal. Si eres estudiante, investigador o colaborador interesado, escríbeme directamente a diegogonzalezv@udec.cl y te agrego como colaborador en GitHub.

---

## Herramientas disponibles

| Herramienta | Descripción | Documentación | Repositorio |
|-------------|-------------|---------------|-------------|
| **AUTOLOC** | Detección y localización automática de sismos en datos continuos SDS (SeisBench) | [→ ver detalle](AUTOLOC.md) | [GitHub](https://github.com/diegosan-seismology/AUTOLOC) |
| **RELOC1D** | Relocalización sísmica con búsqueda masiva de modelos de velocidad 1D (VELEST) | [→ ver detalle](RELOC1D.md) | [GitHub](https://github.com/diegosan-seismology/RELOC1D) |
| **RELOC3D** | Tomografía sísmica 3D y relocalización absoluta (SIMUL2023) | [→ ver detalle](RELOC3D.md) | [GitHub](https://github.com/diegosan-seismology/RELOC3D) |
| **TREMOR** | Detección y localización de tremor volcánico (covseisnet) | [→ ver detalle](TREMOR.md) | [GitHub](https://github.com/diegosan-seismology/TREMOR) |
| **MAGNITUDES** | Cálculo automático de Mw, Ml y parámetros de fuente espectral (SourceSpec) | [→ ver detalle](MAGNITUDES.md) | [GitHub](https://github.com/diegosan-seismology/MAGNITUDES) |
| **DEQIN-dev** | Monitor volcánico en tiempo real — sismicidad, tremor (SSAM por volcán) y cámaras (red GEMA-UdeC, Alto Biobío) | [→ ver detalle](DEQIN-dev.md) | [GitHub](https://github.com/diegogonzalezvidal/DEQIN-dev) |
| **PICKER** | Picking manual de fases sísmicas y polaridades con SeisGram2K (SDS + inventory) | [→ ver detalle](PICKER.md) | [GitHub](https://github.com/diegosan-seismology/PICKER) |

---

## Bases de datos sísmicas disponibles

Inventario de los archivos SDS continuos en los servidores del laboratorio: redes, estaciones y rangos temporales de cada proyecto.

[→ Ver inventario completo de bases de datos](SDS_DATABASE/README.md)

---

## Contacto

**Diego González-Vidal**  
Universidad de Concepción  
diegogonzalezv@udec.cl  
https://diegosan.cl

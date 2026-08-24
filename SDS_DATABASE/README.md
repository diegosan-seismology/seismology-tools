# Bases de datos sísmicas disponibles — Grupo de Sismología UdeC

Inventario de los archivos sísmicos continuos en formato SDS (SeisComP Data Structure) disponibles en los servidores del laboratorio. Cada base de datos corresponde a un proyecto o zona de estudio independiente.

> **Formato SDS:** `YYYY/NET/STA/CHA.D/NET.STA.LOC.CHA.D.YYYY.DOY`  
> Para acceder a los datos usa ObsPy: `obspy.clients.filesystem.sds.Client(path)`

---

## Resumen general

| Base de datos | Ruta | Rango | Estaciones | Área |
|---------------|------|-------|-----------|------|
| [GEMA-UdeC](#gema-udec) | `/store4/archive` | 2016–2026 | 16 | Red propia UdeC — Biobío / Araucanía |
| [SDS-CALLAQUI](#sds-callaqui) | `/store5/SDS/SDS-CALLAQUI` | 2016–2026 | 11 | Volcán Callaqui |
| [SDS-LONQUIMAY](#sds-lonquimay) | `/store5/SDS/SDS-LONQUIMAY` | 2016–2025 | 10 | Volcán Lonquimay |
| [SDS-COPAHUE](#sds-copahue) | `/store4/SDS/SDS-COPAHUE` | 2012–2026 | 16 | Volcán Copahue |
| [SDS-NEVADOSCHILLAN](#sds-nevadoschillan) | `/store4/SDS/SDS-NEVADOSCHILLAN` | 2012–2023 | 9 | Volcán Nevados de Chillán |
| [SDS-DESCABEZADO](#sds-descabezado) | `/store4/SDS/SDS-DESCABEZADO` | 2016–2025 | 6 | Volcán Descabezado Grande |
| [SDS-MAULE](#sds-maule) | `/store4/SDS/SDS-MAULE` | 2022–2025 | 8 | Zona de subducción Maule |
| [SDS-VILLARRICA](#sds-villarrica) | `/store4/SDS/SDS-VILLARRICA` | 2014–2023 | 24 | Volcán Villarrica |
| [SDS-CHOSHUENCO](#sds-choshuenco) | `/store5/SDS/SDS-CHOSHUENCO` | 2019–2025 | 6 | Volcán Choshuenco |
| [SDS-HUILOHUILO](#sds-huilohuilo) | `/store5/SDS/SDS-HUILOHUILO` | 2023–2024 | 21 | Reserva Huilo-Huilo |
| [SDS-LLAIMA](#sds-llaima) | `/store5/SDS/SDS-LLAIMA` | 2015 | 33 | Volcán Llaima |
| [SDS-TAITAO](#sds-taitao) | `/store5/SDS/SDS-TAITAO` | 2019–2021 | 12 | Península de Taitao |
| [SDS-PETEROA](#sds-peteroa) | `/store4/SDS/SDS-PETEROA` | 2024–2025 | 5 | Volcán Peteroa |
| [SDS-ATACAMA](#sds-atacama) | `/store4/SDS/SDS-ATACAMA` | 2020–2026 | >150 | Norte de Chile — Atacama |
| [SDS-TENIENTE](#sds-teniente) | `/store1/SDS/SDS-TENIENTE` | 2024–2026 | ~55 | Mina El Teniente |
| [SDS-GEOTEAM](#sds-geoteam) | `/store5/SDS/SDS-GEOTEAM` | 2013–2015 | ~48 | Campaña temporal Geoteam |
| [SDS-ARAUCO](#sds-arauco) | `/store5/SDS/SDS-ARAUCO` | 2010–2011 | ~91 | Secuencia de Arauco 2010 |
| [store6/SDS](#store6sds-archivo-maestro) | `/store6/SDS` | 2010–2026 | >300 | **Archivo maestro consolidado** |

---

## GEMA-UdeC

**Ruta:** `/store4/archive`  
**Red:** `GM`  
**Descripción:** Red sismológica propia del grupo de Geofísica y Modelado Ambiental (GEMA) de la UdeC. Cubre el arco volcánico entre Lonquimay y Callaqui.

| Estación | Rango |
|----------|-------|
| GM.CALL | 2016–2026 |
| GM.COPA | 2016–2026 |
| GM.COP2 | 2016–2021 |
| GM.COP3 | 2022–2026 |
| GM.LONQ | 2016–2024 |
| GM.LON1 | 2024–2026 |
| GM.MANZ | 2017–2026 |
| GM.MAYA | 2018–2026 |
| GM.TOL1 | 2016–2021 |
| GM.TOL2 | 2021–2026 |
| GM.MULA | 2021–2026 |
| GM.PEHU | 2022–2026 |
| GM.ANTU | 2022–2026 |
| GM.MUG1 | 2024–2026 |
| GM.GUAR | 2025–2026 |
| GM.LAJA | 2026 |

---

## SDS-CALLAQUI

**Ruta:** `/store5/SDS/SDS-CALLAQUI`  
**Redes:** `GM`, `TC`  
**Descripción:** Red mixta (GEMA + OVDAS/TC) en torno al volcán Callaqui.

| Estación | Rango |
|----------|-------|
| GM.CALL | 2016–2026 |
| GM.COPA | 2016–2026 |
| GM.COP2 | 2016–2021 |
| GM.COP3 | 2022–2026 |
| GM.MAYA | 2018–2026 |
| GM.MULA | 2021–2026 |
| GM.PEHU | 2022–2026 |
| GM.MUG1 | 2024–2026 |
| GM.GUAR | 2025–2026 |
| TC.CAQ | 2018–2026 |
| TC.PIT | 2018–2026 |

---

## SDS-LONQUIMAY

**Ruta:** `/store5/SDS/SDS-LONQUIMAY`  
**Redes:** `GM`, `TC`  
**Descripción:** Red mixta (GEMA + OVDAS/TC) en torno al volcán Lonquimay.

| Estación | Rango |
|----------|-------|
| GM.LONQ | 2016–2024 |
| GM.LON1 | 2024–2025 |
| GM.MANZ | 2017–2025 |
| GM.TOL1 | 2016–2021 |
| GM.TOL2 | 2021–2025 |
| TC.FIL | 2018–2022 |
| TC.HMO | 2018–2022 |
| TC.LO2 | 2018–2022 |
| TC.MAL | 2018, 2022 |
| TC.NAV | 2018–2022 |

---

## SDS-COPAHUE

**Ruta:** `/store4/SDS/SDS-COPAHUE`  
**Redes:** `GM`, `TC`, `CP`, `VV`  
**Descripción:** Red volcánica del volcán Copahue. Es el archivo con mayor continuidad temporal (2012–2026).

| Estación | Rango |
|----------|-------|
| TC.MAH | 2012–2026 |
| TC.COP | 2013–2026 |
| TC.HIT | 2013–2026 |
| TC.MAQ | 2013–2026 |
| TC.MLZ | 2013–2026 |
| TC.BOS | 2014–2025 |
| TC.FR2 | 2014–2026 |
| TC.RAL | 2014–2026 |
| GM.COPA | 2016–2026 |
| CP.NAN3 | 2020–2021 |
| CP.NAN4 | 2020–2021 |
| CP.NAN5 | 2020–2021 |
| VV.AGS | 2021 |
| VV.BAY | 2021 |
| VV.TLP | 2021 |
| TC.PE2 | 2024–2026 |

---

## SDS-NEVADOSCHILLAN

**Ruta:** `/store4/SDS/SDS-NEVADOSCHILLAN`  
**Red:** `TC`  
**Descripción:** Red OVDAS para el complejo volcánico Nevados de Chillán.

| Estación | Rango |
|----------|-------|
| TC.FRE | 2012–2023 |
| TC.PLA | 2012–2023 |
| TC.NBL | 2015–2023 |
| TC.SHG | 2015–2023 |
| TC.CHS | 2017–2023 |
| TC.FU2 | 2017–2023 |
| TC.ROB | 2017–2023 |
| TC.LBN | 2021–2023 |
| TC.PTZ | 2022–2023 |

---

## SDS-DESCABEZADO

**Ruta:** `/store4/SDS/SDS-DESCABEZADO`  
**Red:** `TC`  
**Descripción:** Red OVDAS para el volcán Descabezado Grande.

| Estación | Rango |
|----------|-------|
| TC.AZL | 2016–2025 |
| TC.DES | 2016–2025 |
| TC.QZP | 2016–2025 |
| TC.RAJ | 2016–2025 |
| TC.GUP | 2017–2025 |
| TC.BRR | 2021–2025 |

---

## SDS-MAULE

**Ruta:** `/store4/SDS/SDS-MAULE`  
**Red:** `TC`  
**Descripción:** Red sísmica en la zona de subducción de Maule.

| Estación | Rango |
|----------|-------|
| TC.ARA | 2022–2025 |
| TC.BRC | 2022–2025 |
| TC.CLD | 2022–2025 |
| TC.CO2 | 2022–2025 |
| TC.MAU | 2022–2025 |
| TC.NI2 | 2022–2025 |
| TC.PUE | 2022–2025 |
| TC.BOB | 2022 |

---

## SDS-VILLARRICA

**Ruta:** `/store4/SDS/SDS-VILLARRICA`  
**Redes:** `TC`, `3H`  
**Descripción:** Red volcánica del volcán Villarrica. Incluye una campaña temporal de corto periodo (red 3H, 2014–2015).

| Estación | Rango |
|----------|-------|
| TC.CVV | 2014–2018 |
| TC.CV2 | 2019–2023 |
| TC.KIK | 2014–2023 |
| TC.TRA | 2014–2023 |
| TC.VN2 | 2014–2023 |
| TC.DOM | 2015–2020 |
| TC.DO2 | 2019–2023 |
| TC.CHP | 2015–2023 |
| TC.MRN | 2015–2023 |
| TC.PCH | 2015–2023 |
| TC.VTD | 2015–2022 |
| TC.ALU | 2015 |
| TC.AL2 | 2016–2022 |
| TC.RIN | 2021–2022 |
| 3H.LS4S–LZ1B | 2014–2015 (~10 nodos) |

---

## SDS-CHOSHUENCO

**Ruta:** `/store5/SDS/SDS-CHOSHUENCO`  
**Red:** `TC`  
**Descripción:** Red OVDAS para el volcán Choshuenco.

| Estación | Rango |
|----------|-------|
| TC.MOX | 2019–2025 |
| TC.NEL | 2019–2025 |
| TC.NID | 2019–2025 |
| TC.PIR | 2019–2025 |
| TC.ENS | 2020–2025 |
| TC.PIL | 2019, 2023 |

---

## SDS-HUILOHUILO

**Ruta:** `/store5/SDS/SDS-HUILOHUILO`  
**Redes:** `9G`, `TC`, `C`, `C1`  
**Descripción:** Campaña sísmica en la Reserva Huilo-Huilo (2023–2024). Incluye red de nodos (9G), estaciones OVDAS y estaciones de campaña.

| Estaciones | Rango |
|-----------|-------|
| 9G.LO01–LO14 (14 nodos) | 2023–2024 |
| TC.ENS, MOX, NEL, NID, PIR | 2023–2024 |
| TC.PIL | 2023 |
| C.GO06 | 2023–2024 |
| C1.LR03, LR05 | 2023–2024 |

---

## SDS-LLAIMA

**Ruta:** `/store5/SDS/SDS-LLAIMA`  
**Redes:** `LL`, `TC`  
**Descripción:** Campaña sísmica intensiva en el volcán Llaima (solo 2015). 33 estaciones de corto periodo.

| Estaciones | Rango |
|-----------|-------|
| LL.BAD, BVL, CHM, CIN, CTF, DTH, GEO, HFH, HRD, HRS, LAG, LAH, LST, MAG, MDV, MIC, PAX, POW, RAB, RLW, ROD, SCT, SMM, STM, TRL, WAT (26) | 2015 |
| TC.AGU, CON, CRU, LAV, LLA, PAI, ROC (7) | 2015 |

---

## SDS-TAITAO

**Ruta:** `/store5/SDS/SDS-TAITAO`  
**Red:** `YY`  
**Descripción:** Red temporal en la Península de Taitao (2019–2021). 12 estaciones operando en los tres años.

| Estaciones | Rango |
|-----------|-------|
| YY.CJ01–CJ13 (12 estaciones, sin CJ05) | 2019–2021 |

---

## SDS-PETEROA

**Ruta:** `/store4/SDS/SDS-PETEROA`  
**Red:** `TC`  
**Descripción:** Red OVDAS para el volcán Peteroa. Archivo reciente.

| Estaciones | Rango |
|-----------|-------|
| TC.AD2, CRI, PET, TEN, VIE | 2024–2025 |

---

## SDS-ATACAMA

**Ruta:** `/store4/SDS/SDS-ATACAMA`  
**Redes:** `3V`, `C`, `C1`, `CX`, `IU`, `XZ`, `Y6`, `Z7`  
**Descripción:** Archivo de gran escala del norte de Chile. Incluye redes permanentes (IU, CX), temporales (Y6, XZ, Z7) y de campaña (3V, C1). Más de 150 estaciones únicas.

| Red | Estaciones | Rango |
|-----|-----------|-------|
| IU | LCO | 2020–2024 |
| CX | PB10, PB14, PB19, PX06 | 2020–2025 |
| C | GO03, GO04 | 2020–2026 |
| C1 | AC01–AC07, CO01, CO05, CO10 | 2020–2026 |
| Y6 | ~80 estaciones (BB, SP, GE, BR, GR, SR) | 2020–2022 |
| XZ | MB01–MB25 (~26) | 2021–2024 |
| 3V | IM01–IM23, IR, RI (~30) | 2022–2026 |
| Z7 | L101–LZ03 (~25) | 2023 |

---

## SDS-TENIENTE

**Ruta:** `/store1/SDS/SDS-TENIENTE`  
**Redes:** `6R`, `C`, `C1`, `RI`, `TC`  
**Descripción:** Archivo sísmico de la mina El Teniente. Incluye red de geófonos de mina (6R) y estaciones de banda ancha.

| Red | Estaciones | Rango |
|-----|-----------|-------|
| 6R | E000–E031 (~32 nodos de mina) | 2024–2025 |
| C | FAR1, LMEL, ROC1 | 2024–2025 |
| C1 | BO01–BO04, MT01–MT18, VA01–VA06 (~28) | 2024–2025 |
| RI | AAGR, ACHCA, AUSP, AVIZ | 2024–2026 |
| TC | ALF, CAZ, MOR, SNJ, TUP | 2024–2025 |

---

## SDS-GEOTEAM

**Ruta:** `/store5/SDS/SDS-GEOTEAM`  
**Redes:** `3H`, `C`, `C1`, `GT`  
**Descripción:** Campaña de Geoteam (2013–2015). ~48 estaciones distribuidas en redes temporales de corto periodo y banda ancha.

| Red | Estaciones | Rango |
|-----|-----------|-------|
| GT | BB01–BB11, SP01–SP10 (~21) | 2013–2015 |
| C | GO06 | 2013–2015 |
| C1 | BI02, BI03, LC01, ML02 | 2014–2015 |
| 3H | LB1S–LZ3S (~30 nodos) | 2014–2015 |

---

## SDS-ARAUCO

**Ruta:** `/store5/SDS/SDS-ARAUCO`  
**Redes:** `3A`, `C`, `XS`, `XX`, `XY`  
**Descripción:** Campaña post-terremoto de Arauco/Maule 2010. ~91 estaciones en 2010, subconjunto en 2011. Incluye redes temporales internacionales (XS, XX, XY) y nacionales (3A).

| Red | Estaciones | Rango |
|-----|-----------|-------|
| XY | U01B–U75B (~42 nodos) | 2010 |
| 3A | L002–LX0B, QC08, QC11, U16B, U40B, U69B, UO2B (~20) | 2010 |
| XS | QC02–QF26A (~12) | 2010–2011 |
| XX | LA01–LA1P (~11) | 2010–2011 |
| C | CCH2, COCH | 2010–2011 |

---

## store6/SDS — Archivo maestro

**Ruta:** `/store6/SDS`  
**Descripción:** Archivo consolidado que agrupa todas las bases de datos anteriores en una sola estructura SDS. Es el **archivo de referencia principal** del servidor — si buscas datos de cualquier proyecto, probablemente estén aquí.

- **Rango total:** 2010–2026  
- **Redes:** 3A, 3H, 3V, 9G, AD, C, C1, CP, CX, GM, GT, IU, LL, RI, TC, VV, XS, XX, XY, XZ, Y6, YY, Z7  
- **Estaciones únicas:** >300  
- **Contenido:** superposición de todos los proyectos listados arriba, más estaciones adicionales de redes permanentes (C, C1, RI)

> Si usas AUTOLOC u otra herramienta del laboratorio, apunta `archive_path` a la ruta del proyecto específico (más liviana) o a `/store6/SDS` (completa).

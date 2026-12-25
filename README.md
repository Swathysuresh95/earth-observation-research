# Earth Observation & Geospatial Research

**Swathy Suresh | M.Sc. Remote Sensing and Geoinformatics | KIT**

Selected research in atmospheric and terrestrial water monitoring, climate resilience, and urban environmental change. These public case studies describe research questions and general scientific approaches, not unpublished findings or a release of the original project code.

## Research themes

| Case study | Technology | Application | Status |
| --- | --- | --- | --- |
| [GNSS-PWV and ENSO in Ecuador](#1-gnss-pwv-and-enso-in-ecuador) | GNSS meteorology | Atmospheric moisture and climate variability | Master's thesis, ongoing |
| [GNSS-IR soil moisture](#2-gnss-ir-soil-moisture) | GNSS interferometric reflectometry | Surface moisture monitoring | Ongoing |
| [LiDAR building change detection](#3-lidar-building-change-detection) | Multi-temporal DEM, OSM, GIS | Urban environmental change | 2026 |
| [GRACE groundwater variability](#4-grace-groundwater-variability) | Satellite gravimetry, GLDAS | Water storage and groundwater | 2025 |

---

## 1. GNSS-PWV and ENSO in Ecuador

**Research question:** Can ground-based GNSS-derived precipitable water vapour help monitor atmospheric moisture variability associated with the El Niño–Southern Oscillation in Ecuador?

**Scientific context:** GNSS observations can be used to estimate atmospheric signal delays. The wet component of the delay contains information about column-integrated atmospheric water vapour. Analysing moisture variability in relation to ENSO may improve understanding of regional hydroclimate.

**Conceptual workflow:**

GNSS observations → atmospheric moisture estimation → temporal aggregation and quality control → variability analysis → comparison with climate indicators

**Relevance:** Climate variability, atmospheric monitoring, hydroclimatology and water security (SDGs 6 and 13).

**Status:** Ongoing master's thesis. Data, code, station-level analyses and findings are not included.

## 2. GNSS-IR soil moisture

**Research question:** How can GNSS interferometric reflectometry be applied to study near-surface soil moisture variability and wetting/drying events?

**Scientific context:** Direct and reflected GNSS signals interfere, producing patterns sensitive to surface properties. Soil moisture is one factor affecting those patterns, alongside surface roughness and vegetation.

**Conceptual workflow:**

GNSS reflectometry observations → signal quality control → reflectometry parameter analysis → temporal interpretation → independent evaluation

**Relevance:** Land-surface hydrology, environmental monitoring, water resources and climate resilience.

**Status:** Ongoing research project. No site-specific estimates or unpublished results are provided.

## 3. LiDAR building change detection

**Research question:** How can multi-temporal elevation models and OpenStreetMap support identification of building changes in urban environments?

**Scientific context:** Elevation products enable comparison of surface and object heights at different observation dates. Geographic reference data and image-based vegetation information can help distinguish candidate building changes from other surface changes.

**Conceptual workflow:**

Multi-temporal elevation models → grid and alignment checks → height comparison → candidate extraction → comparison with reference mapping → quality assessment

**Technical areas:** LiDAR, DSM/DTM, raster and vector GIS, aerial imagery, OpenStreetMap and spatial validation.

**Relevance:** Urban monitoring, land-use analysis and sustainable cities (SDG 11).

**Status:** KIT research project, 2026. Project-specific thresholds, processing scripts, reference datasets and quantitative results are not publicly reproduced here.

## 4. GRACE groundwater variability

**Research question:** How can satellite gravimetry and land-surface hydrological information contribute to studying regional groundwater variability in Spain and Italy?

**Scientific context:** The GRACE and GRACE-FO satellite missions observe changes in Earth's gravity field that can be used to estimate terrestrial water storage anomalies. Separating storage components using complementary hydrological information can support groundwater analysis; spatial resolution and uncertainty are important limits.

**Conceptual workflow:**

GRACE / GRACE-FO storage anomalies → harmonised hydrological components → groundwater variability estimation → seasonal and interannual analysis → uncertainty assessment

**Technical areas:** Satellite data processing, GRACE/GRACE-FO, GLDAS, time-series analysis and hydrology.

**Relevance:** Groundwater stewardship, drought monitoring and SDG 6.

**Status:** KIT research project, 2025. Actual study outputs and original analysis code remain excluded from this public overview.

---

## Research and reproducibility principles

- Preserve data provenance, units, temporal reference and spatial reference systems.
- Document data quality, uncertainty and analytical assumptions.
- Separate observations, derived quantities and model-based estimates.
- Validate against suitable independent information wherever possible.
- Publish reproducible examples only after checking data permissions, attribution and research publication requirements.

The workflows above are conceptual summaries of established scientific approaches. They are not executable pipelines or evidence of particular study results.

## Related public work

- [AquaRoute Karlsruhe](https://github.com/Swathysuresh95/aqua-route) — mobile GIS application for water-related urban locations.
- [CO₂ visualisation prototype](https://github.com/Swathysuresh95/AR_WEB_CO2) — web-based 3D environmental data visualisation.
- [Published research on constructed wetlands](https://doi.org/10.46488/NEPT.2023.v22i01.047) — Nature Environment and Pollution Technology (2023).

[Research portfolio](https://swathy-suresh-portfolio.cabledmulberry32.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/swathy-suresh-8179b0165/)

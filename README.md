# Mirpur DOHS — Building-by-Building Livability Explorer

Interactive static web map scoring **1,387 residential buildings** in **Mirpur DOHS, Dhaka** using deterministic GIS physics + live open geospatial data.

## What You Can Explore
- **Combined Livability** with live interactive weight sliders + 1-click presets (`Balanced`, `Max Sunlight`, `Quiet Retreat`, `Green & Lake`)
- **Sunlight Only (with `1F–5F` Floor Switcher):** Watch winter midday shadows clear floor by floor across Mirpur DOHS (`pvlib` 12-month 2.5D solar raycasting at `23.84° N`)
- **Noise / Quietness Only:** Distance + acoustic building-row shielding from busy main roads (`Road 9`, `Ahmed Sofa Sarani`, eastern highway)
- **Greenery & Water Only:** 250 m line-of-sight viewshed + proximity using 10 m Sentinel-2 L2A (Dec 2026) NDVI/NDWI + OpenStreetMap parks & lakes
- **Open Airflow Potential:** Dhaka S/SE monsoon exposure + building footprint openness (1-row & corner layouts)

## Data & Honesty Caveats
- Built from **OpenStreetMap** footprints/roads + **Sentinel-2 L2A** (10 m, cloud-free Dec 2026) + **`pvlib`** solar geometry.
- **Airflow note:** Satellite footprints cannot see interior flat layouts or window placement — this measures *exterior site airflow potential* (whether 2+ sides of the building sit open to enable cross-ventilation).
- **Height note:** Where OSM lacks `building:levels`, a deterministic 6-story (`20 m`) planned residential prior is used. Local non-GIS factors (seasonal smells, safety, landlord/utilities) always require an on-site visit.

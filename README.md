# Scotland-Wind-Site-Feasibility-QGIS
# Onshore Wind Site Feasibility & Grid Constraint Mapping – Scotland

## Project Overview
This GIS project evaluates onshore wind development feasibility across Central and Southern Scotland using **QGIS**. By combining real-world UK wind resource, environmental protection, and grid infrastructure datasets, the model identifies viable, unconstrained high-wind corridors close to existing electrical substations.

## Tools & Coordinate System
* **Software:** QGIS
* **Coordinate Reference System (CRS):** British National Grid (`EPSG:27700`)

## Datasets Used
* **Wind Resource:** 100m Mean Wind Speed raster data (Global Wind Atlas)
* **Environmental Constraints:** NatureScot Sites of Special Scientific Interest (SSSI) mapped as exclusion ("no-go") zones
* **Grid Infrastructure:** SP Energy Networks (SPEN) primary substation boundary data

## Key Outcomes
* Layered wind speed rasters against environmental exclusion zones to filter out protected land.
* Cross-referenced remaining high-wind zones with SPEN substation boundaries to assess grid connection proximity.
* Exported a cartographic feasibility map (`Scotland_Wind_Site_Feasibility.pdf`) with structured legends, scale bar, and north arrow.

## Output
View the final exported map here: [`Scotland_Wind_Site_Feasibility.pdf`](./Scotland_Wind_Site_Feasibility.pdf)

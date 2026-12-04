# Pakistan Geospatial Analytics

District-scale spatial analysis of Pakistan with open data and open-source Python. Each notebook runs end to end on Kaggle with the linked datasets.

**Author:** Muhammad Saeed Akhtar, GIS & Remote Sensing Specialist · [GeoVarix Solutions](https://geovarix.com) · [Portfolio](https://saeedkhanzeerak.github.io) · [Kaggle](https://www.kaggle.com/muhammadsaeedakhtar)

## Notebooks

| Notebook | What it does | Key methods |
|---|---|---|
| [`pakistan_district_population_roads.ipynb`](pakistan_district_population_roads.ipynb) | Population density, 1998–2017 growth and major-road density for every district; flags districts where population pressure outpaces the road network | FileGDB inventory, QA/QC, Albers equal-area overlay, Spearman correlation, Folium map, GeoPackage export |
| [`kp_landcover_worldcover_2021.ipynb`](kp_landcover_worldcover_2021.ipynb) | Land-cover accounting for Khyber Pakhtunkhwa districts from a multi-GB ESA WorldCover 10 m GeoTIFF | Overview-based decimated reads, latitude-correct pixel areas, rasterised zonal statistics with `np.bincount`, choropleths |

## Data
- [Pakistan Geospatial Data (Admin, Rivers, Roads)](https://www.kaggle.com/datasets/muhammadsaeedakhtar/pakistan-geospatial-data-adminriversroads): administrative boundaries from OCHA/HDX; roads, rivers and places © OpenStreetMap contributors (ODbL)
- [Pakistan (KP) 10m Surface Cover Imagery 2021](https://www.kaggle.com/datasets/muhammadsaeedakhtar/pakistan-kp-10m-esa-imagery-2021): ESA WorldCover 2021 v200 (CC BY 4.0)
- [Pakistan Buildings Footprints](https://www.kaggle.com/datasets/muhammadsaeedakhtar/pakistan-buildings-footprints): Microsoft Global ML Building Footprints (ODbL)

## Run locally
```bash
pip install geopandas pyogrio rasterio scipy matplotlib folium mapclassify
jupyter lab
```
Put the datasets anywhere under the working folder. The notebooks find `Pakistan.gdb` and `KPCover_ESA_10M_2021.tif` automatically.

## Outputs
District indicator tables (CSV) and GeoPackages are written to the working directory for use in QGIS, ArcGIS Pro or dashboards.

## License
Code: MIT. Data remain under their original licences listed above.

*Consulting enquiries: saeed@geovarix.com*

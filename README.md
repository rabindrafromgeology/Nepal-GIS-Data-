# Nepal GIS Data – Provincial Boundaries of Nepal

**A geospatial dataset of the seven provinces of Nepal in GeoJSON format.**

[![Format](https://img.shields.io/badge/Format-GeoJSON-2E8B57)](https://geojson.org/)
[![Features](https://img.shields.io/badge/Province%20Features-7-blue)](https://github.com/rabindrafomgeology/Nepal-GIS-Data-)
[![CRS](https://img.shields.io/badge/CRS-OGC%20CRS84-orange)](https://www.ogc.org/)

## 1. Overview

**Nepal GIS Data** is a geospatial data repository containing provincial boundary information for Nepal. This repository provides a GeoJSON dataset representing the administrative boundaries of all seven provinces of Nepal.

The dataset is intended to support GIS mapping, spatial analysis, cartographic visualization, geographical research, academic projects, and other geospatial applications.

The provincial boundaries are represented as polygon geometries and are accompanied by administrative attribute information identifying each province.

This repository is maintained by **Rabindra Kunwar (MSc Geology)** as part of an effort to organize and share geospatial datasets relevant to Nepal.

## 2. Dataset Information

| Parameter | Description |
|---|---|
| Dataset name | Nepal Provincial Boundaries |
| Country | Nepal |
| Geographic coverage | Entire Nepal |
| Administrative level | Province |
| Number of provinces | 7 |
| Number of features | 7 |
| Geometry type | Polygon |
| File format | GeoJSON |
| Coordinate reference system | OGC CRS84 |
| Coordinate system | Geographic coordinate system |
| Datum | WGS 84 |
| Coordinate units | Decimal degrees |
| File encoding | UTF-8 |
| Main file | `Nepal(Provinces)_Rabindra_Kunwar.geojson` |

## 3. Administrative Coverage

The dataset contains polygon features representing the seven provinces of Nepal.

| Province ID | Province Name |
|---:|---|
| 1 | Koshi Province |
| 2 | Madhesh Province |
| 3 | Bagmati Province |
| 4 | Gandaki Province |
| 5 | Lumbini Province |
| 6 | Karnali Province |
| 7 | Sudurpashchim Province |

Each province is represented by an individual polygon feature.

## 4. Coordinate Reference System (CRS)

The dataset uses **OGC CRS84**, a geographic coordinate reference system based on the WGS 84 datum.

**CRS identification:**

`urn:ogc:def:crs:OGC:1.3:CRS84`

Important coordinate characteristics:

- Datum: WGS 84
- Coordinate type: Geographic
- Coordinate units: Decimal degrees
- Coordinate order: Longitude, Latitude (X, Y)

The dataset can be loaded directly into GIS software that supports GeoJSON and CRS84.

For projected mapping and spatial analysis, the dataset can be reprojected into an appropriate projected coordinate reference system using GIS software.

## 5. Attribute Information

Each provincial polygon contains the following attributes:

| Attribute | Description | Data type |
|---|---|---|
| OBJECTID | Unique object identifier | Integer |
| PROVINCE | Provincial identification number | Integer |
| PR_NAME | Official province name recorded in the dataset | Text |

These attributes allow users to identify, query, categorize, symbolize, and perform attribute-based analysis of provincial boundaries.

## 6. Repository Structure

The repository contains the following primary dataset:

```text
Nepal-GIS-Data-/
│
├── Nepal(Provinces)_Rabindra_Kunwar.geojson
│
└── README.md
```

Additional datasets, shapefiles, raster data, administrative boundaries, geological maps, and other Nepal-related GIS resources may be added in future updates.

## 7. How to Use the Dataset

### A. Using QGIS

1. Download the GeoJSON file from this repository.
2. Open QGIS.
3. Navigate to **Layer → Add Layer → Add Vector Layer**.
4. Browse and select the downloaded GeoJSON file.
5. Click **Add**.
6. The seven provincial polygon features will appear on the map.
7. Open the attribute table to explore provincial information.

Users can customize polygon symbology, apply categorized rendering using `PR_NAME`, label provinces, and prepare thematic maps.

### B. Using ArcGIS Pro

1. Download the GeoJSON dataset.
2. Open ArcGIS Pro.
3. Add the GeoJSON file to the map using the Add Data option.
4. Explore the provincial polygons and their attributes.
5. Apply symbology, labels, and other cartographic settings as required.

### C. Using Python

The dataset can also be accessed and processed using Python libraries such as GeoPandas.

Install the required libraries:

```bash
pip install geopandas matplotlib
```

Read the GeoJSON file:

```python
import geopandas as gpd

# Load the dataset
gdf = gpd.read_file(
    "Nepal(Provinces)_Rabindra_Kunwar.geojson"
)

# Display the first records
print(gdf.head())

# Display coordinate reference system
print(gdf.crs)

# Display feature information
print(gdf.info())

# Plot provincial boundaries
gdf.plot(
    column="PR_NAME",
    legend=True,
    edgecolor="black",
    figsize=(10, 12)
)
```

## 8. Potential Applications

The dataset can be used for various GIS and geospatial applications, including:

- **Administrative Mapping:** Preparation of provincial boundary maps and administrative reference maps.
- **Spatial Analysis:** Provincial-level spatial queries, overlay analysis, and geographical assessments.
- **Thematic Mapping:** Visualization of demographic, geological, environmental, infrastructural, and socioeconomic information.
- **Geological Research:** Integration of geological maps, mineral resource information, geological observations, and other spatial datasets with provincial boundaries.
- **Infrastructure Planning:** Regional visualization and preliminary spatial assessment of infrastructure projects.
- **Academic Research:** GIS-based research, cartographic assignments, and educational exercises.
- **Geospatial Data Management:** Integration into larger spatial databases and GIS workflows.

## 9. Data Quality and Limitations

Although the dataset contains polygon representations of all seven provinces, users should consider the following limitations:

1. The original data source and acquisition date have not been documented in the current dataset.
2. The positional accuracy and scale of the provincial boundaries have not been independently verified as part of this repository.
3. The dataset should not be treated as a legally authoritative administrative boundary reference without verification against official government sources.
4. Users conducting engineering, cadastral, infrastructure, or other high-precision spatial analyses should independently verify boundary accuracy and coordinate reference systems.
5. The dataset represents provincial boundaries only and does not provide district, municipality, ward, or local administrative boundaries.

Users are encouraged to verify the dataset against appropriate authoritative sources before undertaking critical applications.

## 10. Data Citation and Attribution

If you use this dataset in academic research, reports, GIS projects, publications, or other derivative works, please acknowledge the repository and its author.

**Suggested citation:**

Kunwar, R. (n.d.). *Nepal Provincial Boundaries: A GeoJSON Dataset*. GitHub repository, Nepal-GIS-Data-. https://github.com/rabindrafomgeology/Nepal-GIS-Data-

Please retain the author attribution when redistributing or modifying the dataset.

## 11. Author and Contact Information

**Rabindra Kunwar**  
MSc Geology

Chandragiri-13, Kathmandu, Nepal

- Email: rabindrakunwargeology@gmail.com
- Contact: 9840173984
- GitHub: [@rabindrafomgeology](https://github.com/rabindrafomgeology)

## 12. Repository

**GitHub Repository:**  
https://github.com/rabindrafromgeology/Nepal-GIS-Data-

This repository aims to serve as a resource for organizing, maintaining, and sharing geospatial datasets related to Nepal.

## 13. Future Development

Potential future additions to this repository include:

- District administrative boundaries of Nepal.
- Municipality and rural municipality boundaries.
- Ward-level administrative boundaries.
- Nepal topographic and reference datasets.
- Geological and lithological maps.
- Mineral resource and geological occurrence datasets.
- Hydrological networks and watershed boundaries.
- Transportation and infrastructure datasets.
- Elevation models and terrain datasets.
- Other thematic geospatial information relevant to Nepal.

---

**Developed and maintained by Rabindra Kunwar | MSc Geology | Kathmandu, Nepal**

*Geospatial data for research, mapping, and understanding Nepal.*

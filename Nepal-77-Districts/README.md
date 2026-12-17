All Nepal – 77 District Boundaries
A GeoJSON dataset containing polygon features for Nepal's 77 districts, with each district associated with its province.
Overview
This repository provides a district-level administrative boundary dataset for Nepal in GeoJSON format. The supplied file contains 77 district features represented as polygon geometries. Each feature includes the district name, province name, and a province/state code.

The dataset can support GIS visualization, cartographic production, educational exercises, regional reference mapping, and preliminary spatial analysis. It should be independently checked against authoritative sources before being used for legal, cadastral, engineering, or other high-precision purposes.
Dataset details
Item	Description
Dataset	Nepal – 77 Districts
Geographic coverage	Nepal
Administrative level	District
Feature count	77
Geometry type	Polygon
File format	GeoJSON
GeoJSON structure	FeatureCollection
CRS identifier in file	urn:ogc:def:crs:OGC:1.3:CRS84
Coordinate convention	Longitude, latitude (X, Y)
Datum	WGS 84
Coordinate units	Decimal degrees
Text encoding	UTF-8
Main data file	All_Nepal_77_Districts_Rabindra_Kunwar.geojson
The file identifies its coordinate reference system using the OGC CRS84 identifier. CRS84 uses longitude-first coordinate order. When using the data in GIS software, check the layer CRS and axis-order handling in the software.
Provincial distribution
The 77 district features are distributed among the seven provinces as follows, based on the PR_NAME values in the supplied file:
Province	District features
Koshi Province	14
Madhesh Province	8
Bagmati Province	13
Gandaki Province	11
Lumbini Province	12
Karnali Province	10
Sudurpashchim Province	9
Total	77
Attribute schema
Each feature contains these properties:
Field	Description	Observed value type
DISTRICT	District name	Text
PR_NAME	Province name associated with the district	Text
STATE_CODE	Province/state code recorded in the source data	Integer
Field names and values are retained as present in the supplied GeoJSON. District spellings and codes should be checked against the intended official reference if strict administrative standardization is required.
Repository contents
Nepal-GIS-Data-/
├── All_Nepal_77_Districts_Rabindra_Kunwar.geojson
└── README.md
The file name may differ if you choose to retain the original upload name.
Using the dataset
QGIS
1. Download the GeoJSON file from this repository.
2. Open QGIS.
3. Select Layer → Add Layer → Add Vector Layer.
4. Browse to the downloaded .geojson file and add it.
5. Open the attribute table to inspect DISTRICT, PR_NAME, and STATE_CODE.
6. Use categorized symbology on PR_NAME to display districts by province.
7. Label the polygons using DISTRICT if district names are required on the map.
ArcGIS Pro
1. Download the GeoJSON file.
2. Add it to a map using Add Data.
3. Inspect the layer's coordinate system and attribute table.
4. Symbolize the districts by PR_NAME or label them using DISTRICT.
5. Export or project the layer as required for your mapping workflow.
Python with GeoPandas
Install the required packages:
pip install geopandas matplotlib
Read and inspect the data:
import geopandas as gpd

file_path = "All_Nepal_77_Districts_Rabindra_Kunwar.geojson"
districts = gpd.read_file(file_path)

print(districts.head())
print("Feature count:", len(districts))
print("CRS:", districts.crs)
print(districts[["DISTRICT", "PR_NAME", "STATE_CODE"]].head())
Plot districts by province:
import matplotlib.pyplot as plt

ax = districts.plot(
    column="PR_NAME",
    legend=True,
    edgecolor="black",
    linewidth=0.35,
    figsize=(9, 11)
)
ax.set_axis_off()
ax.set_title("Districts of Nepal by Province")
plt.tight_layout()
plt.show()
Potential applications
- District-level reference and administrative maps.
- Provincial and district-level thematic mapping.
- GIS training, teaching, and academic exercises.
- Joining district-level demographic, environmental, geological, or socioeconomic tables, where identifiers and names have been reconciled.
- Preliminary regional visualization and spatial analysis.
- As a reference layer alongside other Nepal geospatial datasets.
Data quality, provenance, and limitations
The following points are important when using this dataset:
1. Source and date: The original source organization, publication date, map scale, and compilation method are not identified in the supplied file or documented here.
2. Accuracy: Positional accuracy, boundary precision, and topology have not been independently certified for this README.
3. Official use: Do not treat this dataset as a legally authoritative boundary record. Verify boundaries with the relevant Government of Nepal authority for official, cadastral, engineering, or regulatory work.
4. Attribute consistency: The dataset contains the fields listed above. Names and codes should be reconciled with the reference system used by a project before joining external tables.
5. Geometry: The supplied file contains 77 Polygon features. Users should run geometry-validity and topology checks before advanced spatial analysis.
6. Coordinate system: The file declares OGC CRS84. Reproject to a suitable projected CRS when distance, area, or engineering measurements are required; do not calculate such measurements directly in geographic degrees.
7. Coverage: This is a district-level dataset. It does not provide municipality, rural municipality, ward, cadastral parcel, or other finer-scale boundaries.
Author metadata
The GeoJSON file includes the following author information as a top-level metadata member:
- Name: Rabindra Kunwar
- Qualification: MSc Geology
- Address: Chandragiri-13, Kathmandu, Nepal
- Email: rabindrakunwargeology@gmail.com
- Contact: 9840173984
This author metadata is descriptive information and does not alter the district feature geometries or their attributes. Some GeoJSON applications may ignore additional top-level metadata members while reading the spatial features.
Suggested citation
Kunwar, R. (n.d.). All Nepal – 77 District Boundaries [GeoJSON dataset]. GitHub repository, Nepal-GIS-Data-. https://github.com/rabindrafomgeology/Nepal-GIS-Data-

Please verify the dataset's source and licensing conditions before redistribution or formal publication. No license is specified in the supplied file; therefore, this README does not assign an open-data license.
Contributing and feedback
Suggestions for improving attribute consistency, documentation, provenance, and data quality are welcome. Any proposed boundary corrections should be accompanied by a verifiable authoritative source and an explanation of the changes.
Contact
Rabindra Kunwar
MSc Geology
Chandragiri-13, Kathmandu, Nepal
- Email: rabindrakunwargeology@gmail.com
- Contact: 9840173984
- GitHub: @rabindrafromgeology
Prepared and maintained by Rabindra Kunwar. Geospatial data for mapping, research, and understanding Nepal

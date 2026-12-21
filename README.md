# microsoft-fabric-earthquake-pipeline
End-to-end earthquake data engineering project using Microsoft Fabric, PySpark, Data Factory and Power BI.
# Earthquake Data Engineering Pipeline with Microsoft Fabric

## Project Overview

This project demonstrates an end-to-end data engineering and analytics workflow built with **Microsoft Fabric**.

The pipeline ingests earthquake event data from the **USGS Earthquake Catalog API**, processes it through the Medallion Architecture (Bronze, Silver, and Gold layers), and prepares analytical datasets for visualization in Power BI.

The project was completed as a hands-on learning implementation to gain practical experience with Microsoft Fabric's Data Engineering, Data Factory, Lakehouse, and Power BI capabilities.

## Architecture

The project follows the Medallion Architecture:

**USGS Earthquake API → Bronze → Silver → Gold → Power BI**

### 1. Bronze Layer – Data Ingestion
- Retrieves earthquake event data from the USGS API.
- Uses Python Requests to fetch API responses.
- Stores raw earthquake data in the Lakehouse for further processing.

### 2. Silver Layer – Data Transformation
- Reads raw JSON data from the Bronze layer.
- Extracts relevant earthquake attributes.
- Cleans and transforms the data into structured records.
- Stores processed data using Delta tables.

### 3. Gold Layer – Data Enrichment
- Enriches the processed earthquake dataset.
- Uses reverse geocoding to obtain geographical information.
- Creates additional analytical attributes and earthquake significance classifications.
- Prepares business-ready data for reporting.

### 4. Analytics & Orchestration
- Creates a Power BI report using the processed dataset.
- Uses the Lakehouse SQL Analytics Endpoint and semantic model for data exploration and reporting.
- Orchestrates notebook execution through Microsoft Fabric Data Factory.

## Technologies & Tools

- Microsoft Fabric
- Python
- PySpark
- Apache Spark
- Lakehouse
- Delta Lake
- Data Factory
- Power BI
- SQL Analytics Endpoint
- USGS Earthquake Catalog API
- reverse_geocoder

## Repository Structure

```text
├── notebooks/
│   ├── 01_bronze_layer.ipynb
│   ├── 02_silver_layer.ipynb
│   └── 03_gold_layer.ipynb
│
├── docs/
│   └── images/
│
├── README.md
├── LICENSE
└── .gitignore
```

## Data Source

The project uses publicly available earthquake event data from the United States Geological Survey (USGS).

- [USGS Earthquake Catalog API](https://earthquake.usgs.gov/fdsnws/event/1/)

## Learning Objectives

Through this project, I gained hands-on experience with:

- Building an end-to-end data engineering pipeline.
- Working with REST APIs and JSON data.
- Applying the Medallion Architecture.
- Processing and transforming data with PySpark.
- Working with Microsoft Fabric Lakehouse and Delta tables.
- Enriching datasets using geographical information.
- Building analytical reports with Power BI.
- Automating data workflows with Fabric Data Factory.

## Project Screenshots

Screenshots of the Lakehouse, data processing notebooks, Power BI report, and Data Factory pipeline will be included here.


<img width="1822" height="1005" alt="Screenshot 2026-12-22 at 00-45-42 Earthquake_Project - Workspace — Fabric" src="https://github.com/user-attachments/assets/b270a548-9488-4d43-951a-29af76a7ddfc" />


<img width="1813" height="1005" alt="Screenshot-2026-12-22-at-01-01-24-Earthquake-Data-Pipeline-Pipeline-—-Fabric" src="https://github.com/user-attachments/assets/8284cda7-1444-430c-adb8-b7a7f534439f" />


<img width="1595" height="892" alt="Screenshot 2026-12-22 at 01-07-20 Worldwide Earthquake Events - Report — Fabric" src="https://github.com/user-attachments/assets/253b761f-1975-43ee-8c11-5daeb0a4908f" />


## Acknowledgements

This project was developed as a hands-on learning implementation based on the tutorial by **Pathfinder Analytics**.

Original tutorial:
[End to End Data Project with Microsoft Fabric](https://www.youtube.com/watch?v=Av44Nrhl05s)

Original reference repository:
[Malvik Vaghadia – Earthquake Data Engineering Project](https://github.com/malvik01/Earthquake-Data-Engineering-Project-with-Microsoft-Fabric)

The original repository is licensed under the MIT License. Its applicable copyright and license notices must be retained when redistributing copied or adapted portions.

---

**Project Status:** Completed

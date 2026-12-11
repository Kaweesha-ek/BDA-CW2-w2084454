# BDA-CW2-w2084454

Big Data Analytics Coursework 2 – GlobalMart Omnichannel Intelligence Platform – EVEN Track: Warehouse IoT and Multi-Source Operations.

## 1. Student Information

- Module: 6DATA006W.1 – Big Data Analytics
- Student ID: w2084454
- Terminal Digit (D0): 4
- Allocated Track: EVEN – Warehouse IoT and Multi-Source Operations

## 2. Dataset Information

| Attribute | Details |
|---|---|
| Dataset Name | Warehouse IoT Multi-Source Operations Data |
| Publisher | colabsss |
| Source | Kaggle |
| Date Accessed | 11 December 2026 |
| Original Filename | warehouse_iot_dataset.csv |
| Expected Data Records | 2,500 |
| Number of Columns | 18 |
| Licence | CC0: Public Domain |
| Local File Path | data/raw/warehouse_iot_dataset.csv |

Dataset URL: https://www.kaggle.com/datasets/colabsss/warehouse-iot-multi-source-operations-data

The dataset contains warehouse inventory, environmental sensor, order fulfilment and logistics information. The original CSV file is retained without modification in the `data/raw/` directory.

## 3. Original Dataset Schema

| Column | Description |
|---|---|
| Timestamp | Date and time of the warehouse event |
| Warehouse_ID | Warehouse identifier |
| Section_ID | Warehouse section identifier |
| Shelf_ID | Smart shelf identifier |
| Product_ID | Product identifier |
| RFID_Tag_ID | RFID tracking identifier |
| Current_Stock_Level | Current stock quantity |
| Stock_Capacity | Maximum shelf capacity |
| Temperature_C | Temperature in degrees Celsius |
| Humidity_% | Relative humidity percentage |
| Order_ID | Order identifier |
| Order_Quantity | Number of product units ordered |
| Order_Fulfillment_Time_sec | Order fulfilment duration in seconds |
| Picking_Route_ID | Picking route identifier |
| Agent_ID | Worker or autonomous agent identifier |
| Transport_Delay_sec | Transport delay in seconds |
| Actual_Demand | Actual quantity required or consumed |
| Target | Binary inventory status |

### Target Label

According to the dataset publisher:

- 0 – Stable stock
- 1 – Stock at risk

The original target label will be retained for the machine learning classification task.

## 4. Dataset Download and Preparation

1. Visit the Kaggle dataset URL provided above.
2. Download the original dataset.
3. Extract the downloaded archive if necessary.
4. Place `warehouse_iot_dataset.csv` inside the `data/raw/` directory.
5. Retain the original filename, column names and data values without modification.

The initial inspection identified 2,501 file lines, including the header, which is consistent with the published count of 2,500 records. The exact record count and data quality will be verified during PySpark ingestion.

## 5. Project Structure

- `data/raw/` – Original dataset
- `phase1_lakehouse/` – Lakehouse architecture and batch processing
- `phase2_streaming/` – Real-time streaming and serverless processing
- `phase3_serving/` – Operational serving, analytics and dashboard
- `phase4_mlops/` – Machine learning, generative AI and evaluation
- `.github/workflows/` – GitHub Actions workflows

## 6. Implementation Status

The project is currently under development. Transformation rules, derived-field provenance, environment setup instructions and the demonstration video link will be documented as the implementation progresses.
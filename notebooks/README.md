SPARK STREAMING HOMEWORK – AZURE / PYSPARK

Overview
Real-time ingestion and transformation of hotel + weather data using Apache Spark Structured Streaming on Azure Databricks. Pipeline follows the Medallion architecture (Bronze → Silver → Gold) with AES encryption/decryption of PII fields.

Architecture
Bronze: Auto Loader ingests Parquet files from ADLS → bronze.hotel_weather_raw.
Silver: Streaming transformations, decrypt/clean/dedup → silver.hotel_weather_processed.
Gold: Streaming aggregations (daily city metrics) → gold.hotel_weather_metrics.
Visualizations: Batch notebook (05_gold_visualizations) uses Matplotlib.

Repository Layout
00_utils_encryption Encryption/decryption helper
01_create_metadata Schema creation
02_load_bronze_data ADLS → Bronze (Streaming)
03_bronze_to_silver Bronze → Silver (Streaming)
04_silver_to_gold Silver → Gold (Streaming)
05_gold_visualizations Batch visualizations (Top 5 cities)
README.md Project documentation

Prerequisites
Azure Databricks workspace (DBR 13.x+)
ADLS Gen2 container with hotel & weather files (2016 / 2017)
PySpark runtime
Optional: Azure Key Vault + Databricks secret scopes for secure key storage

Pipeline Execution
Run 01_create_metadata.
Start 02_load_bronze_data (leave running).
Start 03_bronze_to_silver (leave running).
Start 04_silver_to_gold (leave running).
Upload 2016/ folder and observe data flow through Bronze → Silver → Gold.
Upload 2017/ folder without restarting streams to verify auto-ingestion.
Run 05_gold_visualizations (batch) to render Matplotlib charts for top 5 cities.
Monitoring
UI: Cluster → Streaming tab for active streams.
Notebook: display(spark.streams.active) or spark.sql("DESCRIBE HISTORY <table>").

Dashboards & Visualizations
When 2016 Data Loaded

Bronze snapshot: 

![alt text](<docs/Screenshot 2025-11-11 163918.png>)

Silver snapshot: 

![alt text](<docs/Screenshot 2025-11-11 163918-1.png>)

Gold snapshot: 

![alt text](<docs/Screenshot 2025-11-11 172119.png>)

Dashboard screenshot: Top 5 City Charts (Matplotlib)

![alt text](<docs/Screenshot 2025-11-11 172250.png>)

![alt text](<docs/Screenshot 2025-11-11 172336.png>)

![alt text](<docs/Screenshot 2025-11-11 172348.png>)

![alt text](<docs/Screenshot 2025-11-11 172357.png>)

![alt text](<docs/Screenshot 2025-11-11 172410.png>)

When 2017 Data Loaded

Bronze snapshot: 

![alt text](docs/image.png)

Silver snapshot: 

![alt text](<docs/Screenshot 2025-11-11 173838.png>)

Gold snapshot: 

![alt text](docs/image-1.png)

Dashboard screenshot: Top 5 City Charts (Matplotlib)

![alt text](<docs/Screenshot 2025-11-11 173235.png>)

![alt text](<docs/Screenshot 2025-11-11 173245.png>)

![alt text](<docs/Screenshot 2025-11-11 173256.png>)

![alt text](<docs/Screenshot 2025-11-11 173306.png>)

![alt text](<docs/Screenshot 2025-11-11 173316.png>)



Security Notes
Current helper uses AES/ECB (compatibility). Replace with AES/GCM + secret scopes for production use.
Do not commit hard-coded secrets; rotate keys via Key Vault/secret scopes.

Troubleshooting
Ensure Bronze stream is active before starting Silver/Gold.
Drop checkpoints and Delta tables when changing encryption modes.
Use spark.sql("SELECT COUNT(*) ...") to validate table growth during streaming.

Insert your actual screenshots in the docs/ folder (or another location) and update the paths accordingly.


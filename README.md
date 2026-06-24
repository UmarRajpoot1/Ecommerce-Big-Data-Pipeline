# Real-Time E-Commerce Big Data Pipeline & Predictive Analytics Engine

Engineered an end-to-end big data pipeline capable of handling large-scale e-commerce event streams, processing data using distributed computing, and applying real-time machine learning models for predictive behavior insights.

## 🛠️ Tech Stack
* **Languages:** Python
* **Data Processing & Streaming:** PySpark, Apache Spark, Spark Structured Streaming, Spark SQL
* **Ingestion & Containerization:** Apache Kafka, Docker
* **Environment & Visualization:** Google Colab, Matplotlib

## 📊 Key Architecture & Contributions
* [cite_start]**Data Ingestion & Streaming (Apache Kafka):** Deployed Kafka via Docker to ingest and stream massive e-commerce interaction datasets as JSON messages at a controlled rate of 100 events/sec to simulate a live production platform[cite: 46, 66].
* [cite_start]**Stream & Batch Processing (PySpark):** Built a scalable processing engine using Spark Structured Streaming with 5-second micro-batch triggers to parse, clean, and enrich incoming real-time traffic[cite: 48, 138, 139]. 
* [cite_start]**Large-Scale Data Engineering:** Cleansed and processed an initial Kaggle dataset of 42.4 million records using Spark SQL and `dropDuplicates`, handling missing values and engineering key time-based and user-level aggregated metrics[cite: 20, 76, 80, 87].
* [cite_start]**Distributed Machine Learning (Spark MLlib):** Trained and evaluated multiple classification models on the historical batch data[cite: 51, 119]. [cite_start]Successfully deployed a Gradient Boosted Trees (GBT) model that achieved **99.13% accuracy** and an **AUC of 0.9881** to classify real-time user behavior[cite: 133].

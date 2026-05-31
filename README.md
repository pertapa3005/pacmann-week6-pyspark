# 🚀 Week 6 - Building Data Pipeline with Python and PySpark

## 📌 Project Overview

This project was developed as part of the **Pacmann AI Job Preparation Program - Week 6**.

The objective of this project is to build an **ETL (Extract, Transform, Load) Data Pipeline** using **PySpark** to integrate banking data from multiple sources into a PostgreSQL Data Warehouse.

The source data consists of:

* PostgreSQL Source Database
* CSV Transaction Dataset (`new_bank_transaction.csv`)

The processed data is transformed according to the provided Source-to-Target Mapping and loaded into the Data Warehouse for analytics purposes.

---

## 🏗️ Architecture

```text
                    +-------------------+
                    | Source Database   |
                    | PostgreSQL        |
                    +---------+---------+
                              |
                              |
                              v
                     +----------------+
                     |     PySpark    |
                     | ETL Pipeline   |
                     +----------------+
                              ^
                              |
                              |
                    +---------+---------+
                    | CSV Transaction   |
                    | Dataset           |
                    +---------+---------+
                              |
                              v
                  +----------------------+
                  | PostgreSQL Warehouse |
                  +----------------------+
```

---

## 📂 Data Sources

### Source Database

Tables:

* education_status
* marital_status
* marketing_campaign_deposit

### CSV Dataset

File:

```text
new_bank_transaction.csv
```

Contains:

* Customer Information
* Account Balance
* Transaction History

---

## 🔄 ETL Process

### Extract

* Read source data from PostgreSQL
* Read transaction data from CSV

### Transform

#### Marketing Campaign

* Remove `$` from balance
* Convert balance to integer
* Create `duration_in_year`
* Rename columns based on mapping

#### Customers

* Rename fields
* Convert gender:

  * M → Male
  * F → Female
  * Other → Other
* Convert birth date

#### Transactions

* Rename columns
* Convert transaction amount to numeric
* Convert transaction date

### Load

Load transformed data into PostgreSQL Data Warehouse:

* customers
* transactions
* education_status
* marital_status
* marketing_campaign_deposit

---

## 📊 Validation Result

| Table                      |   Records |
| -------------------------- | --------: |
| customers                  | 1,048,567 |
| transactions               | 1,048,567 |
| marketing_campaign_deposit |    45,211 |
| education_status           |         4 |
| marital_status             |         3 |

---

## 🛠️ Technologies Used

* Python
* PySpark
* PostgreSQL
* Docker
* Jupyter Notebook
* GitHub

---

## ▶️ How To Run

### Clone Repository

```bash
git clone https://github.com/pertapa3005/pacmann-week6-pyspark.git
cd pacmann-week6-pyspark
```

### Start Containers

```bash
docker compose up -d
```

### Run ETL Pipeline

```bash
docker exec -it pyspark_container bash

spark-submit main.py
```

---

## 📷 Documentation

Project documentation and screenshots are available in:

```text
Week 6 - JPP - Building Data Pipeline with Python and Pyspark - Pacmann-with Screenshot.docx
```

---

## 👨‍💻 Author

Yogga Pratama

Pacmann AI - Job Preparation Program

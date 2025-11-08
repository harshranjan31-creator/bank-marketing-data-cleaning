# 🧹 Bank Marketing Campaign — Data Cleaning & Structuring Project

## 📋 Overview
This project focuses on cleaning, tidying, and reformatting the **Bank Marketing Campaign dataset** to prepare it for **PostgreSQL ingestion**.  
The goal was to split one raw dataset (`bank_marketing.csv`) into **three structured, analysis-ready CSVs**:
- `client.csv`
- `campaign.csv`
- `economics.csv`

---

## 🎯 Objectives
- Clean inconsistent and missing data  
- Convert text fields (e.g., “yes”/“no”, “success”/“failure”) into Boolean values  
- Create a formatted `last_contact_date` column  
- Normalize and separate data into relational subsets  
- Save cleaned data as CSVs for database storage  

---

## 🧩 Dataset Breakdown

### 🧍‍♂️ `client.csv`
| Column | Data Type | Description |
|:--------|:-----------|:------------|
| client_id | integer | Unique client ID |
| age | integer | Client's age |
| job | object | Client's job type (`.` → `_`) |
| marital | object | Marital status |
| education | object | Education level (`.` → `_`, `unknown` → NaN) |
| credit_default | bool | Credit in default (`yes` → True) |
| mortgage | bool | Existing housing loan (`yes` → True) |

---

### 📞 `campaign.csv`
| Column | Data Type | Description |
|:--------|:-----------|:------------|
| client_id | integer | Client ID |
| number_contacts | integer | Contact attempts in current campaign |
| contact_duration | integer | Duration of last contact (seconds) |
| previous_campaign_contacts | integer | Contact attempts in previous campaign |
| previous_outcome | bool | Outcome of previous campaign (`success` → True) |
| campaign_outcome | bool | Outcome of current campaign (`yes` → True) |
| last_contact_date | datetime | Combined day + month + 2022 formatted as YYYY-MM-DD |

---

### 💶 `economics.csv`
| Column | Data Type | Description |
|:--------|:-----------|:------------|
| client_id | integer | Client ID |
| cons_price_idx | float | Consumer Price Index |
| euribor_three_months | float | 3-Month Euribor rate |

---

## ⚙️ Tools & Technologies
- **Python 3.10+**
- **Pandas**
- **NumPy**
- **Datalabs Notebook**

---

## 🧠 Cleaning Workflow
> Even without a notebook file, here’s the workflow implemented step-by-step.

1️⃣ **Load the dataset**
```python
import pandas as pd
import numpy as np
df = pd.read_csv("bank_marketing.csv")

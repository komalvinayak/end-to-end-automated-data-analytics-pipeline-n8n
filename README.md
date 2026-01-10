
# End-to-End Automated Sales Data Analytics Pipeline (n8n)

This repository contains an **end-to-end automated sales data analytics pipeline** built using **n8n**, which takes sales data **from Google Sheets to automated email-ready business reports**.

The pipeline automatically handles data ingestion, cleaning, KPI calculation, visualization, report generation, and email delivery with **no manual intervention**.

---

## Project Overview

In many organizations, sales reporting involves repetitive manual steps such as pulling data, cleaning it, calculating metrics, creating charts, and sharing reports via email.

This project demonstrates how the **entire analytics workflow can be automated** using **n8n**, ensuring that whenever sales data is updated in Google Sheets, a complete analytics report is generated and delivered automatically.

---

## End-to-End Workflow

**Data Flow:**

1. Google Sheets (Sales Data Source)
2. Google Sheets Trigger in n8n
3. Data Cleaning and Preparation
4. KPI and Metrics Calculation
5. Visualization Generation
6. HTML Report Creation
7. Automated Email Delivery

---
![n8n Workflow](workflows/Sales-Data-Analysis-Workflow-n8n.png)


## Workflow Steps Explained

### 1. Google Sheets Trigger

* The workflow is triggered whenever data is updated in the Google Sheets file.
* This ensures reports are always generated using the latest data.

### 2. Data Cleaning

* Raw sales data is cleaned and standardized.
* Handles formatting issues, missing values, and data consistency.

### 3. KPIs and Metrics Calculation

The workflow calculates key business metrics such as:

* Total Revenue
* Total Quantity Sold
* Average Order Value
* Top Product Category
* Revenue by Product Category
* Revenue by Sales Channel
* Orders by Payment Method

### 4. Visualization

* Charts are generated programmatically within the workflow.
* Visualizations include bar charts and pie charts for business insights.

### 5. Report Generation

* A structured HTML sales analytics report is created.
* The report includes KPIs, charts, and summary insights.
* A link to the source Google Sheet is included for reference.

### 6. Automated Email Delivery

* The final report is sent automatically via email using n8n.
* Stakeholders receive the report instantly after data updates.

---

## Sample Report Output

The automated email report includes:

* Key Performance Indicators (KPIs)
* Revenue by Product Category chart
* Orders by Payment Method chart
* Revenue by Sales Channel chart
* Link to complete source sales data
* Confirmation that the report was generated automatically using n8n

---

## Tools and Technologies Used

* **n8n** – Workflow automation
* **Google Sheets** – Sales data source
* **JavaScript (n8n Function nodes)** – Data cleaning and KPI logic
* **HTML & CSS** – Report formatting
* **Email (Gmail via n8n)** – Report delivery

---

## Business Value

* Eliminates manual reporting effort
* Ensures consistent and repeatable analytics
* Reduces reporting turnaround time
* Improves data accuracy
* Enables faster decision-making
* Easily scalable for larger datasets

---

## Skills Demonstrated

* End-to-end data analytics pipeline design
![Report Screenshot](Report/img1.png)
* Data cleaning and preparation
* KPI design and calculation
* Workflow automation using n8n
* Automated reporting systems
* Business-focused analytics delivery

![Report Screenshot](Report/img2.png)
![Report Screenshot](Report/img3.png)
![Report Screenshot](Report/img4.png)
---

## Repository Structure

```text
.
├── workflows/
│   └── n8n_sales_analytics_workflow.json
├── reports/
│   └── sample_sales_report.html
├── data/
│   └── sample_sales_data.csv
├── screenshots/
│   └── workflow_and_report_images.png
├── README.md
```

---

## How to Run This Project

1. Set up **n8n** locally or use **n8n Cloud**
2. Import the workflow JSON file from the `workflows` folder
3. Connect your Google Sheets credentials in n8n
4. Update the sales data in Google Sheets
5. The workflow will trigger automatically
6. Receive the sales analytics report via email

---

## Future Enhancements

* Add scheduled daily or weekly reporting
* Store historical reports in a database
* Add trend analysis and forecasting
* Integrate dashboards
* Improve error handling and logging

---

## Key Learning

> The real value of analytics lies in **turning data into decisions automatically**, not just creating dashboards.

---

## Author

Built as a hands-on analytics automation project using **n8n**, focused on real-world business reporting workflows.

---

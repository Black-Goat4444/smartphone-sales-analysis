# 📱 Smartphone Sales & Inventory Optimization Analysis

![Status](https://shields.io)
![Tools](https://shields.io)
![Methodology](https://shields.io)

A data analytics project focused on evaluating customer purchasing trends and storage capacity preferences for a retail smartphone store to improve monthly inventory planning.

---

## 🔗 Demo Link
* **GitHub Repository:** [https://github.com](https://github.com)
* **Presentation Slides / Dashboard:** *Available upon request (or upload your `.xlsx` / `.pptx` file directly to this repository)*

---

## 📑 Table of Contents
* [Business Understanding](#business-understanding)
* [Data Understanding](#data-understanding)
* [Screenshots of Visualizations/Results](#screenshots-of-visualizationsresults)
* [Technologies](#technologies)
* [Setup](#setup)
* [Approach](#approach)
* [Status](#status)
* [Credits](#credits)

---

## 💼 Business Understanding
Retail smartphone stores often face challenges balancing stock levels—risking overstocking less popular variants while running out of high-demand models. 

**Core Business Question:**
> *"Which smartphone model and storage capacity (128GB, 256GB, or 512GB) do customers buy the most?"*

Answering this question enables store management to make data-driven purchasing decisions, reduce holding costs, and maximize monthly revenue.

---

## 📊 Data Understanding
The analysis uses **6 months of historical Point of Sale (POS) transaction records** extracted from the store's sales system. 

**Key Dataset Attributes:**
* `Transaction_ID`: Unique receipt identifier
* `Date`: Date of purchase
* `Brand & Model`: Smartphone manufacturer and specific model name
* `Storage_Capacity`: Device memory size (`128GB`, `256GB`, `512GB`)
* `Quantity`: Number of units sold per transaction
* `Order_Status`: Transaction state (`Completed` vs. `Returned`)

---

## 📈 Screenshots of Visualizations/Results
*(Tip: Drag and drop your Excel chart image here when editing this file on GitHub to display it automatically!)*

### Key Findings:
| Storage Capacity | Share of Total Sales | Inventory Recommendation |
| :--- | :---: | :--- |
| **256GB** | **60%** | **Increase Order Volume** (Primary driver of sales) |
| **128GB** | **25%** | **Reduce Order Volume** (Moderate demand) |
| **512GB** | **15%** | **Maintain Minimal Stock** (Niche high-end buyers) |

* **Actionable Insight:** Because **256GB models account for 60%** of total unit sales, the store should allocate the majority of next month's import budget toward 256GB variants.

---

## 🛠️ Technologies
* **Microsoft Excel:** Data cleaning, standardization, Pivot Tables, and visual chart generation.
* **GitHub:** Project documentation, version control, and portfolio hosting.

---

## ⚙️ Setup
To explore or replicate this project locally:
1. Clone this repository or download the project files as a ZIP:
   ```bash
   git clone https://github.com

# 📊 Power BI Data Analytics & Visualization Report

## 👤 Author & Course Details
* **Name:** Makwana Jyoti
* **Branch:** RW4
* **Subject:** Power BI

---

## 📋 Project Overview
This repository contains a **Power BI (`.pbix`)** business intelligence report designed to transform raw datasets into interactive, executive-ready visual insights. Based on the internal package structure of the report archive, this dashboard utilizes a multi-page layout styled with a modern dark theme and custom branding elements.

---

## 🖼️ Dashboard Screenshots
> **Note:** Make sure your screenshot filenames inside the `Output images/` folder match the names below (`dashboard_page1.png` and `dashboard_page2.png`) so they render properly on GitHub.

### Page 1 — Primary Analytical Dashboard
![Page 1 - Primary Analytical Dashboard](./Output%20images/dashboard_page1.png)

### Page 2 — Secondary Analytical View
![Page 2 - Secondary Analytical View](./Output%20images/dashboard_page2.png)

---

## 🏗️ Report Architecture & Structure
An inspection of the `.pbix` file structure reveals the following core components:

* **Pages & Visual Layout (`Report/definition/pages/`):**
  * **Page 1 (`a12902ab08d26971ff97`):** Primary analytical dashboard featuring **9 distinct data visuals** (including KPI cards, charts, slicers, and tables) for comprehensive metric tracking.
  * **Page 2 (`1f256327716388cb070f`):** Secondary view containing **1 focused visual** (`8f89793ff50a8b3a8d7e`) for supplemental or drill-through analysis.
* **Custom Branding & Media (`Report/StaticResources/RegisteredResources/`):**
  * Includes an embedded custom logo asset (`logo5212299146359526.png`) integrated directly into the report layout.
* **Theming & UI Styling (`Report/StaticResources/SharedResources/`):**
  * Built utilizing the **Fluent 2** base theme (`Fluent2-CY26SU09.json`) paired with Power BI's built-in **Dark Theme** (`ReportThemeDark.json`) for high contrast and visual clarity.
* **Data Model (`DataModel` & `DiagramLayout`):**
  * Encapsulates the underlying relational schema, table relationships, and calculated DAX measures powering all 10 report visuals.
* **Metadata & Security (`Metadata`, `Settings`, `SecurityBindings`):**
  * Manages report configurations, version tracking (`version.json`), and data security bindings.

---

## 📁 Repository Folder Structure
To keep the project organized, files are structured as follows:

```text
Project - 1/
├── Dataset/               # Raw data files (CSV / Excel)
├── Logo-image/            # Branding assets used in the dashboard
├── Output images/         # Screenshots of the final Power BI report pages
│   ├── dashboard_page1.png
│   └── dashboard_page2.png
├── README.md              # Project documentation
└── Finalpro_2.pbix        # Main Power BI Desktop report file
```

---

## 🛠️ Tools & Technologies Used
* **Microsoft Power BI Desktop:** Data modeling, DAX calculations, and interactive dashboard design.
* **Power Query (M):** Data extraction, cleaning, and transformation (ETL).
* **JSON Themes & Custom Assets:** Fluent 2 Dark UI styling and embedded PNG branding.

---

## 🚀 How to View & Use the Report
1. **Prerequisites:** Ensure you have [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed on your Windows machine.
2. **Download:** Clone this repository or download the `.pbix` file directly.
3. **Open:** Double-click `Finalpro_2.pbix` to launch it in Power BI Desktop.
4. **Interact:** Use the on-screen slicers and cross-filtering visuals across both report pages to explore the underlying insights.
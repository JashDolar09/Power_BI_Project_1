# 📊 Power BI Project 1 – Sales Performance Dashboard

### Power BI, Data Analysis & Interactive Dashboard Reporting

> A practical Power BI project created to analyse Superstore sales data, explore business performance, compare sales and profit across categories and regions, and present key business insights through an interactive dashboard.

---

## 👨‍💻 Author

**Jash Dolar**

---

## 🎥 Project Explanation Video

A project explanation video will be added after the dashboard walkthrough is recorded. It will demonstrate the data preparation process, Power Query transformations, report visuals, filters, and final dashboard.

**Video Link:** https://drive.google.com/drive/folders/1WcI6g5x-E_fLQ_ZQMBBh0lc9rPE6C530?usp=sharing

---

## 👨‍💻 Project Overview

This project was created as part of the Power BI assignment to practise **data cleaning, transformation, data visualisation, and interactive dashboard development** using Microsoft Power BI Desktop.

The project uses the Sample Superstore sales dataset, which contains approximately **9,994 sales records**.

The dataset includes the following fields:

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Segment
- Country
- City
- State
- Postal Code
- Region
- Product ID
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

The project covers the following Power BI concepts:

- 📂 Data Import – connect Power BI Desktop to a CSV dataset.
- 🔄 Power Query – explore queries, data preview, and applied steps.
- 🧹 Data Cleaning – rename columns, remove unnecessary columns, handle null values, and filter records.
- 🔢 Data Types – assign appropriate date, decimal, and whole-number data types.
- ✂️ Split Columns – split Order ID using the hyphen delimiter.
- 📊 KPI Cards – display Total Sales, Total Profit, Total Quantity, and Average Discount.
- 📈 Bar Charts – compare Sales by Category and Profit by Region.
- 🎛️ Slicers – filter report data using Region and Category.
- 🔍 Filters – apply Ship Mode page filters and a Top 5 Sub-Categories visual filter.
- 🎨 Dashboard Formatting – apply colours, titles, labels, and page formatting.
- 📋 Table Visualisation – display order-level information on a separate report page.
- 🔗 Visual Interactions – configure cross-filtering between report visuals.

---

## 📋 Project Information

| Item | Details |
|---|---|
| **Project Name** | Power BI Project 1 – Sales Performance Dashboard |
| **Software** | Microsoft Power BI Desktop |
| **File Format** | `.pbix` |
| **Dataset Format** | `.csv` |
| **Dataset** | Sample Superstore |
| **Dataset Size** | Approximately 9,994 records |
| **Project Type** | Sales Data Analysis & Dashboard Reporting |
| **Data Preparation Tool** | Power Query Editor |
| **Visualisation Tool** | Power BI Desktop |
| **Repository** | GitHub |

---

## 📚 Report Pages

### 📊 1. Sales Performance Dashboard

The **Sales Performance Dashboard** presents the main sales and profit performance indicators in one place.

**KPI Cards:**

1. Total Sales – displays the sum of sales.
2. Total Profit – displays the sum of profit.
3. Total Quantity – displays the sum of quantity.
4. Average Discount – displays the average discount.

**Charts:**

1. Sales by Category – compares sales across product categories.
2. Profit by Region – compares profit across geographical regions.

**Slicers:**

- Region – filter the report by geographical region.
- Category – filter the report by product category.

**Filters:**

- Ship Mode – Standard Class and Second Class.
- Top 5 Sub-Categories – identify the highest-sales sub-categories using a Top N visual filter.

### 📋 2. Order Details

The **Order Details** page provides a tabular view of sales and order information.

**Table columns include:**

- Order Date
- Order ID
- Customer Name
- Segment
- Region
- Category
- Sub Category
- Sales
- Profit

The table makes it easier to review individual order records and compare customer, category, and sales information.

---

## 🔄 Power Query – Data Preparation & Transformation

Power Query Editor was used to prepare the original dataset before loading it into Power BI Desktop.

**Tasks performed:**

1. Import the Sample Superstore CSV dataset.
2. Explore the Queries Pane, Data Preview, and Applied Steps.
3. Enable Column Quality, Column Distribution, and Column Profile.
4. Rename at least three columns for improved readability.
5. Set Order Date to Date data type.
6. Set Sales, Discount, and Profit to Decimal Number.
7. Set Quantity to Whole Number.
8. Remove null values from Sales and Profit, if present.
9. Filter Segment to retain Consumer and Corporate records.
10. Split Order ID using the hyphen (`-`) delimiter.
11. Remove unnecessary columns such as Row ID, Country, and Postal Code.
12. Apply the transformations using Close & Apply.

---

## 🎨 Dashboard Design & Formatting

The report uses a clean layout with consistent formatting to improve readability.

**Colour Palette:**

| Element | Colour | Hex Code |
|---|---|---|
| Primary Red | Red | `#CC0000` |
| Secondary Colour | Charcoal | `#4A4A4A` |
| Page Background | Light Grey | `#F5F5F5` |

**Formatting tasks:**

- Set report page size to 16:9 (1280 × 720).
- Apply a light-grey page background.
- Format KPI values using 28-point bold text.
- Add chart titles and data labels.
- Sort chart values in descending order.
- Remove unnecessary vertical gridlines.
- Use a built-in Power BI theme.
- Configure visual interactions between report elements.

---

## 🔧 Power BI Concepts Practiced

### 📂 Data Import & Power Query

- Import CSV files into Power BI Desktop.
- Understand the Queries Pane and Data Preview.
- Explore Applied Steps and the formula bar.
- Use Power Query for data cleaning and transformation.

### 🔢 Data Types & Data Cleaning

- Date – handle order dates.
- Decimal Number – manage Sales, Profit, and Discount.
- Whole Number – manage Quantity.
- Remove unnecessary columns.
- Filter records using conditions.
- Split columns using delimiters.

### 📊 KPI Cards & Aggregations

- SUM – calculate Total Sales.
- SUM – calculate Total Profit.
- SUM – calculate Total Quantity.
- AVERAGE – calculate Average Discount.

### 📈 Data Visualisation

- Clustered Bar Chart – compare sales by category.
- Clustered Bar Chart – compare profit by region.
- Card Visual – display key performance indicators.
- Table Visual – present order-level information.

### 🎛️ Filters & Interactions

- Slicers – filter data by Region and Category.
- Page Filters – filter Ship Mode.
- Top N Filters – identify top-performing sub-categories.
- Edit Interactions – configure cross-filtering between visuals.

### 🎨 Report Design

- Format visual titles and data labels.
- Apply consistent colours.
- Set page size and background.
- Use a built-in theme.
- Arrange report visuals for readability.

---

## 📁 Project Files

The project folder contains the Power BI report and the original dataset used for analysis.

- **Power_BI_Project_01.pbix** – Power BI report containing the dashboard and report pages.
- **Sample - Superstore.csv** – original sales dataset used for the project.
- **Screenshots** – visual references of the completed project.
- **Video** – project explanation and walkthrough recording.
- **README.md** – project documentation.

---

## 📸 Output Screenshots

Screenshots of the completed Power BI report will be included in the `ScreenShoot` folder.

**Suggested screenshots:**

1. Power Query Editor showing the transformed dataset.
2. Power Query Applied Steps.
3. Sales Performance Dashboard with four KPI cards.
4. Sales by Category chart.
5. Profit by Region chart.
6. Region and Category slicers.
7. Page and Top N filters.
8. Order Details table.
9. Visual interactions and final report layout.

The PBIX file contains the report and its underlying data model, while screenshots provide a visual reference for reviewing the project.

---

## 📁 Project Structure

```text
Power_BI_Project_1/
│
├── Raw_Data/
│   ├── Power_BI_Project_01.pbix
│   └── Sample - Superstore.csv
│
├── ScreenShoot/
│   ├── Screenshot1.png
│   ├── Screenshot2.png
│   ├── Screenshot3.png
│   └── ...
│
├── Video/
│   └── Project_Walkthrough.mp4
│
├── .gitignore
│
└── README.md
```

---

## 📝 Data Preparation Notes

- The project uses the Sample Superstore dataset supplied for the assignment.
- The original dataset is stored in the `Raw_Data` folder.
- Data cleaning and transformations are performed using Power Query Editor.
- Consumer and Corporate segments are retained as part of the assignment requirements.
- Row ID, Country, and Postal Code are removed during data preparation.
- The Order ID column is split using a hyphen delimiter.
- Sales, Profit, Quantity, Discount, and date fields use appropriate data types.
- Report filters affect the displayed results and should be considered when interpreting dashboard values.

---

## 🎯 Learning Outcomes

This project provides practical experience with Microsoft Power BI Desktop, Power Query, data cleaning, data transformation, KPI creation, chart development, slicers, filters, visual interactions, and dashboard formatting.

It demonstrates how raw sales data can be transformed into an organised and interactive report to compare business performance, understand regional profit, analyse product categories, and communicate useful sales insights through data visualisation.

---

## 🚀 GitHub Version History

The project is maintained in a separate GitHub repository.

The planned commits document the development of the projxect:

1. **Initial Commit** – Add the Power BI project file and original dataset.
2. **Documentation Commit** – Add README documentation and report screenshots.
3. **Final Project Commit** – Add the project walkthrough video and final updates.


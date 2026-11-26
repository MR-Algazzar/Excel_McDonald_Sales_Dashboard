# 🍟 McDonald's South America Sales Dashboard

## 📌 Project Overview

This project presents an interactive **Microsoft Excel sales dashboard** for reviewing McDonald's South America performance. The dashboard brings together key business metrics, country-level sales, monthly sales trends, and customer satisfaction indicators in a single executive view.

Built around a 2022 reporting view with a 2021 comparison, the workbook highlights sales, profit, customer volume, progress against targets, and customer experience across five satisfaction dimensions. It uses a clean dark-blue and white design, KPI progress rings, line and radar charts, and a country-level map visualization.

> **Dashboard Preview:**
>
> ![McDonald's South America Sales Dashboard](Excel_McDonald_Sales_Dashboard.png)
>
> *The dashboard screenshot shows KPI cards for Sales, Profit, and Customers; a 2022 country sales map; a 2021–2022 monthly sales trend; and a customer satisfaction radar chart.*

---

## 🗂️ Workbook Architecture

The workbook, `Excel_McDonald_Sales_Dashboard.xlsx`, contains three worksheets:

1. **Dashboard** – The presentation layer containing the main dashboard layout, KPI cards, progress rings, country sales map, monthly sales trend, and customer satisfaction radar chart.
2. **Inputs** – The supporting data and calculation sheet. It contains KPI actuals and targets, monthly sales figures for 2021 and 2022, 2022 sales by country, and customer satisfaction scores.
3. **Contacts** – A country-level contact directory listing each General Manager and their email address for the seven countries included in the workbook.

---

## 🔄 Data Structure & Preparation

The `Inputs` worksheet contains the values used by the dashboard. Rather than a transaction-level sales database, it is organized into compact reporting tables:

- **KPI inputs:** Actual and target values for Sales, Profit, and Customers.
- **Monthly sales:** January–December sales figures for 2021 and 2022, expressed in millions of USD.
- **Country sales:** 2022 sales figures for Argentina, Colombia, Brazil, Ecuador, Peru, Chile, and Bolivia.
- **Customer satisfaction:** Scores for Speed, Quality, Hygiene, Service, and Availability.

The KPI progress and remainder values are calculated in the workbook using formulas that compare actual results with their respective targets. The workbook does not contain a transaction-level order table or a documented data-cleaning pipeline, so this README does not claim that transaction-level cleaning, deduplication, or missing-value treatment was performed.

---

## 📊 Key Metrics & Executive KPIs

The dashboard tracks three headline performance indicators:

- **Sales:** Actual sales of **$2,543.9 million**, against a target of $3,000 million.
- **Profit:** Actual profit of **$890.365 million**, against a target of $1,000 million.
- **Number of Customers:** **87 million**, against a target of 100 million.

### Target Achievement

Based on the actual and target values in the `Inputs` worksheet, the calculated completion rates are:

- **Sales:** 84.8% of target (approximately 85%).
- **Profit:** 89.0% of target.
- **Customers:** 87.0% of target.

The dashboard uses doughnut-style progress visuals to communicate performance against each target.

### Country-Level Sales Performance

The country sales map visualizes 2022 sales across seven South American markets:

- Argentina
- Colombia
- Brazil
- Ecuador
- Peru
- Chile
- Bolivia

This geographic view helps users compare the relative contribution of each country to the regional sales total.

### Monthly Sales Trend: 2021 vs. 2022

The monthly line chart compares sales across all twelve months in 2021 and 2022. It makes month-to-month changes and differences between the two years visible, including the stronger 2022 results in most months.

### Customer Satisfaction Analysis

The radar chart compares five customer experience dimensions:

- **Speed:** 54%
- **Quality:** 86%
- **Hygiene:** 93%
- **Service:** 53%
- **Availability:** 95%

The scores highlight Availability and Hygiene as the highest-rated dimensions, while Service and Speed have the lowest scores in the supplied inputs.

---

## 🖥️ Dashboard Features & User Experience

- **Executive KPI Cards:** A single-screen summary of Sales, Profit, and Number of Customers.
- **Target Progress Rings:** Doughnut visuals show the percentage of each KPI target achieved.
- **Country Sales Map:** A geographic visualization of 2022 sales across seven South American countries.
- **Monthly Sales Comparison:** A two-series line chart compares 2021 and 2022 sales from January through December.
- **Customer Satisfaction Radar:** A five-dimension radar chart presents the supplied customer satisfaction scores.
- **Navigation Layout:** A left-side icon navigation panel complements the workbook's Dashboard, Inputs, and Contacts worksheets.
- **Consistent Visual Design:** Dark-blue headings and navigation, white dashboard cards, and blue progress visuals create a consistent presentation.

---

## 🛠️ Tools & Excel Features Used

- **Microsoft Excel:** Dashboard development, worksheet organization, formulas, and chart presentation.
- **Excel Formulas:** Percentage-complete and remainder calculations compare actual KPI values with targets.
- **Doughnut Charts:** Used as KPI progress indicators.
- **Line Chart:** Used for the 2021–2022 monthly sales comparison.
- **Radar Chart:** Used to compare the five customer satisfaction dimensions.
- **Geographic Map Visualization:** Used to display sales by country for 2022.
- **Dashboard Layout & Formatting:** Shapes, icons, text, alignment, and consistent color styling support the executive dashboard design.
- **Hyperlink-Based Navigation:** The tutorial demonstrates using hyperlinks to navigate between workbook sections.

---

## ⚙️ How to Use

1. Download `Excel_McDonald_Sales_Dashboard.xlsx`.
2. Open the workbook in desktop **Microsoft Excel** to view the dashboard and its charts as intended.
3. Navigate to the **Dashboard** worksheet for the executive overview.
4. Review the Sales, Profit, and Customers KPIs and their progress against target.
5. Compare monthly sales for 2021 and 2022.
6. Explore the country-level sales map and customer satisfaction radar chart.
7. Open **Inputs** to inspect the figures and KPI calculations.
8. Open **Contacts** to view the General Manager contact directory.

*Note: The workbook is a prepared dashboard and supporting input sheet, rather than a transaction-level sales database. The displayed metrics and visuals are based on the values supplied in the `Inputs` worksheet.*

---

## 🎓 Learning Resource

This project follows the Excel dashboard tutorial:

**Make an Awesome Excel Dashboard in Just 15 Minutes** — by Kenji Explains.

[Watch the tutorial on YouTube](https://www.youtube.com/watch?v=jeYjtEX3RAE)

The tutorial covers dashboard navigation, layout construction, KPI progress visuals, map charts, line charts, radar charts, and final dashboard formatting.

---

## 📁 Repository Files

- `Excel_McDonald_Sales_Dashboard.xlsx` – The Excel workbook containing the dashboard, inputs, and contacts.
- `Excel_McDonald_Sales_Dashboard.png` – Dashboard preview image used in this README.
- `README.md` – Project overview, workbook structure, key metrics, features, and usage instructions.

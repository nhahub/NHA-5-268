# Superstore Sales Performance Analysis with Power BI

**DEPI Graduation Project · Data Analysis Track · December 2026**

Four years of US retail sales (9,993 order lines, 2014–2017) turned into a 5-page interactive Power BI dashboard with **42 DAX measures** and **16 KPIs measured against targets**.

![Infographic](images/Superstore_Infographic.png)

## Team

| Member | Role |
|---|---|
| Eng. Moamen Sabry | Team Leader: planning, coordination, GitHub, final presentation |
| Dr. Donia Hassan | Data Preparation: Power Query cleaning and transformation, quality checks |
| Dr. Amani Hosny Mohamed | Analysis & KPIs: KPI definitions, DAX measures, validation |
| Dr. Kawkab Metwally Mohamed | Dashboard & Testing: layout, visuals, filter testing, test report |

## What is in this repository

| Folder | File | What it is |
|---|---|---|
| `1_Dashboard` | `Superstore_Sales_Dashboard.pbix` | **The Power BI dashboard** (source file: data model, Power Query, DAX, 5 pages) |
| `1_Dashboard` | `DAX_Measures.dax` | All 42 DAX measures as readable text |
| `2_Data` | `Superstore_clean.csv` | The cleaned dataset |
| `3_Documentation` | `Project_Documentation.pdf` | Full documentation: planning, literature review, requirements, analysis & design, implementation, testing, KPI dictionary, insights, data dictionary |
| `4_Presentation` | `Superstore_Final_Presentation.pptx` + `.pdf` | Final presentation, 20 slides (editable PowerPoint and PDF) |
| `5_Infographic` | `Superstore_Infographic.pdf` | Project infographic |
| `6_Analysis` | `Superstore_Analysis.ipynb` | Python notebook that re-checks every KPI and draws the analysis charts |
| `images` | `*.png` | Pictures shown in this README |

## How to open the dashboard

1. Install **Power BI Desktop**.
2. Download this repository (green **Code** button → **Download ZIP**) and unzip it.
3. Open `1_Dashboard/Superstore_Sales_Dashboard.pbix`. All pages show immediately; the data is inside the file.

**Refresh works on any computer.** Power Query first reads `Superstore_clean.csv` from the folder in the `DataFolder` parameter (default `C:\Superstore-Sales-Analysis\2_Data\`). If that file is not found, it uses an embedded copy of the same CSV, so **Refresh** never fails because of a file path. To point the report at your own copy of the CSV: **Home → Transform data → Edit parameters → DataFolder**, type the folder path ending with `\`, then **Apply changes → Refresh**.

## Dashboard pages

| Page | Question it answers |
|---|---|
| 1 Executive Overview | How is the business doing overall? |
| 2 KPI Scorecard | Are we on target and better than last year? |
| 3 Sales Trends | How do sales move over time? |
| 4 Products & Discounts | Which products and discount levels destroy profit? |
| 5 Customers & Regions | Where and to whom do we sell? |

Slicers (Year, Region, Category, Segment) are synchronised across all pages. Red = loss, orange = below target, blue = on target.

| Executive Overview | KPI Scorecard |
|---|---|
| ![](images/1_Executive_Overview.png) | ![](images/2_KPI_Scorecard.png) |
| **Sales Trends** | **Products & Discounts** |
| ![](images/3_Sales_Trends.png) | ![](images/4_Products_Discounts.png) |
| **Customers & Regions** | |
| ![](images/5_Customers_Regions.png) | |

## Data model

Star schema: `FactSales` (9,993 rows) linked one-to-many to `DimDate`, `DimProduct`, `DimCustomer` and `DimGeo`. All measures live in a `_Measures` table in 6 folders: Core KPIs, Time Intelligence, Customers, Profitability & Risk, Targets & Status, Formatting.

## Headline results

| KPI | Value | Target | Status |
|---|---|---|---|
| Total sales | $2.30M | +10% a year | 2017: +20.4% ✅ |
| Total profit | $286.4K | grow every year | 2017: +14.2% ✅ |
| Profit margin | 12.5% | ≥ 15% | ❌ below target |
| Lines sold at a loss | 18.7% | ≤ 10% | ❌ above limit |
| Profit lost on discounts above 20% | −$135.4K | $0 | ❌ |
| New customers per year | 136 → 51 → 11 (2015–2017) | not falling | ❌ falling |

## Key findings

1. Sales grew 29.5% (2016) and 20.4% (2017), but average order value fell from $499 to $435. Q4 brings 38% of yearly sales.
2. Discounts above 20% turn every line into a loss and cost $135K, about half of total profit.
3. Furniture earns only a 2.5% margin; Tables (−$17.7K), Bookcases (−$3.5K) and Supplies (−$1.2K) lose money.
4. The Central region margin is 7.9% (24% average discount) vs 14.9% in the West; Texas, Ohio, Pennsylvania and Illinois lose the most.
5. 98% of 2017 customers were returning customers, but only 11 new customers were won.

## Recommendations

1. Cap discounts at 20%; higher discounts need manager approval.
2. Fix Tables and Bookcases: price, discount or supplier.
3. Audit the Central region and Texas, Ohio, Pennsylvania and Illinois.
4. Push high-margin lines: Copiers, Paper, Labels, Accessories.
5. Restart customer acquisition while keeping loyalty for the top 20% of customers.
6. Prepare for Q4 and raise order value with bundles instead of discounts.

## Tools

Power BI Desktop · Power Query (M) · DAX · Python (pandas, matplotlib) · GitHub

*Findings describe the Sample Superstore dataset only. Targets were set by the team as benchmarks.*

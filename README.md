# BMW Sales Data Analysis Dashboard (2010–2024)

An Excel dashboard built on a 50,000-row BMW sales dataset. It summarises revenue, sales volume, regional performance, fuel type, colour and sales classification with PivotTables, seven charts, four KPI cards and three slicers (Year, Model, Transmission).

**Author:** Md. Alfaz Nawaz Khan Shrabon
**File:** `Project_4.xlsx`
**Data source:** BMW sales dataset from Kaggle (as credited on the dashboard)
**Tools:** Microsoft Excel (Tables, PivotTables, PivotCharts, Slicers, Named Ranges, dashboard layout)

---

## 1. Project Overview

The project answers business questions such as: which models earn the most revenue, which regions and colours sell best, which fuel types customers choose, which year generated the most revenue, and how many sales are "High" versus "Low" volume.

| Item | Detail |
|---|---|
| Records | 50,000 (no blanks, no duplicate rows) |
| Columns | 12 |
| Period | 2010 – 2024 |
| Models | 11 (3 Series, 5 Series, 7 Series, i3, i8, M3, M5, X1, X3, X5, X6) |
| Regions | 6 (Africa, Asia, Europe, Middle East, North America, South America) |
| Colours | 6 (Black, Blue, Grey, Red, Silver, White) |
| Fuel types | 4 (Diesel, Electric, Hybrid, Petrol) |
| Transmission | Automatic, Manual |
| **Total revenue** | **19,012,242,534,459 USD** |
| **Total sales volume** | **253,375,734 units** |
| Average price | 75,034.60 USD |

---

## 2. Workbook Structure

| Sheet | Visibility | Purpose | Status |
|---|---|---|---|
| `Main` | Visible | Raw data (Excel Table `Table1`, A1:L50001) | Done |
| `Dashboard` | Visible | Title, 4 KPI cards, 9 pivots, 7 charts, 3 slicers | Mostly done |
| `Analytics` | Hidden | Helper pivots that feed the KPI cards and two charts | Done |

### Data columns (`Main`)

| Column | Meaning |
|---|---|
| Model, Year, Region, Color | Car model, sale year, sales region, colour |
| Fuel_Type, Transmission | Petrol / Diesel / Hybrid / Electric; Manual / Automatic |
| Engine_Size_L, Mileage_KM | Engine size (1.5–5.0 L) and mileage (3–199,996 km) |
| Price_USD | Unit price (30,000–119,998) |
| Sales_Volume | Units sold (100–9,999) |
| Sales_Classification | **High** if volume is 7,000 or more, otherwise **Low** |
| Revenue | Price_USD × Sales_Volume (matches in all 50,000 rows) |

---

## 3. Completed Work

- [x] **Data loaded and structured** as an Excel Table of 50,000 rows; checked for blanks and duplicates (none found).
- [x] **Revenue check:** `Revenue = Price_USD × Sales_Volume` holds for every row, and the High/Low classification follows a clean 7,000-unit threshold.
- [x] **KPI cards** driven by named ranges: Total Revenue, Total Sales Volume, Average Revenue Per Region, Average Price Per Model.
- [x] **Seven charts:**

  | # | Chart | Type |
  |---|---|---|
  | 1 | Which model made most in revenue? | Bar |
  | 2 | Region wise fuel type preference of customers | Bar |
  | 3 | Average Sales across Regions | Bar |
  | 4 | Most Sold Model Across the year | Bar |
  | 5 | Which colors are more popular in each region? | Bar |
  | 6 | Which Year Generated most revenue? | Line |
  | 7 | Rate of High and Low class sales | Pie |

- [x] **Slicers:** Year (connected to 6 pivots), Model (5 pivots), Transmission (4 pivots).
- [x] **Supporting pivot tables:** revenue by colour, sales volume by year, record count by region × colour, and max/min revenue by region.
- [x] **Hidden `Analytics` sheet** with the KPI pivots, revenue by year and the High/Low share.
- [x] **Dashboard design:** title, source credit and rounded-rectangle panels.

---

## 4. Key Findings

| Question | Result |
|---|---|
| Highest-revenue model | 7 Series (1.790 T); lowest is M3 (1.668 T) |
| Most-sold model | 7 Series (23.79 M units); least sold is M3 (22.35 M) |
| Best revenue year | 2022 (1.344 T); weakest is 2023 (1.224 T) |
| Highest average revenue per record by region | Asia (384.5 M); lowest is Africa (376.7 M) |
| Top colour by revenue | Red (3.205 T); lowest is Black (3.120 T) |
| Fuel type by units sold | Hybrid highest (64.5 M), Diesel lowest (62.4 M) |
| Transmission by units sold | Manual 127.4 M vs Automatic 126.0 M |
| Sales classification | 69.5% Low, 30.5% High |

> **Read these rankings with care.** The categories are very evenly spread: model revenues differ by only about 7% from highest to lowest, and region, colour and fuel counts are nearly equal. The dataset looks synthetic or uniformly distributed, so these rankings are small differences, not strong business signals.

---

## 5. Incomplete Parts and Known Issues

### Errors to fix

| # | Issue | Where | Suggested fix |
|---|---|---|---|
| 1 | The **"Average Revenue Per Region"** KPI (1,181,939,212) is `AVERAGE(N40:N45)`, which is the average of each region's *maximum* single-row revenue, not an average revenue. | Dashboard KPI card, named range `avgrev` | Use total revenue ÷ 6 regions (about 3.17 T), or average revenue per record (about 380.2 M) |
| 2 | Subtitle says data covers **2014–2024**, but the data runs **2010–2024** | Dashboard `C2` | Correct to 2010–2024 |
| 3 | Subtitle says "Apache **2.2** licence". Apache licences are versioned 2.0 | Dashboard `C2` | Check the licence on the Kaggle page and quote it exactly |
| 4 | Typo "Total Sales **Valume**" | KPI label | Correct to "Volume" |
| 5 | The "Average Price Per Model" KPI is the average price over *all rows*, not per model | KPI card | Rename to "Average Price", or add a per-model view |

### Naming and cleanliness issues

| # | Issue | Suggested fix |
|---|---|---|
| 6 | **9 broken named ranges** pointing to `#REF!`: `color`, `fuel`, `ful`, `model`, `model2`, `region`, `type`, `year`, `yr` | Delete them in Name Manager |
| 7 | Chart 3 is titled "Average **Sales** across Regions" but shows average **revenue** per record | Retitle to "Average Revenue per Region" |
| 8 | Chart 4 title "Most Sold Model Across  the year" (double space, unclear meaning) | Retitle to "Most Sold Models (2010–2024)" |
| 9 | Chart 2 measures fuel preference by **number of records**, while Chart 5 uses **sales volume**. The two "popularity" charts use different bases | Use sales volume for both |
| 10 | Pivot name `RevnueKPI` (typo) and generic sheet names | Rename pivot; consider `Data` instead of `Main` |

### Not yet done

- [ ] **Several pivots are not charted:** sales volume by year, revenue by colour, record count by region × colour, and max/min revenue by region appear only as tables.
- [ ] **Unused columns:** `Engine_Size_L`, `Mileage_KM` and `Price_USD` are not analysed beyond one average-price KPI.
- [ ] **No trend or growth analysis:** no year-over-year change, and no sales volume trend chart.
- [ ] **No price analysis:** price by model, fuel type or region; revenue vs. price or mileage.
- [ ] **No written insights** on the dashboard, and no note that category differences are small.
- [ ] **No slicers for Region or Fuel type**, which are the main comparison fields.
- [ ] **No data documentation:** column definitions, units (USD, km, litres) and whether the data is real or synthetic are not stated.
- [ ] **No exported deliverable:** no PDF or screenshot of the dashboard.

---

## 6. How to Use

1. Open `Project_4.xlsx` in Microsoft Excel (slicers and PivotTables need the desktop version).
2. Go to `Dashboard`. Use the **Year**, **Model** and **Transmission** slicers to filter the pivots and charts.
3. After editing `Main`, use **Data → Refresh All**. With 50,000 rows, refreshing may take a few seconds.
4. To see the helper pivots, right-click a sheet tab, choose **Unhide**, and select `Analytics`.

---

## 7. Suggested Next Steps (priority order)

1. Fix the "Average Revenue Per Region" KPI and the subtitle (years and licence).
2. Delete the 9 broken named ranges and correct the typos and chart titles.
3. Make Chart 2 and Chart 5 use the same measure (sales volume).
4. Chart the remaining pivots and add Region and Fuel type slicers.
5. Add price, mileage and engine-size analysis.
6. Add an "Insights" box, state that category differences are small, document the dataset source, and export the dashboard as PDF.

---

## 8. Skills Demonstrated

Large-dataset handling (50,000 rows) · Excel Tables · PivotTables and PivotCharts · slicers · named ranges · KPI cards · dashboard layout · data validation checks · business metric analysis (revenue, volume, classification)

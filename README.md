# Hazardous Waste Shipment Risk Analysis

This project analyses 15.2 million shipment records from the U.S. EPA e-Manifest dataset to examine how transit times, rejection rates and shipment discrepancies differ between shipments handled by one transporter and those handled by multiple transporters.

**Key result:** Multi-transporter shipments took approximately 10 days longer on average. Their rejection rates were lower for smaller shipments but higher for shipments weighing 5 tons or more.

## Business Problem

Hazardous waste shipments may pass through several transporters before reaching a treatment, storage or disposal facility. Each additional transporter can introduce coordination and handling requirements, but the risks may also vary with shipment size and location.

The aim of the analysis is to help logistics and compliance teams understand which shipments may need additional review and how transporter count relates to operational performance.

The analysis addresses five questions:

- Do shipments with multiple transporters take longer to arrive?
- How do rejection rates vary by transporter count and shipment size?
- Are quantity and waste-type discrepancies more common when multiple transporters are involved?
- Which locations rely most heavily on multiple transporters?
- How have monthly rejection rates changed, and what do the forecasts suggest?

[View the business problem summary](Ouput%20Images/business_problem.png)

## Dataset

**Source:** [U.S. EPA e-Manifest Public Data Extract](https://rcrapublic.epa.gov/rcra-public-export/?outputType=CSV)

| Item | Details |
| --- | --- |
| Analytical population | 15,249,158 shipment records in the exported rejection-rate summary |
| Single-transporter records | 9,490,246 |
| Multi-transporter records | 5,758,912 |
| Monthly analysis period | January 2022 – July 2026 |
| Forecast period | August – October 2026 |
| Data type | Historical public data extract |

Three source tables were used for the main analysis:

| Table | Purpose |
| --- | --- |
| `EM_MANIFEST` | Shipment dates, quantity, rejection status and generator location |
| `EM_TRANSPORTER` | Transporter records linked to each manifest |
| `EM_WASTE_LINE` | Reported waste quantity and waste-type discrepancies |

The tables were linked using the manifest tracking number. The raw source extract can be obtained from the EPA website. The repository contains the aggregated CSV outputs used for analysis and reporting.

## Methodology

### 1. Data preparation and analysis — SQL Server

- Imported the source CSV files into SQL Server using T-SQL and BULK INSERT.
- Counted transporter records for each manifest and classified shipments as single-leg (one recorded transporter) or multi-leg (more than one recorded transporter).
- Grouped shipments by quantity into four bands: 0–1, 1–5, 5–20 and 20+ tons, with the upper boundary excluded from the first three bands.
- Calculated rejection rates, average transit times and discrepancy rates for each group.
- Compared multi-leg usage by the waste generator's location, retaining locations with more than 1,000 shipment records.
- Aggregated monthly shipment and rejection counts for the time-series analysis.

### 2. Time-series analysis — Python

Used Pandas to prepare separate monthly rejection-rate series for single-leg and multi-leg shipments.

- Applied additive seasonal decomposition with a 12-month period to explore annual patterns.
- Fitted a SARIMAX (1,1,1)(1,1,1,12) model separately to each series.
- Produced three-month forecasts with 95% forecast intervals and exported the results for Excel reporting.

### 3. Reporting and automation — Excel and Power Automate

Imported the SQL and Python outputs using Power Query and built a dashboard using PivotTables, charts, formulas and slicers. Added a VBA refresh button and a threshold-based Power Automate alert demonstration for rejection-rate monitoring.

## Key Findings

| Metric | Result |
| --- | ---: |
| Overall shipment rejection rate | 0.19% |
| Share of shipments with multiple recorded transporters | 37.77% |
| Estimated average transit-time gap (multi-leg minus single-leg) | 9.96 days |

### 1. Multi-leg shipments had longer transit times in every size group

| Shipment size | Multi-leg (days) | Single-leg (days) |
| --- | ---: | ---: |
| 0–1 ton | 16 | 9 |
| 1–5 tons | 14 | 4 |
| 5–20 tons | 15 | 2 |
| 20+ tons | 15 | 1 |

The difference was larger in the heavier shipment groups. Using shipment counts to weight the exported group averages, the dashboard estimates an overall transit-time difference of 9.96 days.

The SQL export stores average transit times as whole days, so the overall estimate should be interpreted as approximately 10 days.

### 2. The rejection-rate pattern changes with shipment size

| Shipment size | Multi-leg | Single-leg |
| --- | ---: | ---: |
| 0–1 ton | 0.0663% | 0.0992% |
| 1–5 tons | 0.2069% | 0.2325% |
| 5–20 tons | 0.8334% | 0.4349% |
| 20+ tons | 0.4795% | 0.2988% |

Multi-leg shipments had lower rejection rates in the two smaller size groups and higher rates in the two larger groups. The largest observed difference was in the 5–20 ton group, where the multi-leg rejection rate was nearly twice the single-leg rate.

### 3. Discrepancy rates vary by shipment size and discrepancy type

| Shipment size | Quantity: multi-leg | Quantity: single-leg | Waste type: multi-leg | Waste type: single-leg |
| --- | ---: | ---: | ---: | ---: |
| 0–1 ton | 0.24% | 1.14% | 0.10% | 0.15% |
| 1–5 tons | 0.70% | 3.41% | 0.41% | 0.56% |
| 5–20 tons | 3.12% | 4.90% | 0.86% | 0.60% |
| 20+ tons | 5.05% | 4.59% | 0.29% | 0.40% |

Multi-leg shipments had lower quantity discrepancy rates in three of the four size groups. They also had lower waste-type discrepancy rates in three groups, with the 5–20 ton group as the exception.

Additional checks during transfers could explain some of these differences, although the dataset does not establish whether that is the reason.

### 4. Multi-leg usage varies considerably by location

| Waste generator location | Multi-leg share |
| --- | ---: |
| Guam | 97.8% |
| Hawaii | 97.7% |
| Alaska | 96.9% |
| Puerto Rico | 86.5% |
| Ohio | 22.0% |
| Indiana | 20.1% |
| Texas | 19.0% |

Shipments from remote or non-contiguous U.S. locations relied much more heavily on multiple transporters than shipments from the selected contiguous states. Geography and transport infrastructure are possible explanations. Route availability and transport contracts were not directly evaluated.

### 5. Monthly rejection rates show different historical patterns

Seasonal decomposition was used to examine the trend, estimated annual seasonal component and residual variation in each monthly rejection-rate series.

![Multi-leg seasonal decomposition](Ouput%20Images/Seasonal_Decompose%28Multi%29.png)

![Single-leg seasonal decomposition](Ouput%20Images/Seasonal_Decompose%28Single%29.png)

The single-leg series generally declined over the historical period, while the multi-leg series was more variable. The estimated seasonal components supported exploring a seasonal forecasting model.

### 6. Three-month rejection-rate forecast

| Forecast month | Multi-leg | Single-leg |
| --- | ---: | ---: |
| August 2026 | 0.140% | 0.164% |
| September 2026 | 0.104% | 0.151% |
| October 2026 | 0.160% | 0.139% |

![Three-month SARIMAX forecast with forecast intervals](Ouput%20Images/SARIMAX_Forecast.png)

Both forecasts have substantial uncertainty, with wider intervals for the multi-leg series. These estimates are useful for exploring possible rejection-rate movements after July 2026.

## Business Recommendations

| Recommendation | Reason |
| --- | --- |
| Prioritise compliance reviews for multi-leg shipments weighing 5 tons or more. | Both heavier size groups had higher observed multi-leg rejection rates. |
| Review delivery-time expectations by shipment size and transporter count. | Multi-leg shipments took longer across every size group, particularly heavier loads. |
| Investigate route availability and local transport requirements before changing transporter arrangements. | Multi-leg usage varies considerably by generator location. |
| Review quantity and waste-type discrepancies separately. | The exceptions differ by shipment size and discrepancy type. |
| Monitor monthly rejection rates against agreed thresholds. | Changes in historical rates and forecast uncertainty make ongoing review valuable. |

The proposed actions would need operational validation before implementation.

## Excel Dashboard

![Hazardous Waste Shipment Risk Analysis Excel dashboard](Ouput%20Images/dashboard.png)

[Open the Excel workbook](Excel%20Sheet/reporting.xlsm)

The single-page dashboard includes:

- Four KPI cards covering overall rejection rate, multi-leg shipment share, estimated transit-time difference and rejection rate for the selected year.
- Slicers for quantity band, leg type and shipment year.
- Six charts covering rejection rates, transit times, quantity discrepancies, waste-type discrepancies, geographic concentration and monthly historical rates with forecasts.
- A VBA button for refreshing Power Query connections and PivotTables.
- A workbook sheet supporting the Power Automate threshold-alert demonstration.

**Dashboard display note:** The existing rejection-rate-by-quantity chart formats values already expressed as percentages as Excel percentage fractions, displaying them 100 times too high. For example, 0.8334% appears as 83.34%. The correct rates are in the Key Findings table and the source CSV.

## Limitations

- Transporter count is based on recorded transporter rows per manifest. Actual physical handoffs were not independently verified.
- Group comparisons are descriptive. Shipment size and generator location were explored separately, and their joint effects were not estimated in an adjusted statistical model.
- Rejection and discrepancy flags do not identify which party was responsible. Facility capacity, route length and contractual arrangements may also affect outcomes.
- Average transit days in the current SQL export have integer precision.
- Seasonal decomposition estimates recurring components. Formal seasonality testing, forecast backtesting and out-of-sample accuracy evaluation are not included in the notebook.
- Forecasts are based on historical data through July 2026 and have wide uncertainty intervals. The workbook and alert are demonstrations using a static extract.

## Tools & Technologies

| Tool | Use |
| --- | --- |
| SQL Server / T-SQL | Data ingestion, joins, classification and aggregated analysis |
| Python (Pandas, statsmodels, Matplotlib) | Monthly data preparation, seasonal decomposition, SARIMAX and forecasting charts |
| Microsoft Excel | Power Query, PivotTables, formulas, slicers and dashboard reporting |
| Excel VBA | Dashboard refresh automation |
| Power Automate | Threshold-alert demonstration |

## Repository Structure

| Folder or file | Contents |
| --- | --- |
| [Sql Codes/](Sql%20Codes/) | Data ingestion and core analysis scripts |
| [Python Codes/](Python%20Codes/) | Time-series analysis and forecasting notebook |
| [CSV Outputs/](CSV%20Outputs/) | Aggregated SQL results and forecast outputs |
| [Excel Sheet/](Excel%20Sheet/) | Macro-enabled Excel reporting workbook |
| [Ouput Images/](Ouput%20Images/) | Business problem, dashboard and analytical charts |
| [KPI Icons Used/](KPI%20Icons%20Used/) | Icons used in the dashboard |

## Reproducing the Analysis

1. Download the relevant EPA e-Manifest CSV files from the source linked above.
2. Create the SQL Server database, update local paths in [Data_Ingestion.sql](Sql%20Codes/Data_Ingestion.sql) and run the ingestion steps for the relevant tables.
3. Run the queries in [Core_Analysis.sql](Sql%20Codes/Core_Analysis.sql) and export their results. Reuse the CTE definition before each query that references it, as SQL Server CTEs apply to one statement.
4. Open [monthly time series.ipynb](Python%20Codes/monthly%20time%20series.ipynb), install Pandas, statsmodels and Matplotlib, update the input/output paths and run the notebook.
5. Open [reporting.xlsm](Excel%20Sheet/reporting.xlsm) in desktop Excel, point Power Query at the exported CSV files and refresh the dashboard. Enable macros if you want to use the VBA refresh button.

The existing aggregated outputs in the repository can also be used directly to review the findings without downloading the full dataset.

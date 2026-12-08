# Hazardous Waste Shipment Risk Analysis

An analysis of 15.2 million hazardous waste shipment records from the U.S. EPA e-Manifest dataset using SQL Server, Python and Excel.

## Business Problem

Hazardous waste shipments are sometimes handled by more than one transporter before reaching their destination. This project examines whether these shipments take longer to arrive, have higher rejection rates or have more discrepancies in the reported quantity and type of waste.

The aim is to understand how these risks vary by shipment size and location, and identify shipments that may need extra compliance checks.

[View the business problem](Ouput%20Images/business_problem.png)

## Dataset

**Source:** [U.S. EPA e-Manifest Public Data Extract](https://rcrapublic.epa.gov/rcra-public-export/?outputType=CSV)

| Item | Details |
| --- | --- |
| Shipment records analysed | 15,249,158 |
| Single-leg records | 9,490,246 |
| Multi-leg records | 5,758,912 |
| Monthly trend analysis | January 2022 – July 2026 |
| Forecast period | August – October 2026 |

Three main tables were used:

| Table | Data used |
| --- | --- |
| `EM_MANIFEST` | Shipment dates, quantity, rejection status and waste generator location |
| `EM_TRANSPORTER` | Transporter records for each shipment |
| `EM_WASTE_LINE` | Reported quantity and waste-type discrepancies |

The tables were joined using the manifest tracking number.

- **Single-leg:** One recorded transporter.
- **Multi-leg:** More than one recorded transporter.

The repository contains the processed CSV outputs. The original data is available from the EPA website.

## Methodology

### SQL Server

- Loaded the CSV files using BULK INSERT and joined the relevant tables.
- Classified shipments by transporter count and shipment size.
- Calculated transit time using the difference between shipped and received dates.
- Compared rejection and discrepancy rates by shipment size and leg type. Discrepancy counts used distinct manifest tracking numbers.
- Compared multi-leg usage by waste generator location, including locations with more than 1,000 shipment records.
- Prepared monthly shipment and rejection counts for forecasting.

### Python

- Used Pandas to calculate monthly rejection rates for each leg type.
- Used seasonal decomposition with a 12-month period to examine yearly patterns.
- Built separate SARIMAX models, using order (1,1,1) and seasonal order (1,1,1,12), to forecast rejection rates three months ahead with 95% forecast intervals.

### Excel and Power Automate

- Imported the SQL and Python outputs using Power Query.
- Built an interactive dashboard using PivotTables, charts, formulas and slicers.
- Added a one-click refresh button using VBA and a Power Automate alert demonstration for rejection-rate monitoring.

## Key Findings

| Metric | Result |
| --- | ---: |
| Overall shipment rejection rate | 0.19% |
| Share of multi-leg shipments | 37.77% |
| Estimated average transit-time difference | 9.96 days |

### 1. Multi-leg shipments had longer transit times in every size group

| Shipment size | Multi-leg (days) | Single-leg (days) |
| --- | ---: | ---: |
| 0–1 ton | 16 | 9 |
| 1–5 tons | 14 | 4 |
| 5–20 tons | 15 | 2 |
| 20+ tons | 15 | 1 |

Multi-leg shipments took longer in every size group. The difference was largest for heavier shipments. The overall gap of 9.96 days is estimated from the whole-day averages in the SQL output, weighted by shipment count.

### 2. Rejection-rate differences vary by shipment size

| Shipment size | Multi-leg | Single-leg |
| --- | ---: | ---: |
| 0–1 ton | 0.0663% | 0.0992% |
| 1–5 tons | 0.2069% | 0.2325% |
| 5–20 tons | 0.8334% | 0.4349% |
| 20+ tons | 0.4795% | 0.2988% |

Multi-leg shipments had lower rejection rates in the two smaller size groups and higher rates in the two larger groups. In the 5–20 ton group, the rejection rate was nearly twice as high for multi-leg shipments.

### 3. Discrepancy rates vary by shipment size and discrepancy type

| Shipment size | Quantity: multi-leg | Quantity: single-leg | Waste type: multi-leg | Waste type: single-leg |
| --- | ---: | ---: | ---: | ---: |
| 0–1 ton | 0.24% | 1.14% | 0.10% | 0.15% |
| 1–5 tons | 0.70% | 3.41% | 0.41% | 0.56% |
| 5–20 tons | 3.12% | 4.90% | 0.86% | 0.60% |
| 20+ tons | 5.05% | 4.59% | 0.29% | 0.40% |

Multi-leg shipments had lower quantity discrepancy rates in three of the four size groups. They also had lower waste-type discrepancy rates in three groups, with the 5–20 ton group as the exception.

Extra checks during transfers may help explain the lower discrepancy rates, but this was not tested.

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

Multi-leg shipments were far more common in Guam, Hawaii and Alaska than in states such as Texas, Indiana and Ohio. Location and transport infrastructure may help explain this pattern.

### 5. Monthly rejection-rate trends and seasonality

The single-leg rejection rate generally declined from 2022 to 2026. The multi-leg rate showed more variation. Seasonal decomposition was used to explore repeating yearly patterns in both series.

![Multi-leg seasonal decomposition](Ouput%20Images/Seasonal_Decompose%28Multi%29.png)

![Single-leg seasonal decomposition](Ouput%20Images/Seasonal_Decompose%28Single%29.png)

### 6. Three-month rejection-rate forecast

| Forecast month | Multi-leg | Single-leg |
| --- | ---: | ---: |
| August 2026 | 0.140% | 0.164% |
| September 2026 | 0.104% | 0.151% |
| October 2026 | 0.160% | 0.139% |

![Three-month SARIMAX forecast with forecast intervals](Ouput%20Images/SARIMAX_Forecast.png)

The multi-leg forecast has wider forecast intervals, indicating greater uncertainty. Both forecasts provide estimates of possible rejection rates for August–October 2026.

## Business Recommendations

- **Compliance:** Consider extra reviews for multi-leg shipments weighing 5 tons or more, where higher rejection rates were observed.
- **Delivery planning:** Set delivery expectations based on shipment size and transporter count.
- **Route planning:** Consider location and available transport options before changing transporter arrangements.
- **Data quality:** Review quantity and waste-type discrepancies separately because their patterns differ.
- **Monitoring:** Track monthly rejection rates and use threshold alerts to flag changes for review.

## Excel Dashboard

![Hazardous Waste Shipment Risk Analysis Excel dashboard](Ouput%20Images/dashboard.png)

[Open the Excel workbook](Excel%20Sheet/reporting.xlsm)

The single-page Excel dashboard includes:

- Four KPI cards: overall rejection rate, multi-leg shipment share, average transit-time difference and rejection rate for the selected year.
- Filters for shipment size, leg type and year.
- Six charts covering rejection rates, transit times, quantity and waste-type discrepancies, location and monthly rejection-rate forecasts.
- A VBA refresh button and a worksheet supporting the Power Automate alert.

**Chart note:** The rejection-rate-by-quantity chart has a percentage formatting error. For example, 0.8334% is displayed as 83.34%. The correct values are in the findings table and CSV output.

## Limitations

- Transporter records indicate the number of recorded transporters. Actual physical handoffs were not verified.
- Shipment size and location were examined separately. Other factors, such as route length and facility capacity, may also influence the results.
- Rejection and discrepancy records do not show which party was responsible.
- Transit-time averages in the SQL output are stored as whole days.
- The seasonal patterns were explored through decomposition. Forecast accuracy was not tested on unseen data, and the forecast intervals are wide.
- This is a historical analysis using a downloaded dataset. The dashboard refresh and alert demonstrate how reporting and monitoring could be automated.

## Tools & Technologies

SQL Server (T-SQL), Python (Pandas, statsmodels, Matplotlib), Excel (Power Query, PivotTables, formulas, VBA) and Power Automate.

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

1. Download the source CSV files from the EPA website.
2. Create the SQL Server database and update the file paths in [Data_Ingestion.sql](Sql%20Codes/Data_Ingestion.sql).
3. Run [Core_Analysis.sql](Sql%20Codes/Core_Analysis.sql) and export the results. Repeat the CTE definition before each query that uses it.
4. Install Pandas, statsmodels and Matplotlib, update the CSV paths and run the [Python notebook](Python%20Codes/monthly%20time%20series.ipynb).
5. Open [reporting.xlsm](Excel%20Sheet/reporting.xlsm) in desktop Excel, update the Power Query file paths and refresh the report. Enable macros to use the VBA refresh button.

The supplied CSV files can also be used to review the results directly.

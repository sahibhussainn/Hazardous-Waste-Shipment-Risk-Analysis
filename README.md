# Hazardous Waste Shipment Risk Analysis 

**Does routing hazardous waste through multiple transporters make a shipment riskier — or is that explained by shipment size and geography instead?**

A historical, diagnostic analysis of real U.S. EPA e-Manifest hazardous waste shipment records, built end-to-end with SQL Server, Python, and Excel.

---

## Business Problem

![Business Problem](Ouput%20Images/business_problem.png)

Hazardous waste shipments don't always move through a single transporter — some pass through two, three, or more companies before reaching their destination. On the surface, more transporters sounds like more risk: more handoffs, more coordination, more chances for something to go wrong.

This project tests that assumption directly against the data: does shipping hazardous waste through multiple transporters make a shipment more likely to be rejected or delayed — or does that risk actually depend on how large the shipment is and where it's headed?

**Data source:** US EPA e-Manifest Public Data Extract — [rcrapublic.epa.gov](https://rcrapublic.epa.gov/rcra-public-export/?outputType=CSV)

---

## Findings

Across the full dataset, the overall rejection rate is **0.19%**, **37.77%** of all shipments use multiple transporters, and multi-leg shipments take on average **9.96 days longer** to arrive than single-leg shipments.

**1. Multiple transporters always slow delivery down**, regardless of shipment size:

| Shipment Size | Multi-leg (avg days) | Single-leg (avg days) |
|---|---|---|
| 0–1 ton | 16.47 | 8.97 |
| 1–5 tons | 14.35 | 4.99 |
| 5–20 tons | 15.02 | 1.89 |
| 20+ tons | 15.90 | 1.72 |

**2. Whether multiple transporters raise rejection risk depends entirely on shipment size.** For small shipments, multi-leg is actually *safer*. For shipments over 5 tons, multi-leg is *riskier* — in the 5–20 ton band, nearly double the rejection rate:

| Shipment Size | Multi-leg Rejection % | Single-leg Rejection % |
|---|---|---|
| 0–1 ton | 0.0663% | 0.0992% |
| 1–5 tons | 0.2069% | 0.2325% |
| 5–20 tons | 0.8334% | 0.4349% |
| 20+ tons | 0.4795% | 0.2988% |

**3. Multi-leg shipments have fewer quantity and waste-type record discrepancies than single-leg shipments** across most size bands — the opposite of what more handoffs would suggest:

| Shipment Size | Multi-leg Qty Discrepancy | Single-leg Qty Discrepancy |
|---|---|---|
| 0–1 ton | 0.24% | 1.14% |
| 1–5 tons | 0.70% | 3.41% |
| 5–20 tons | 3.12% | 4.90% |
| 20+ tons | 5.05% | 4.59% |

**4. Using multiple transporters is mostly forced by geography, not business choice.** Remote, non-mainland locations rely on multi-leg shipping almost universally, while large mainland states mostly use a single transporter:

- Guam — 97.8% multi-leg
- Hawaii — 97.7% multi-leg
- Alaska — 96.9% multi-leg
- Puerto Rico — 86.5% multi-leg
- Texas — 19.0% multi-leg, Indiana — 20.1%, Ohio — 22.0%

**5. Monthly rejection-rate patterns show real seasonality, not noise.** A seasonal decomposition of both series confirms a repeating yearly pattern underneath the trend, which justified building a proper time-series forecast rather than a simple average.

![Seasonal Decomposition — Multi-leg](Ouput%20Images/Seasonal_Decompose(Multi).png)
![Seasonal Decomposition — Single-leg](Ouput%20Images/Seasonal_Decompose(Single).png)

**6. A 3-month SARIMAX forecast was built for both rejection-rate series**, confirming the single-leg rate has been on a clear downward trend since 2022, while the multi-leg rate has stayed comparatively flatter and noisier — visible in the wider confidence band on its forecast tail.

![SARIMAX Forecast](Ouput%20Images/SARIMAX_Forecast.png)

---

## Why This Happens

- **Delivery is slower with multiple transporters** because each handoff requires the next transporter to receive and process the shipment before continuing — this adds mechanical waiting time at every stage.
- **Large shipments face more handling risk per transfer.** Moving a bigger load between transporters involves more physical handling and coordination, while small shipments don't carry enough bulk or complexity for that risk to surface — and may even benefit from the extra checks each handoff brings.
- **More transporters likely means more checkpoints.** Each leg adds its own verification step, which plausibly explains why quantity and waste-type discrepancies are caught and corrected more often before becoming a permanent record error.
- **Geography drives multi-leg shipping, not operational preference.** Remote locations like Guam, Hawaii, and Alaska often have no direct single-transporter route, while mainland states can usually be reached in one leg — so companies there default to it.

---

## Recommendation

1. Don't discourage or restrict multi-transporter shipping broadly — it's largely unavoidable due to geography, and it's actually associated with fewer paperwork discrepancies overall.
2. Add an extra compliance review step specifically for large shipments (5+ tons) using multiple transporters — this is the one combination where real added risk shows up in the data.
3. Set realistic delivery-time expectations for multi-transporter routes; the ~10-day average delay is a structural feature of this routing pattern, not an inefficiency to fix.
4. Keep monitoring the rejection-rate forecast and the automated alert built for this project to catch any future widening of the gap between single- and multi-transporter risk.

---

## Dashboard

![Dashboard](Ouput%20Images/dashboard.png)

A single-page Excel dashboard built on top of the SQL analysis, with:
- 4 KPI cards (Overall Rejection Rate, Multi-Leg Share of Shipments, Multi-leg vs Single-leg Transit Time Gap, and a Year-sliced Rejection Rate)
- Interactive slicers for Quantity Band, Leg Type, and Shipped Year
- 6 charts covering rejection rate, transit time, monthly trend with forecast, quantity/waste-type discrepancy, and state-level concentration
- A one-click VBA refresh button that updates every Power Query connection and pivot table in a single action

---

## Tech Stack & Methodology

| Stage | Tool | What it did |
|---|---|---|
| Data staging & core analysis | SQL Server / T-SQL | Loaded and joined 15.2M+ manifest records with transporter and waste-line tables; built the leg-count classification and all four core findings |
| Time-series modeling | Python (Pandas, statsmodels) | Built monthly rejection-rate series for both leg types, ran seasonal decomposition to confirm real seasonality, then forecasted 3 months ahead with SARIMAX |
| Reporting | Excel (Power Query, Pivot Tables, DAX-style formulas) | Imported the SQL outputs, built 6 pivot-backed charts and 4 KPI cards, connected slicers across shared data sources |
| Automation | Excel VBA | One-click macro refreshes all Power Query connections and pivot tables |
| Monitoring | Power Automate | A scheduled flow checks the rejection rate against a threshold and sends an alert, demonstrating how this analysis could feed an ongoing monitoring process |

**A note on framing:** this is a one-time, historical analysis built on a static downloaded extract of EPA data — not a live production pipeline. The SQL analysis is the core, organic finding of this project. The Python forecasting, Excel automation, and Power Automate alert were deliberately added on top to demonstrate a complete, realistic analyst toolkit, not because the business question required them.

---

## Repository Structure

```
├── Sql Codes/              → Data ingestion and core analysis scripts
├── Python Codes/           → Monthly time-series notebook (seasonal decomposition + SARIMAX)
├── CSV Outputs/            → Clean analytical outputs exported from SQL, feeding the Excel dashboard
├── Excel Sheet/            → Full reporting workbook (pivots, dashboard, VBA macro)
├── Ouput Images/           → Screenshots used in this README
└── README.md
```

## Limitations

- Multiple transporter records reflect multiple recorded transporters on a manifest, not independently verified physical handoffs.
- Rejection and discrepancy associations do not establish which party was responsible.
- Differences between leg-count groups may be influenced by factors beyond what's in this dataset (e.g. facility capacity, contractual terms).
- The SARIMAX forecast carries wide confidence intervals, especially for the multi-leg series — it should be read as a directional signal, not a precise prediction.

---

**GitHub:** [github.com/sahibhussainn/Hazardous-Waste-Shipment-Risk-Analysis](https://github.com/sahibhussainn/Hazardous-Waste-Shipment-Risk-Analysis)

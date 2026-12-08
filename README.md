# Telstra Executive Dashboard

**Prepared for:** Telstra CEO
**Question:** How can Telstra protect its EBITDA margin through cost and service-quality trade-offs, FY2020–FY2024?

**Headline:** *Telstra can keep cutting costs, but not in internet service or the regional network.*

---

## Files

| File | What it is |
|---|---|
| `Telstra_A2_Dashboard.twbx` | Packaged Tableau workbook (opens in Tableau Desktop / Tableau Public, data included) |
| `Data/A2_Q1-Q6_Data.xlsx` | Cleaned source data, one sheet per question (packaged inside the .twbx) |

## How to open

1. Open `Telstra_A2_Dashboard.twbx` in Tableau Desktop or Tableau Public (2023.x or later recommended).
2. Go to the **Executive Dashboard** tab. All data is embedded, so no reconnection is needed.

## Dashboard layout

**KPI tiles (top row)**

| Sheet | KPI | Target | Status shown |
|---|---|---|---|
| T1 Margin | EBITDA margin | 35% | Down 4.8 pts since FY2020 |
| T2 Costs | Operating costs as a share of revenue | 68% | Down 2.0 pts since FY2020 |
| T3 Internet | Internet complaints to the TIO | Under 7,500 | Up 7.8% on FY2023 |

**Visuals**

| Sheet | Title | Shows |
|---|---|---|
| V1 Key tension | Costs fell 6% and complaints fell 66%, except FY2021 | Opex vs TIO complaints, indexed FY2020 = 100 (FY2021: costs −9%, complaints +11%) |
| V2 Margin | Margin fell to 32.8% while revenue held near $23 billion | EBITDA margin, FY2020–FY2024 |
| V3 Benchmark | Complaint rate matches Optus, still behind TPG | TIO complaints per 10,000 services, 2020 vs 2024, by provider |
| V4 Internet | Internet is the only service getting worse in FY2024 | Year-on-year change in complaints by service type (blue = fewer, red = more) |
| V5 Network | Telstra's network edge is in regional and remote areas | Mobile sites by region and provider, as at 31 January of the selected year |
| Data Sources | — | Reference list of publishers, reports and links |

**Filters:** Financial Year, Year, Provider, Service Type, Region, Publisher.

## Data (sheets in `A2_Q1-Q6_Data.xlsx`)

| Sheet | Contents | Used in |
|---|---|---|
| Q1_Telstra_Financials | Revenue, EBITDA, Opex (AUD m), EBITDA margin, Opex-to-revenue, FY2020–FY2024 | T1, T2, V2 |
| Q2_Q3_EBITDA_Comparison | EBITDA by provider, indexed to FY2020 | Supporting data |
| Q4_Mobile_Sites | Mobile sites by year, provider and region (2020–2024) | V5 |
| Q5_Telstra_Cost_vs_Service | Telstra Opex and TIO complaints, both indexed FY2020 = 100 | V1 |
| Q5_TIO_Complaints | TIO complaints by provider and year | Supporting data |
| Q5_CiC_Per10000 | Complaints per 10,000 services in operation, by provider (Apr–Jun quarters) | V3 |
| Q6_Complaints_ServiceType | TIO complaints by provider and service type (Internet, Landline, Mobile, …) | T3, V4 |
| Data_Sources | Source list with links | Data Sources sheet |

## Key definitions

- **EBITDA margin** = EBITDA ÷ Revenue
- **Opex to revenue** = Operating expenses ÷ Revenue
- **Index (FY2020 = 100)** = value ÷ FY2020 value × 100
- **Complaints per 10,000 SIO** = TIO complaints per 10,000 services in operation (from Communications Alliance *Complaints in Context*)
- Financial years run July–June (FY2024 = Jul 2023 – Jun 2024).

## Sources

- Telstra annual reports, via Statista (2025): revenue (810426), EBITDA (810612), operating expenses (810532)
- Telecommunications Industry Ombudsman (TIO) Annual Reports 2019–20 to 2023–24 — https://www.tio.com.au/reports
- ACCC *Mobile Infrastructure Report 2024*, Table 3.1 — https://www.accc.gov.au/system/files/mobile-infrastructure-report-2024.pdf
- Communications Alliance *Complaints in Context* (quarterly)

Full list with links is in the `Data_Sources` sheet.

## Limitations

- TIO complaint counts reflect escalated complaints only, not all customer complaints.
- Complaints-per-10,000 figures use a single quarter (Apr–Jun) per year as a snapshot.
- Mobile site counts are a point-in-time snapshot at 31 January each year.
- KPI targets (35%, 68%, under 7,500) are analyst-set benchmarks for this assignment, not Telstra-published targets.

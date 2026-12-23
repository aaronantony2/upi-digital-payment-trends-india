# upi-digital-payment-trends-india
Exploratory data analysis of NPCI UPI trends, festive seasonality, app market share, and bank tier chargeback rates (2016–2026).
![UPI Dashboard](upi_dashboard.png)

# UPI & Digital Payment Trends in India (2016–2026)

An exploratory data analysis (EDA) of India's Unified Payments Interface (UPI) ecosystem using official NPCI and RBI datasets. This project examines macro transaction growth, Average Ticket Size (ATS) trends, festive seasonality, retail payment rail dominance, app market share shifts, and bank tier chargeback risk.

![UPI & Digital Payment Trends Dashboard](upi_dashboard.png)

---

## Key Findings

### 1. Massive Scale with Stabilising Ticket Sizes
* As of **November 2026**, UPI processed **24,715.00 million** transactions worth **₹31,12,916.56 crore** across **763 live banks** (**+20.76% YoY** volume growth).
* **Average Ticket Size (ATS)** stood at **₹1,259.53** in November 2026, reflecting UPI's transition from larger peer-to-peer transfers to everyday merchant micro-payments.

### 2. Clear Festive & Year-End Seasonality (2018–2026)
* Excluding early launch outliers (2016–2017), average Month-over-Month (MoM) volume growth peaks in **October (+11.88%)** during the festive season and **March (+11.78%)** during financial year-end settlements, followed by **December (+7.94%)**.
* Post-surge cooling typically occurs in **February (-0.67%)** and **April (-1.98%)**.

### 3. Retail Payment Rail Dominance (RBI, October 2026)
* **UPI** accounts for **86.43%** of total retail payment volume (**+23.02% YoY**) and **30.21%** of retail payment value (**+15.59% YoY**).
* **NEFT** leads by retail value at **48.03%** (despite only **3.09%** of volume), while **Credit Cards** grew **+31.84% YoY** in volume (**+14.36% YoY** in value).
* **Debit Cards** declined across both metrics (**-4.18% YoY** volume, **-3.92% YoY** value), and **IMPS** dipped in volume (**-7.05% YoY**) while rising in value (**+18.80% YoY**).

### 4. App Market Share Shifts (2024–2026)
* Based on **17 sampled months** (*Mar, Jun, Sep, Oct, Nov, Dec* for 2024–2025; *Mar, Jun, Sep, Oct, Nov* for 2026), the combined volume share of **PhonePe** and **Google Pay** shifted from **86.14% (2024)** to **78.28% (2026)**:
  * **PhonePe:** 48.54% → 47.20% → 45.84%
  * **Google Pay:** 37.60% → 35.93% → 32.44%
  * **Paytm:** 7.54% → 7.10% → 7.97%
  * **Navi:** 0.75% → 2.35% → 4.55%
  * **super.money:** 0.28% → 1.20% → 1.68%

### 5. Bank Tier Scale vs. Chargeback Risk (2024–2026)
* Among beneficiary banks reporting chargebacks (`Has_Chargebacks = Yes`) across the 17 sampled months, larger traditional banks handle massive volumes with lower dispute rates per 1 lakh transactions:

| Bank Tier | Chargebacks per 1 Lakh Txns | Total Chargebacks | Total Transactions |
| :--- | :---: | :---: | :---: |
| **Tier 1: Large PSU** | 0.67 | 4,56,873 | 68.26B |
| **Tier 2: Large Private** | 0.82 | 17,01,381 | 206.44B |
| **Tier 4: Others & Co-op** | 1.65 | 7,40,128 | 44.82B |
| **Tier 3: Payments / SFB** | 1.88 | 4,50,419 | 23.98B |

---

## Files in This Repository
* `upi_dashboard.png` — Final 3×2 visual summary dashboard.
* `UPI_Dashboard.xlsx` — Excel workbook containing the formatted charts.
* `upi_monthly.csv.xlsx` — Cleaned monthly NPCI UPI product statistics (Apr 2016–Nov 2026, 128 records) with engineered ATS, MoM/YoY growth, and festive flags.
* `rbi_psi.XLSX` — RBI Payment System Indicators snapshot (Oct 2026) comparing UPI against NEFT, IMPS, and cards.
* `upi_apps.xlsx` — App-wise UPI transaction volumes and values (17 sampled months, 2024–2026).
* `upi_banks_clean_2024_2026.xlsx` — Beneficiary bank-wise transactions and chargebacks grouped into 4 institutional tiers (17 sampled months, 2024–2026).

---

## Methodology & Data Notes
* **Unit Standardisation:** NPCI reports volume in millions and value in ₹ crore; RBI reports volume in lakhs and value in ₹ crore. All figures were standardised before comparison.
* **Outlier Handling:** Early launch months (2016–2017) were excluded from the MoM seasonality chart to prevent low-base growth spikes from skewing seasonal averages.
* **Sampling Disclosure:** App-wise and bank-wise analyses reflect **17 sampled months** (*Mar, Jun, Sep–Dec* for 2024–2025 and *Mar, Jun, Sep–Nov* for 2026) rather than full-year cumulative totals.
* **Wholesale vs. Retail:** RTGS is excluded from retail payment share calculations because it is a wholesale/high-value settlement system.

---

## Data Sources
* [NPCI UPI Product Statistics](https://www.npci.org.in/product/upi/product-statistics)
* [NPCI UPI Ecosystem Statistics](https://www.npci.org.in/what-we-do/upi/upi-ecosystem-statistics)
* [RBI Payment System Indicators](https://www.rbi.org.in/Scripts/PSIUserView.aspx)

---

## Tools Used
* **Microsoft Excel** — Data cleaning, standardisation, pivot tables, KPI engineering, and dashboard visualisation.

<p align="center"><img src="assets/banner.svg" alt="Medical Field Team Tracker: Doctor Segmentation, Visit Plans & Target Dashboard" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel"> <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2021-13807A?style=for-the-badge" alt="2021"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Medical Field Team Tracker: Doctor Segmentation, Visit Plans & Target Dashboard

**Excel / Google Sheets | 2021 | Pharmaceutical field sales team**

One shared tracker that shows a team lead, at a glance, which doctors each rep covers, how many planned visits were done, pharmacy stock, and how each rep is doing against target.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

- **Real project (HR Pharma):** a team tracker used by 6 to 10 medical reps across a network of 150+ medical facilities, with 92% customer satisfaction.
- **This demo:** 10 made-up reps, 100 doctors, 10 products and 20 pharmacies, with 278 planned visits and 100 target lines.

### Project details

| | |
|---|---|
| **Role** | Built the tracker as a Senior Medical Representative leading a team of 6 to 10 reps across Suez and Port Said |
| **Company** | HR Pharma, a pharmaceutical company with a multi-product portfolio |
| **Timeline** | Closed in April 2021 (the date is when the last task was done) |
| **What it covers** | A-D doctor segmentation, product and competitor mapping, weekly and monthly visit plans, pharmacy stock and balances, and one team target dashboard |
| **Results** | Used across a network of 150+ medical facilities, with 92% customer satisfaction |

## Contents

[Problem](#the-problem) · [Questions](#questions-this-project-answers) · [Answers](#how-each-question-is-answered) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem

Six to ten medical reps covering a network of 150+ medical facilities in Suez and Port Said each kept doctors, visits and pharmacy stock in their own files. The team lead had no single view of who was covered, which doctors mattered most, or whether the team would reach its monthly target.

## Questions this project answers

1. Which doctors matter most, and how often should each one be visited?
2. Did each rep actually make the visits that were planned?
3. Which pharmacies are about to run out of our products?
4. Is each rep on track for the monthly unit target, and who needs support?
5. How does the whole team look on one page?

## How each question is answered

### 1. Which doctors matter most, and how often should each one be visited?

Every doctor is classed A, B, C or D by importance, and the monthly visit target follows the class by formula: A = 4 visits, B = 3, C = 2, D = 1. Effort goes to the doctors who matter most instead of the easiest ones to reach.

- **This demo:** 100 doctors in 10 specialties and 10 areas, classed 30 A, 28 B, 32 C and 10 D.
- **Where in the sheet:** `Doctors`

### 2. Did each rep actually make the visits that were planned?

The weekly visit plan records every planned visit, the product discussed and whether it was done. The dashboard turns this into a coverage % per rep.

- **This demo:** 217 of 278 planned visits done, 78% coverage, ranging from 68% to 88% by rep.
- **Where in the sheet:** `Visit_Plan` · `Team_Dashboard`

### 3. Which pharmacies are about to run out of our products?

Closing stock is worked out as opening + received - sold for every pharmacy and product, and any closing stock under 5 units is highlighted so the rep acts before the shelf is empty.

- **This demo:** 100 stock lines across 20 pharmacies, 17 of them flagged as low.
- **Where in the sheet:** `Pharmacy_Stock`

### 4. Is each rep on track for the monthly unit target, and who needs support?

Sold units are compared with the monthly target per rep, and any rep under 80% is highlighted for follow-up.

- **This demo:** 2,365 of 3,060 target units sold (77%), with 6 of 10 reps under 80%.
- **Where in the sheet:** `Targets` · `Team_Dashboard`

### 5. How does the whole team look on one page?

One dashboard row per rep, plus a team total: doctors, planned and done visits, coverage %, target units, sold units and achievement %.

- **Real project:** the tracker was used by 6 to 10 reps across 150+ medical facilities, with 92% customer satisfaction.
- **Where in the sheet:** `Team_Dashboard`

## How it works

```mermaid
flowchart LR
    S0["Doctors A-D"] --> H["Team_Dashboard"]
    S1["Visit_Plan"] --> H["Team_Dashboard"]
    S2["Pharmacy_Stock"] --> H["Team_Dashboard"]
    S3["Targets"] --> H["Team_Dashboard"]
    classDef hub fill:#0B2545,color:#fff,stroke:#13807A
    class H hub
```

| Tab / File | What it holds |
|---|---|
| Doctors | Doctor list with specialty, area, rep and A-D segment |
| Products_Competitors | Each product and its main competitors |
| Visit_Plan | Planned and done visits by week |
| Pharmacy_Stock | Opening, received, sold and closing stock per pharmacy |
| Targets | Monthly unit targets per rep and product |
| Team_Dashboard | Visit coverage % and target achievement % per rep and team total |

## Preview

**Team dashboard: coverage and target achievement per rep**

<img src="assets/dashboard.png" alt="Team dashboard: coverage and target achievement per rep" width="100%">

## Walkthrough: every tab in order

The same order the work is done in. All data is made up.

**1. Doctors**

The doctor list with specialty, area, rep and segment (A to D), each as a coloured dropdown, plus the monthly visit target.

<img src="assets/walkthrough/01-doctors.png" alt="1. Doctors" width="100%">

**2. Products and competitors**

Each product with its class and its main competitors.

<img src="assets/walkthrough/02-products-competitors.png" alt="2. Products and competitors" width="100%">

**3. Visit plan**

The weekly plan: which rep visits which doctor, which product is discussed, and whether the visit was done.

<img src="assets/walkthrough/03-visit-plan.png" alt="3. Visit plan" width="100%">

**4. Pharmacy stock**

Opening stock, received, sold and closing stock per pharmacy and product. Low closing stock is highlighted.

<img src="assets/walkthrough/04-pharmacy-stock.png" alt="4. Pharmacy stock" width="100%">

**5. Targets**

Monthly unit targets per rep and product.

<img src="assets/walkthrough/05-targets.png" alt="5. Targets" width="100%">

**6. Team dashboard**

Per rep: doctors, planned and done visits, visit coverage %, target and sold units, and achievement %.

<img src="assets/walkthrough/06-team-dashboard.png" alt="6. Team dashboard" width="100%">

## How I built it

| Step | What I did | Tools |
|:---:|---|---|
| **1** | Built one doctor list and classed every doctor A, B, C or D by importance | Excel / Google Sheets |
| **2** | Set a monthly visit target for each class (A = 4 visits, D = 1) with a formula | IF |
| **3** | Built the weekly visit plan so each rep marks planned and done visits | Data tables, VLOOKUP |
| **4** | Mapped every product to its main competitors | Lookup table |
| **5** | Tracked pharmacy stock: opening + received - sold = closing, with low stock in red | Formulas, conditional formatting |
| **6** | Built a team dashboard that totals visits, coverage and target achievement per rep | SUMIF, COUNTIF, conditional formatting |

## Key formulas

```
Visit target by segment   =IF(F2="A",4,IF(F2="B",3,IF(F2="C",2,1)))
Closing stock             =D2+E2-F2
Visits done per rep       =SUMIF(Visit_Plan!B:B,A2,Visit_Plan!G:G)
Target achievement %      =IF(F2=0,0,G2/F2)
```

## Tools used

`Microsoft Excel` · `Google Sheets` · `VLOOKUP` · `SUMIF / COUNTIF` · `Conditional formatting`

## Try the sample

Download [`sample/field_team_tracker_sample.xlsx`](sample/field_team_tracker_sample.xlsx): 10 reps, 100 doctors, 10 products, 20 pharmacies and 278 planned visits.

## Keywords

`medical rep tracker` · `pharma field force` · `sales territory management` · `doctor segmentation` · `visit plan` · `call planning` · `KPI dashboard` · `target vs achievement` · `pharmacy stock` · `Excel` · `Google Sheets`

## Skill this project added

My first team-wide tracker: segmentation logic, lookups across tabs and one consolidated dashboard.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>

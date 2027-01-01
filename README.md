<p align="center"><img src="assets/banner.svg" alt="Medical Field Team Tracker: Doctor Segmentation, Visit Plans & Target Dashboard" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel"> <img src="https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"> <img src="https://img.shields.io/badge/2021-13807A?style=for-the-badge" alt="2021"> <img src="https://img.shields.io/badge/Demo%20data-6E7781?style=for-the-badge" alt="Demo data"></p>

# Medical Field Team Tracker: Doctor Segmentation, Visit Plans & Target Dashboard

**Excel / Google Sheets | 2021 | Pharmaceutical field sales team**

One shared tracker that shows a team lead, at a glance, which doctors each rep covers, how many planned visits were done, pharmacy stock, and how each rep is doing against target.

> [!NOTE]
> This is a demo rebuilt with **made-up data**. It shows how the real system was designed and built; no client or employer data is included.

### Real project vs this demo

- **Real project (HR Pharma):** a team tracker used by 6 to 10 medical reps across a network of 150+ medical facilities, with 92% customer satisfaction.
- **This demo:** 4 made-up reps, 40 doctors, 3 products and 8 pharmacies.


### Project details

| | |
|---|---|
| **Role** | Built the tracker as a Senior Medical Representative leading a team of 6 to 10 reps across Suez and Port Said |
| **Company** | HR Pharma, a pharmaceutical company with a multi-product portfolio |
| **Timeline** | Closed in April 2021 (the date is when the last task was done) |
| **What it covers** | A-D doctor segmentation, product and competitor mapping, weekly and monthly visit plans, pharmacy stock and balances, and one team target dashboard |
| **Results** | Used across a network of 150+ medical facilities, with 92% customer satisfaction |

## Contents

[Problem](#the-problem-it-solved) · [Before and after](#before-and-after) · [How it works](#how-it-works) · [Preview](#preview) · [Walkthrough](#walkthrough-every-tab-in-order) · [How I built it](#how-i-built-it) · [Key formulas](#key-formulas) · [Try it](#try-the-sample)

## The problem it solved

- Each medical rep kept doctors, visits and pharmacy stock in a separate personal file.
- The team lead could not see coverage or target achievement for the whole team in one place.
- Doctors were not grouped by importance, so visit effort was not planned by priority.

## Before and after

| Before | After |
|---|---|
| Each rep's data sat in a personal file. | One shared tracker for the whole team. |
| No view of team coverage or target achievement. | Coverage and achievement per rep on one page. |
| Visits not planned by doctor importance. | Visit targets set by A-D doctor class. |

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

## Outcome

- The team lead sees coverage and achievement for every rep on one page.
- Reps under 80% of target show in red and reps at 100%+ in green.
- Low pharmacy stock is flagged before it runs out.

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

Download [`sample/field_team_tracker_sample.xlsx`](sample/field_team_tracker_sample.xlsx): 4 reps, 40 doctors, 3 products, 8 pharmacies.

## Skill this project added

My first team-wide tracker: segmentation logic, lookups across tabs and one consolidated dashboard.

---

<p align="center"><b>Elhousain Salah Moustafa</b> · Operations &amp; Data Analytics · <a href="https://www.linkedin.com/in/elhousain-salah-moustafa">LinkedIn</a> · <a href="https://github.com/elhousainsalah">All projects</a></p>

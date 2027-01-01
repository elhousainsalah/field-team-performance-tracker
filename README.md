# Medical Field Team Tracker: Doctor Segmentation, Visit Plans & Target Dashboard

**Excel / Google Sheets | 2021 | Pharmaceutical field sales team**

One shared tracker that shows a team lead, at a glance, which doctors each rep covers, how many planned visits were done, pharmacy stock, and how each rep is doing against target.

> **Note:** This is a demo rebuilt with made-up data. It shows how the real system was designed and built; no client or employer data is included.

## The problem it solved

- Each medical rep kept doctors, visits and pharmacy stock in a separate personal file.
- The team lead could not see coverage or target achievement for the whole team in one place.
- Doctors were not grouped by importance, so visit effort was not planned by priority.

## What's inside

| Tab / File | What it holds |
|---|---|
| Team_Dashboard | Visit coverage % and target achievement % per rep and team total |
| Doctors | Doctor list with specialty, area, rep and A-D segment |
| Visit_Plan | Planned and done visits by week |
| Products_Competitors | Each product and its main competitors |
| Pharmacy_Stock | Opening, received, sold and closing stock per pharmacy |
| Targets | Monthly unit targets per rep and product |

## How I built it

| Step | What I did | Tools |
|---|---|---|
| 1 | Built one doctor list and classed every doctor A, B, C or D by importance | Excel / Google Sheets |
| 2 | Set a monthly visit target for each class (A = 4 visits, D = 1) with a formula | IF |
| 3 | Built the weekly visit plan so each rep marks planned and done visits | Data tables, VLOOKUP |
| 4 | Mapped every product to its main competitors | Lookup table |
| 5 | Tracked pharmacy stock: opening + received - sold = closing, with low stock in red | Formulas, conditional formatting |
| 6 | Built a team dashboard that totals visits, coverage and target achievement per rep | SUMIF, COUNTIF, conditional formatting |

## Result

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

Microsoft Excel, Google Sheets, VLOOKUP, SUMIF / COUNTIF, Conditional formatting

## Try the sample

Download [`sample/field_team_tracker_sample.xlsx`](sample/field_team_tracker_sample.xlsx): 4 reps, 40 doctors, 3 products, 8 pharmacies.

## Skill this project added

My first team-wide tracker: segmentation logic, lookups across tabs and one consolidated dashboard.

# Field Team Performance & Account Tracker

**Excel / Google Sheets | 2021 | Built for a pharmaceutical field sales team**

> This repository is a demo rebuilt with made-up sample data. It shows the design and logic of the real project; no client or employer data is included.

## The problem
A medical field team tracked doctors, visits and pharmacy stock in separate personal files. The team lead could not see, in one place, who covered which doctors, how many planned visits were done, or how each rep was doing against target.

## What the tracker does
- Segments doctors into **A, B, C and D** classes and sets a monthly visit target for each class (A = 4 visits, D = 1).
- Holds each rep's **weekly and monthly visit plan** and marks which visits were done.
- Maps each product to its **main competitors**.
- Tracks **pharmacy stock**: opening stock, received, sold and closing stock, with low stock highlighted.
- Rolls everything up into a **team dashboard**: visit coverage and target achievement per rep and for the whole team.

## Sheet structure
| Tab | Purpose |
|---|---|
| Team_Dashboard | Coverage % and achievement % per rep and team total |
| Doctors | Doctor list with specialty, area, rep and A-D segment |
| Visit_Plan | Planned and done visits by week |
| Products_Competitors | Product-to-competitor mapping |
| Pharmacy_Stock | Stock movement per pharmacy and product |
| Targets | Monthly unit targets per rep and product |

## Key formulas
```
Visit target by segment   =IF(F2="A",4,IF(F2="B",3,IF(F2="C",2,1)))
Segment lookup            =VLOOKUP(C2,Doctors!$A:$F,6,FALSE)
Closing stock             =D2+E2-F2
Visits done per rep       =SUMIF(Visit_Plan!B:B,A2,Visit_Plan!G:G)
Target achievement %      =IF(F2=0,0,G2/F2)
```
Conditional formatting highlights achievement under 80% in red and 100%+ in green, and closing stock under 5 units in red.

## Sample file
[`sample/field_team_tracker_sample.xlsx`](sample/field_team_tracker_sample.xlsx): 4 reps, 40 doctors, 3 products, 8 pharmacies.

## Skill this project added
My first team-wide tracker: segmentation logic, lookups across tabs and a consolidated dashboard in Excel and Google Sheets.

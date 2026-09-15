## 📥 Get your copy

Prerequisites: a Google account and a basic understanding of powerlifting and RPE.

1. Open the [Google Sheets template](https://docs.google.com/spreadsheets/d/1cMEQfgsgYV3C5RC8sq0Xvccz4UgO5aT8dhn19qVybdU/edit?usp=sharing).
2. Click **File > Make a copy**.

The template is shared read-only: your copy belongs to your Google account, and nobody else can see the data you enter.

## ⚙️ Week 1 setup

| What | Where |
| --- | --- |
| Current e1RM of the squat, bench press, deadlift, pull-ups and dips | MAXs section, cells C3 to C7 |
| Belt weight (for weighted pull-ups and dips) | cell A10 |
| Bodyweight of each session | column A (A12, A22, A32, A42, A52) |

For pull-ups and dips, the MAX is the **total** weight: bodyweight plus added weight. If you do not know your MAXs, estimate them conservatively.

## 🔁 Every session

Before the session, plan each exercise:

| Column | Content | Example |
| --- | --- | --- |
| B | Label: `sq`, `bn`, `dl`, `pu`, `dp` or `ac` | `sq` |
| C | Day (optional, visual reference only) | Mon |
| D | Exercise name | Squat Volume |
| E / F | Sets / reps | 3 / 4 |
| G | Planned RPE | 7 |

The planned load (**Eload**, column H) is computed automatically.

After the session, log what you did:

| Column | Content | Example |
| --- | --- | --- |
| J | Reload: actual load, or only the added weight for pull-ups and dips | 110 |
| K | Actual RPE | 7.5 |

The e1RM (column M), the fatigue index, the weekly averages and the charts update automatically.

## ⚠️ Rules

* ✅ Enter the bodyweight of the session when you do pull-ups or dips: it is part of their e1RM.
* ✅ For pull-ups and dips, enter **only the added weight** in Reload.
* ❌ Never rename the week sheets: the "Suivi e1RM" sheet reads them by name.
* ❌ Do not edit the formulas of the calculated columns.
* ❌ Do not copy the average e1RM to the MAXs of the next week: it is automatic.

Missed a session? Leave its rows empty: the averages ignore them.

## 🔄 After the 10 weeks

Make a copy of the finished spreadsheet, delete the Reload and actual RPE of every week, and enter your new MAXs (the average e1RMs of week 10) in week 1.

## 📖 Full documentation

The user guides detail every column, the analysis of the charts and a FAQ:

* [User guide (English)](https://github.com/BnRomain/tracker-powerlifting/blob/main/docs/user-guide.md)
* [Guide d'utilisation (French)](https://github.com/BnRomain/tracker-powerlifting/blob/main/docs/user-guide-fr.md)

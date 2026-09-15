This page explains the calculations of a week sheet. The examples come from the sample week of the template (screenshot in the [README](https://github.com/BnRomain/tracker-powerlifting#-preview)).

## 📐 1. The RPE chart

**RPE** (Rate of Perceived Exertion) rates the difficulty of a set from 5 to 10: an RPE of 8 means that 2 more reps were possible.

The RPE chart gives, for a number of reps and an RPE, the percentage of the one-rep max that the set represents. An excerpt of the chart used by the template:

| Reps | RPE 7 | RPE 7.5 | RPE 8 | RPE 8.5 | RPE 9 | RPE 9.5 | RPE 10 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 89.2 % | 90.7 % | 92.2 % | 93.9 % | 95.5 % | 97.8 % | 100 % |
| 2 | 86.3 % | 87.8 % | 89.2 % | 90.7 % | 92.2 % | 93.9 % | 95.5 % |
| 3 | 83.7 % | 85.0 % | 86.3 % | 87.8 % | 89.2 % | 90.7 % | 92.2 % |
| 4 | 81.1 % | 82.4 % | 83.7 % | 85.0 % | 86.3 % | 87.8 % | 89.2 % |
| 5 | 78.6 % | 79.9 % | 81.1 % | 82.4 % | 83.7 % | 85.0 % | 86.3 % |
| 6 | 76.2 % | 77.4 % | 78.6 % | 79.9 % | 81.1 % | 82.4 % | 83.7 % |

The same chart is used twice: with the **planned** RPE to compute the load to use, and with the **actual** RPE to estimate the e1RM.

## 🎯 2. Planned load (Eload)

The planned load is the reference MAX of the lift multiplied by the percentage of the chart for the planned reps and RPE, rounded to the nearest 2.5 kg to match gym plates.

**Example** (bench press, Tuesday): MAX 89 kg, 3 × 3 @ RPE 8.

```text
89 × 86.3 % = 76.8 kg  →  Eload 77.5 kg
```

For **pull-ups and dips**, the percentage is applied to the total MAX (bodyweight included), then the bodyweight of the session and the belt weight are subtracted: the Eload is the weight to hang on the belt.

**Example** (weighted pull-ups, Monday): MAX 115 kg, bodyweight 74 kg, belt 0.5 kg, 3 × 3 @ RPE 8.5.

```text
115 × 87.8 % - 74 - 0.5 = 26.5 kg  →  Eload 27.5 kg
```

Accessory exercises (`ac`) have no reference MAX, so no Eload.

## 📊 3. Estimated one-rep max (e1RM)

Once the set is logged, the actual load (Reload) is divided by the percentage of the chart for the reps and the **actual** RPE:

```excel
=IF(OR(B12="pu",B12="dp"),((J12+A12)*100)/L12,(J12*100)/L12)
```

For pull-ups and dips, the bodyweight (column A) and the belt weight (cell A10, left out of the formula above for readability) are added to the load.

**Examples** from the sample week:

| Set | Calculation | e1RM |
| --- | --- | --- |
| Bench press, 3 × 3 at 80 kg, actual RPE 8.5 | 80 / 87.8 % | 91.1 kg |
| Pull-ups, 3 × 3 with 25 kg, actual RPE 7 | (25 + 74 + 0.5) / 83.7 % | 118.9 kg |

## 🔥 4. Fatigue index

```excel
=IF(AND(K11<>"",ISNUMBER(K11)),K11-E11,"")
```

The fatigue index is the difference between the actual RPE and the planned RPE of a set: +0.5 for the bench press example above (8.5 - 8), -1.5 for the pull-ups (7 - 8.5). The sheet also computes its weekly average.

| Index | Meaning |
| --- | --- |
| below -1 | excellent form: the intensity can go up |
| -0.5 to +0.5 | on plan |
| +0.5 to +1 | slight fatigue: watch recovery |
| above +1 | significant fatigue: consider a deload |

## 📈 5. Weekly average e1RM and progress

For each lift, the sheet averages the e1RMs of the week and ignores the sets that were not logged:

```excel
=ROUND(ArrayFormula(IFERROR(AVERAGE(IF($B$11:$B$57="sq",
IF(ISNUMBER($M$11:$M$57),$M$11:$M$57))),"")),1)
```

* The **progress** is the difference between this average and the reference MAX of the week, green when positive and red otherwise. It is only meaningful once the week is over: before any squat is logged, the squat progress shows minus the whole MAX.
* The average e1RM automatically becomes the **reference MAX of the next week sheet**.

## ⚖️ 6. Bodyweight, tonnage and reps

* The bodyweight is entered at each session; its weekly average ignores empty cells.
* The **tonnage** of a lift is the sum of load × sets × reps over the week, and the **reps** chart sums the reps. Both are shown for the squat, the bench press and the deadlift.

## 🗓️ 7. Multi-week tracking

The "Suivi e1RM" sheet reads the average e1RMs and the average bodyweight of every week sheet **by the name of the sheet**, and draws the SBD total, the pull-ups and dips e1RM and the bodyweight over the 10 weeks. This is why the week sheets must never be renamed.

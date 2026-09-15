## 📌 Context

I built PowerLift Tracker for my own powerlifting training, and I used it a lot to follow my performance on the squat, the bench press and the deadlift.

Sharing it on GitHub was also my **first project on the platform**: a way to learn the basics, such as a repository, Markdown documentation, issues and the wiki.

The tracker is a **Google Sheets template**. Anyone can make a copy of it and use it without installing anything.

## 🎯 Goals

As a powerlifter, I needed a tool to:

* plan sessions precisely: loads, sets, reps and RPE;
* track the progression of the main lifts, week after week;
* adjust the planned loads automatically from the actual performance;
* detect accumulated fatigue to manage recovery.

Existing apps lacked customization, and did not account for details such as the bodyweight in weighted pull-ups and dips.

## 🧭 General principle

The tracker works in a loop over a 10-week block, one sheet per week:

```text
Reference MAXs of week N
          ↓
Planned sets: sets × reps @ RPE
          ↓
Eload = MAX × RPE chart percentage, rounded to 2.5 kg
          ↓
Logged sets: Reload and actual RPE
          ↓
e1RM = Reload / RPE chart percentage
Fatigue index = actual RPE - planned RPE
          ↓
Weekly average e1RM
          ↓
Reference MAXs of week N + 1
```

Because the MAXs of a week come from the average e1RM of the previous week, the loads follow the real form of the lifter, without any copy-paste between weeks. Using the average rather than the best set keeps the approach conservative.

The details of each step are on the [How it works](How-It-Works) page.

## 🏋️ Tracked lifts

| Label | Lift | Particularity |
| --- | --- | --- |
| `sq` | Squat | main lift |
| `bn` | Bench press | main lift |
| `dl` | Deadlift | main lift |
| `pu` | Weighted pull-ups | bodyweight and belt weight included |
| `dp` | Weighted dips | bodyweight and belt weight included |
| `ac` | Accessories | no Eload, not tracked from week to week |

## 📚 Technologies

### Google Sheets

The whole tracker only uses built-in features: formulas (`ARRAYFORMULA`, `AVERAGEIF`, nested `IF`, `IFERROR`, `ISNUMBER`), data validation for the exercise labels, conditional formatting and charts.

### Markdown and GitHub

The user guides (English and French), the README and this wiki are written in Markdown and versioned on GitHub.

### GitHub Actions, Dependabot and CodeQL

The repository was later extended with continuous integration, automation and security tools, described on the [CI/CD & automation](CI-CD-and-Automation) page.

## 🔭 Ideas for the future

The README lists the ideas for future versions, for example a React + Firebase web app, a progress predictor, a comparison with strength standards or a deload suggestion based on the fatigue index.

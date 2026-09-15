# PowerLift Tracker

Welcome to the wiki of **PowerLift Tracker**, a powerlifting tracker built on Google Sheets.

The tracker estimates the e1RM of each set from the RPE chart, plans the loads from it, updates the reference MAXs every week from the actual performance and measures the accumulated fatigue, over a 10-week block.

**[Get the template](https://docs.google.com/spreadsheets/d/1cMEQfgsgYV3C5RC8sq0Xvccz4UgO5aT8dhn19qVybdU/edit?usp=sharing)**

## 🎯 What the tracker does

* plans the loads of the squat, bench press, deadlift, weighted pull-ups and dips from the RPE chart;
* estimates the e1RM of every logged set;
* updates the reference MAXs every week from the average e1RM, without any copy-paste;
* computes a fatigue index, the weekly tonnage and the weekly reps;
* draws the progression of the lifts and of the bodyweight over the 10 weeks.

## 🛠️ Technologies

* **Google Sheets**: formulas, data validation, conditional formatting and charts
* **Markdown** for the user guides and this wiki
* **GitHub Actions**, **Dependabot** and **CodeQL** for the automation of the repository

## 📖 Wiki pages

* **[Project overview](Project-Overview)**: context, goals and general principle.
* **[How it works](How-It-Works)**: the RPE chart and every calculation, with examples.
* **[Getting started](Getting-Started)**: copy the template and fill in your first week.
* **[CI/CD & automation](CI-CD-and-Automation)**: GitHub Actions, Dependabot, CodeQL, security and community standards.

## 📚 User guides

The complete user guides, with screenshots and a FAQ, live in the repository:

* [User guide (English)](https://github.com/BnRomain/tracker-powerlifting/blob/main/docs/user-guide.md)
* [Guide d'utilisation (French)](https://github.com/BnRomain/tracker-powerlifting/blob/main/docs/user-guide-fr.md)

## 👤 About

I created this tracker for my own powerlifting training and shared it on GitHub as my first project on the platform, to learn the basics.

The repository then became a place to practice CI/CD, automation and software security, with the same setup as my [jpeg-compression](https://github.com/BnRomain/jpeg-compression) project.

## 🤝 Contributing

Contributions are welcome: see the [contributing guide](https://github.com/BnRomain/tracker-powerlifting/blob/main/CONTRIBUTING.md). The project is released under the [MIT License](https://github.com/BnRomain/tracker-powerlifting/blob/main/LICENSE).

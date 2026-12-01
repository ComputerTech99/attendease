<div align="center">

# AttendEase

**Know exactly how many classes you can skip, and how many you can't.**

A 75% attendance planner for college students. No sign-up, no install, works offline in the browser.

[**Live site**](https://computertech99.github.io/attendease/) · [**Demo video**](https://computertech99.github.io/attendease/assets/demo.mp4)

![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-16A34A?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222222?style=flat-square&logo=github&logoColor=white)

Built for the **Computational Thinking as an Engineering Mindset** activity (IPS, Jain Deemed-to-be University).

</div>

---

## Problem

Colleges require students to keep at least 75% attendance in every subject. Students track this by hand or not at all, and often discover too late that they are short and cannot sit the exam. AttendEase tells each student, subject by subject:

- their current attendance percentage
- how many classes they can still skip and stay at or above the target, or
- how many classes in a row they must attend to get back to the target.

## Features

- Add, edit and delete subjects (classes held, classes attended)
- Change the required percentage (default 75%)
- Status per subject: Safe, Borderline or At risk, with a progress bar and a marker at the target
- "What if I miss N more?" preview before skipping a class
- Overall attendance and counts of safe and at-risk subjects
- "+ Attended today" / "+ Missed today" buttons to update a subject after each class
- Status legend, plus a red alert listing every subject below the target
- "Copy summary" copies all subjects as text to send to a mentor or parents
- Input checks (empty name, negative numbers, attended greater than held)
- Data saved in the browser (localStorage); dark mode; works on phones

## Algorithm

```
INPUT held, attended, target
pct ← attended / held × 100
IF pct ≥ target THEN
    canSkip ← 0
    WHILE attended / (held + canSkip + 1) × 100 ≥ target
        canSkip ← canSkip + 1
    OUTPUT "You can skip canSkip classes"
ELSE
    mustAttend ← 0
    WHILE (attended + mustAttend) / (held + mustAttend) × 100 < target
        mustAttend ← mustAttend + 1
    OUTPUT "Attend the next mustAttend classes"
END IF
```

## Run locally

```bash
git clone https://github.com/ComputerTech99/attendease.git
cd attendease
open index.html        # or double-click it; any modern browser works
```

No build step, no dependencies and no server. Everything lives in a single `index.html`.

## Tech

| Concern | Choice |
| :--- | :--- |
| App | One `index.html` with inline HTML, CSS and vanilla JavaScript |
| Storage | Browser `localStorage`; nothing is sent to a server |
| Hosting | GitHub Pages |

## Author

Built by [Ojash Kumar Gupta](https://ojashkgupta.online).

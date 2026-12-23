# Credence — Attendance Tracker

A free attendance percentage calculator and tracker. **No login, account, password, or personal details are required.** Anyone can open Credence and calculate overall or subject-wise attendance.

## Use the tracker

Open the live project: [Credence attendance tracker](https://credence012.netlify.app/).

Open `index.html`, or serve the project folder locally and open the shown address:

```powershell
python -m http.server 5500
```

Then visit `http://localhost:5500`. The app works in the browser and does not need an API or database.

Enter classes attended and classes conducted to see your attendance percentage. You can also enter “No Attendance” slots, which are excluded from the calculation. Choose the 75% or 76% target to see your bunk budget or the number of consecutive classes needed to recover.

## Features

- Overall attendance percentage, with NA slots excluded from the total.
- 75% and 76% target options, bunk budget, and recovery calculation.
- Subject-wise attendance, risk indicators, and progress bars.
- Weekly timetable, day bunk simulation, and attend or bunk planning.
- Local PDF attendance and timetable import with an editable review.
- Local report archive with version history.
- Automatic browser storage for tracker data and reports.
- Reset control to clear tracker data.

Tracker values and report files stay in the current browser on the current device. They are not synced between browsers or devices. Clearing browser site data can remove saved information; download report files you need to keep.

## Project structure

```text
index.html       Redirects to the tracker
dashboard.html   Attendance tracker interface
app.js           Attendance math, tracker UI, and local persistence
style.css        Responsive visual styles
pdf-import.js    Browser-side PDF extraction and review
scripts/         Static asset build scripts
```

Run `npm run build` to prepare the static files for Netlify. The build bundles the PDF.js assets used for local PDF import.

## Attendance math

Let `P` be classes attended, `T` classes conducted, `N` no-attendance slots, `E = T − N`, and `t` the selected target (0.75 or 0.76).

| Result | Formula |
|---|---|
| Attendance percentage | `P / E × 100` |
| Classes you can skip while staying at target | `floor((P − t × E) / t)` |
| Consecutive classes needed to recover | `ceil((t × E − P) / (1 − t))` |

The percentage is shown as “—” when the effective total is zero. Inputs are treated as non-negative whole numbers, and NA slots cannot exceed the total.

## License

MIT

# Re7la for Study — Gamified Study Hub

Re7la for Study is a lightweight, Arabic-first study planner designed to make a semester-long study routine easier to organize and more rewarding to follow. It brings a weekly study schedule, a full monthly calendar for appointments and academic events, subject and lecture tracking, personal grade records, extra tasks, reminders, and a points-based rewards store into one responsive page.

The central idea is to turn a large academic workload into visible, manageable steps. Students can plan their week, mark work as complete, see progress by subject, and exchange earned points for timed breaks. The interface is in Arabic and uses a right-to-left layout, while course names and selected labels can remain in English.

## What the App Helps You Do

- Plan a recurring week with five study days and two free days.
- Add appointments, lectures, sections, and quizzes to a separate monthly calendar.
- Keep track of which subject sessions and lectures are complete.
- Add extra assignments and organize them by day, subject, and priority.
- Review weekly progress for one subject at a time.
- Record coursework marks in a personal grade sheet.
- Write and save personal study notes on a separate Notes page.
- Earn points for completed study sessions and tasks.
- Spend points on entertainment breaks with a countdown timer and daily limits.
- See outstanding sessions, tasks, and lectures from the notifications panel.

## Main Areas

### Dashboard and Weekly Calendar

The dashboard contains a Saturday-to-Friday calendar and detailed day cards. Use the calendar controls to move between weeks or return to the current week. The current date is highlighted automatically, including when the page remains open across midnight.

The weekly schedule starts with five study days and two free days. Subject assignments can be shuffled for the study days, and the calendar can be pushed to update the schedule. Marking a session complete updates its visual state and awards the relevant points.

Completion records are isolated by calendar week. Moving to a previous or future week shows that week's own sessions and tasks rather than reusing completion marks from another week.

### Full Calendar

The separate Calendar page provides a month view with Saturday-to-Friday weeks. Add, edit, or delete personal appointments, lectures, sections, and quizzes, with optional times, locations, and details. Dates with events are marked in the calendar, and selecting a date shows its agenda. Open the page directly with the `#calendar` URL fragment.

### Subjects and Lectures

The app includes five configurable academic subjects. Each subject has a list of 20 lectures that can be individually marked complete or incomplete. A subject progress indicator and overall lecture progress make it easy to see how much of the material remains.

Lecture progress is saved locally. Completing or uncompleting a lecture triggers a motivational SweetAlert message.

### My Sheet

Each subject has its own My Sheet grade record with fields for:

- Attendance
- Quiz 1
- Quiz 2
- Midterm
- Projects

The displayed total is calculated from the entered marks. Grade values are stored locally and remain associated with their subject.

### Week Summary

The Week Summary page is organized by subject. Select a subject to view its completed lectures, lecture progress percentage, completed scheduled sessions, and completed extra tasks. This avoids combining all subjects into a single subject-level report.

The page also includes an overall weekly completion indicator based on scheduled study sessions and extra tasks.

### Notes

The Notes page lets students save titled notes such as plans for what to study tomorrow. Notes are stored locally in the browser, can be opened directly with the `#notes` URL fragment, and can be deleted when no longer needed.

### Rewards Store

The Rewards Store has a separate page with the available point balance, total points earned, total points spent, and points history. Students can redeem points for configured entertainment activities.

Each reward can have a duration, point cost, and daily-use limit. Starting a reward activates a countdown timer; the timer can be paused or ended early. Reward settings and usage are stored in the browser.

### Notifications

The notification bell summarizes incomplete work, including:

- Unfinished sessions in the displayed week, with past sessions identified as overdue.
- Extra tasks that have not been completed.
- Remaining lectures for each subject.

The notification count and list update as work is completed and when the current day changes.

## Points and Motivation

Completing a scheduled subject session awards points based on the subject. Extra tasks award points according to their selected priority. Unmarking completed work reverses the associated points, so the point balance stays consistent with the completion state.

Motivational SweetAlert messages are used for important actions such as completing a lecture or task and finishing a timed reward.

## Data and Privacy

The app does not require an account or a backend service. Its study plan, calendar events, notes, subjects, completed sessions, tasks, lecture progress, My Sheet grades, point balance, rewards, and timer state are saved in the browser's `localStorage`.

This means the data is specific to the browser and device being used. Clearing browser storage or switching browsers/devices may remove or make the saved data unavailable. The application does not currently synchronize records between devices.

## Technology

- HTML5
- CSS with Tailwind CSS utility classes
- Vanilla JavaScript
- Font Awesome icons
- SweetAlert2 dialogs
- Browser `localStorage`

Tailwind CSS, Font Awesome, SweetAlert2, and the Cairo/Inter fonts are loaded from external CDNs, so an internet connection is needed for those assets.

## Run Locally

No build step or package installation is required. Open `Gamified Study Hub.html` in a modern browser, or serve the project directory locally:

```bash
python -m http.server 4173
```

Then visit:

```text
http://127.0.0.1:4173/Gamified%20Study%20Hub.html
```

## Project Structure

```text
Gamified Study Hub/
├── Gamified Study Hub.html   # Application markup, styles, and client-side logic
└── README.md                 # Project overview and usage guide
```

## Intended Use

Re7la for Study is a personal productivity and motivation tool. It helps students keep a visible record of their own study routine; it is not a learning management system, does not deliver course materials, and does not submit grades or attendance to an educational institution.

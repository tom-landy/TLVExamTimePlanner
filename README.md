# TLV Exam Calendar

A single static page (`public/index.html`) for planning ESP and OSP exam tasks across a 1–8 week timetable.

## Features

- **Exam & view controls:** Switch between ESP and OSP, compare **Standard**, **Extra**, or **Both** side by side, and set the first Monday, number of weeks, and Mon–Fri hours.
- **Built-in exam rules:** Task times default to the exam spec and extra time is calculated automatically (+25%, excluding exempt portions). Reading time is scheduled on the first open day, breaks (11:10–11:25) and lunch (13:35–14:15) stay free, and 10-minute buffers are applied between sessions.
- **Live scheduling:** The timetable recalculates on every change. Each task starts on a later day than the previous one finished (when showing **Both**, the next task waits until both groups have finished).
- **Students & 1-to-1 scheduling:** Set the number of students, assessors, and changeover gap (minutes) to auto-block full days right after each milestone task — **Presentation** (30m, after Task 1.4) and **Discussion** (30m, after Task 2.1) for ESP, and **Presentation** (15m, after Task 3) for OSP.
- **Closed days & late-stay overrides:** Mark individual dates as **Closed** (bank holidays, trips) directly on the calendar; tasks and 1-to-1 days automatically flow around them. Opt out of extra-time late stays (up to 60 minutes past early finishes, up to 16:30) with `×` and restore them from the sidebar.
- **Saved locally:** Settings, student count, custom task times, closed dates, and late-stay choices are stored in browser `localStorage` on the same device.
- **Print & export:** Print an overview plus one week per page (A4 landscape), or download a Word (`.doc`) schedule including active notes and warnings.

## Run locally

Open `public/index.html` in any modern browser. No build step or server is required.

## Deploy on Render

`render.yaml` defines a Render Blueprint for a static site that publishes `./public`.
In Render: **New > Blueprint**, select this repository, and apply.

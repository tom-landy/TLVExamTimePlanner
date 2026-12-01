# TLV Exam Calendar

A single static page (`public/index.html`) for planning ESP and OSP exam tasks across a 1–8 week timetable.

## Features

- **Exam & view controls:** Switch between ESP and OSP, compare **Standard**, **Extra**, or **Both** side by side, and set the first Monday, number of weeks, and Mon–Fri hours.
- **Built-in exam rules:** Task times default to the exam spec and extra time is calculated automatically (+25%, excluding exempt portions). Reading time is scheduled on the first open day, breaks (11:10–11:25) and lunch (13:35–14:15) stay free, and 10-minute buffers are applied between sessions.
- **Live scheduling:** The timetable recalculates on every change. Each task starts on a later day than the previous one finished (when showing **Both**, the next task waits until both groups have finished).
- **Late stays for extra time:** When a day ends before 16:30 and an extra-time task has up to 60 minutes remaining, it can finish with a late stay; click `×` on a late-stay block to opt out and restore it later from the sidebar.
- **Closed & presentation days:** Mark individual dates as **Closed** (bank holidays, trips) or **Pres.** directly on the calendar. Presentation days take effect after the milestone task completes (Task 1.4 for ESP, Task 3 for OSP) and can be managed from the sidebar.
- **Saved locally:** Settings, custom task times, marked dates, and late-stay choices are stored in browser `localStorage` on the same device.
- **Print & export:** Print an overview plus one week per page (A4 landscape), or download a Word (`.doc`) schedule including active notes and warnings.

## Run locally

Open `public/index.html` in any modern browser. No build step or server is required.

## Deploy on Render

`render.yaml` defines a Render Blueprint for a static site that publishes `./public`.
In Render: **New > Blueprint**, select this repository, and apply.

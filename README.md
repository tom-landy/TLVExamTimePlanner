# TLV Exam Calendar

A single static page (`public/index.html`) for planning ESP and OSP exam tasks across a multi-week timetable.

- Set the exam, first Monday, number of weeks and weekly hours.
- Task times default to the exam spec; extra time is worked out automatically (+25%, minus the parts that do not extend).
- The schedule recalculates as you change anything. Each task starts on a later day than the previous one finished.
- Mark individual dates as Closed (bank holidays, trips) or as presentation days from the calendar.
- Settings are saved in the browser, so the plan is still there next time on the same machine.
- Print the calendar (A4 landscape, one week per page) or download the schedule as a Word file.

## Run locally

Open `public/index.html` in a browser. No build or server needed.

## Deploy on Render

`render.yaml` is a Blueprint for a free static site that publishes `public/`.
In Render: New > Blueprint, pick this repo, apply.

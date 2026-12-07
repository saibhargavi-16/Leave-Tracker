LeaveTracker – Leave Management Portal

A role-based web application for managing employee leave. Employees can apply for leave, track balances, and view history, while admins approve or reject requests and manage holidays and leave quotas. It is built with vanilla HTML, CSS, and JavaScript and needs no backend. All data is stored in the browser's localStorage.

Features
Employee
Dashboard: view leave balances (sick, casual, vacation, academic) and recent requests
Apply for leave: choose a leave type and dates, add a reason, attach a document for academic leave, or save the request as a draft
Leave history: browse and filter past requests with their status
Holiday calendar: monthly calendar and list of Indian national holidays
Admin
Pending requests: approve or reject employee leave requests
Holiday management: add holidays to the calendar
Quota management: adjust leave quotas for employees
Leave policy logic
Different leave rules by employee type: full-time, intern, and trainee
Full-time employees get an annual quota. Interns and trainees accrue leave monthly.
Leave beyond the available balance is converted to Loss of Pay (LOP), with LOP tracked per year
Unused leave carries forward to the next year up to a fixed cap (5 days)
Business-day calculation that skips weekends and national holidays
Validation for advance notice and document requirements on certain leave types
Tech Stack
Layer	Technology
Structure	HTML5
Styling	CSS3
Logic	JavaScript (ES6, OOP, DOM manipulation)
Storage	Browser localStorage
Icons	Font Awesome

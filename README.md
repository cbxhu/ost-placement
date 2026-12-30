# TalentDesk — OST Placement assignment

A recruiter-facing applicant management dashboard built as a no-build, single-page web application.

## Run
Open `index.html` in a modern browser, or serve the repository root with any static web host. No package install or build step is required.

## Features
- Overview metrics and candidate pipeline distribution
- Applicant table with name, experience, current company, designation, location, CTC, tenure, reason for change and status
- Search, status/experience filters and sorting
- Candidate profile modal
- Add applicant and manage status (New, Shortlisted, On hold, Rejected, Scheduled)
- Interview scheduling with date, time and round; upcoming interview list and calendar view
- Reports and CSV export
- Settings page with sample-data reset
- Responsive layout for desktop and mobile
- Client-side navigation: opening views and using dashboard actions does not navigate/reload the document
- Service-worker app-shell caching: after the first successful online load, the dashboard shell can reopen offline; navigation is network-first with cached fallback, and same-origin static resources are cached

## Persistence
Candidate changes are saved to browser `localStorage` and survive page reloads in the same browser profile on the same device. A service worker caches the app shell and same-origin static resources after the first successful online visit, allowing the dashboard shell to reopen offline. This is a standalone sample assignment: local changes are not synchronized between reviewers/devices and there is no shared backend. Browser storage can still be cleared by the user/browser, and private browsing or browser policies may restrict persistence.

## Sample data
All 12 applicant records and the example interview records are fictional and illustrative. Do not use them as real applicant records.

## Validation
GitHub Actions workflow `.github/workflows/validate.yml` checks the embedded JavaScript syntax and key SPA/persistence features on pushes to `main`.

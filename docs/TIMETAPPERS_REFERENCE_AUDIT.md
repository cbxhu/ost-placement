# TimeTappers — product and UX reference audit

**Reference URL:** https://timetappers.com/  
**Reviewed:** 30 December 2026  
**Purpose:** Understand the hiring organisation's public product and user journeys so the OST Placement/TalentDesk assignment can be redesigned with the right context. This is a reference brief, not a visual template to copy.

## Important framing

TimeTappers is the product context for the hiring organisation. The public website is being used as a product-knowledge reference and a future redesign target. Its current implementation should not be treated as the quality bar. The assignment dashboard should demonstrate stronger information architecture, usability, visual hierarchy, accessibility and interaction design.

This review is based on publicly indexed page content and page structure. It is **not** a pixel-level visual audit: the initial browser-readable homepage returned a loading shell, so exact colours, typography, spacing, responsive breakpoints and animation behaviour have not been verified. Do not invent those details.

## Product understanding

TimeTappers combines two related community services:

1. **Employee referrals / job discovery**
   - Candidates browse roles at companies where community members work.
   - Job listings show the company, role, location, job family/field, experience level and the number of members who may refer.
   - Candidates can open a role, view potential referrers and send a referral request.
   - A candidate profile and CV help produce a personalised job board and matching.
   - Members can choose whether to receive referral requests; referrers can accept or decline.

2. **Live learning sessions / events**
   - Members host small-group sessions about practical work and interview topics.
   - Visitors browse sessions, inspect details, enrol, and receive joining details/reminders.
   - Sessions can be free or paid, with seat availability and event status.
   - Members can request presenter access and publish sessions.

## Public pages reviewed

| Page | What it communicates |
|---|---|
| [Homepage](https://timetappers.com/) | Combined discovery entry point for roles, companies, referral opportunities and upcoming sessions. |
| [Jobs](https://timetappers.com/jobs) | Search and browse roles, company directory, role categories, level filters and referral availability. |
| [How it works](https://timetappers.com/how-it-works) | Explains the session and referral journeys, plus FAQs and trust/process details. |
| [For-you jobs](https://timetappers.com/jobs/for-you) | Personalised job discovery concept and session discovery. |
| [Event creation](https://timetappers.com/event/create) | Publicly indexed route associated with creating/posting an event; full signed-in workflow not verified. |
| [Example job detail](https://timetappers.com/jobs/ux-cx-designer-bangalore-gurgaon-noida-hyderabad-chennai-at-optum-6b0e22bc04de0bcb561549fb) | Job detail page with role, employer, location, level, category, date, description, responsibilities and skills. |

## Main user journeys to understand

### Candidate seeking a referral
1. Discover roles by title, skill, company, city, field or experience level.
2. Narrow the results and compare opportunities.
3. Open a role and understand fit, location and requirements.
4. Identify members at the company who can refer.
5. Send a concise referral request with CV/context.
6. Track the response and avoid duplicate simultaneous requests for the same role/company.

### Member acting as a referrer
1. Receive a referral request.
2. Review the candidate's profile, CV and fit for the role.
3. Accept or decline the request.
4. If accepted, pass the candidate's CV to the hiring team with the member's name.
5. Manage referral availability/preferences.

### Learner attending a session
1. Discover a session relevant to a skill, role or interview goal.
2. Check presenter, description, date/time, price and available seats.
3. Enrol and receive the joining details/reminders.
4. Join the live session and ask questions.

### Presenter creating a session
1. Obtain presenter access.
2. Create and describe an event.
3. Set date/time, capacity and any price.
4. Manage enrolments and deliver the session.

## UX risks and opportunities to investigate in the eventual redesign

These are design hypotheses based on the amount and arrangement of information visible in the indexed content, not claims that every issue has been confirmed in a live usability test.

- **Two core value propositions compete for attention.** Job referrals and live sessions are both important. Their entry points should be clearly distinguished while still feeling like one coherent product.
- **Homepage information density is high.** Search, role categories, company counts, job cards and event cards appear in one long discovery experience. Stronger hierarchy, progressive disclosure and clear section transitions could reduce cognitive load.
- **Job comparison needs consistency.** Standardise the order and visual weight of title, company, location, experience, category and referral availability. Make the referral signal easy to compare without overwhelming the job title.
- **Filters need clear state and recovery.** Search, location, remote-only, experience and field filters should show active selections, result counts, removable chips and a one-step reset.
- **Referral availability is a key differentiator.** Make it prominent and unambiguous, but distinguish “members work here” from “members are currently accepting requests”.
- **Referral requests are trust-sensitive.** Clearly explain what information is shared, what happens after sending, whether a request is pending, and why duplicate requests are blocked.
- **Event cards need decision-ready metadata.** Date/time, timezone, presenter, price/free status, seat availability and past/upcoming state should be easy to scan.
- **Personalisation should be transparent.** Explain why a role is recommended and let users adjust profile/field/location preferences.
- **Long pages need navigation support.** Use clear section headings, sensible sticky controls where helpful, and preserve filter/scroll state when opening and returning from a detail page.
- **Accessibility and comfort must be deliberate.** Verify readable type, comfortable contrast, visible keyboard focus, reduced-motion support, touch target size, form labels and status communication.
- **Mobile needs a first-class interaction model.** Filters, role cards, event cards and detail views should be designed for narrow screens rather than merely compressed.

## Design principles for the OST Placement/TalentDesk work

1. Design for the reviewer's task first: understand a candidate, compare evidence, decide, and take the next action.
2. Prioritise calm, readable surfaces over decoration. Avoid harsh white, excessive gradients, dense borders and unnecessary shadows.
3. Use consistent component patterns and predictable action placement.
4. Show progressive detail: summary first, full candidate information when requested.
5. Make statuses and next actions explicit; never rely on colour alone.
6. Keep interactions fast and preserve reviewer context when switching views.
7. Support light and dark themes with comfortable contrast and a saved preference.
8. Build responsive layouts with deliberate mobile navigation and touch-friendly controls.
9. Use motion only to clarify state changes; respect reduced-motion preferences.
10. Treat TimeTappers as product context, not as a template to clone. The final design should be a considered improvement, not a reskin.

## What remains to verify before the final product redesign

- Capture the live homepage, jobs listing, job detail, event listing/detail and signed-in account screens at desktop and mobile sizes.
- Verify actual navigation, filter behaviour, empty/loading/error states and return paths.
- Inspect account/profile, referral request and presenter workflows where authentication is required.
- Conduct a short task-based review with representative candidate and referrer tasks.
- Convert verified findings into prioritised design requirements before making any claims about visual defects.

## Source links

- https://timetappers.com/
- https://timetappers.com/jobs
- https://timetappers.com/how-it-works
- https://timetappers.com/jobs/for-you
- https://timetappers.com/event/create
- https://timetappers.com/jobs/ux-cx-designer-bangalore-gurgaon-noida-hyderabad-chennai-at-optum-6b0e22bc04de0bcb561549fb

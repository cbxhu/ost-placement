# TalentDesk — design system

## Product context
A recruiter workspace for reviewing and moving applicants through a hiring pipeline. The primary job is fast, accurate candidate evaluation with enough context to make a decision without opening every profile.

## Visual direction
- Calm, precise B2B SaaS interface.
- Light neutral canvas, white working surfaces, restrained indigo action color.
- Compact, information-dense table balanced with generous page-level spacing.
- Avoid decorative gradients, glass effects, excessive cards, and loud status colors.
- Desktop-first data table with deliberate horizontal scrolling on narrow screens.

## Tokens
- Canvas: #F6F7FB
- Surface: #FFFFFF
- Primary text: #172033
- Secondary text: #778198
- Borders: #E8EBF2
- Primary action: #4358D8
- Primary tint: #EEF0FF
- Positive: #16845B
- Warning / hold: #A96A12
- Destructive: #C04450
- Radius: 8–13px
- Typography: DM Sans for interface text; Manrope for prominent headings and metric values.

## Information architecture
- Sidebar: Overview, Applicants, Interviews, Calendar, Reports; Settings and Help below.
- Main page: page title and primary action, pipeline metrics, search/filter/sort toolbar, applicant table.
- Candidate profile: identity, current role, experience, company, location, CTC, tenure, reason for change, status.
- Applicant actions: Shortlist, On hold, Reject, Schedule interview.

## Interaction rules
- Search matches name, role, company, and location.
- Filters compose with search; sorting changes only the visible result order.
- Status changes update pipeline metrics immediately.
- Scheduling requires a date and time and records the selected interview round.
- Destructive actions must be visually distinguishable and status changes must be explicit.
- Forms validate required fields and provide concise feedback.
- Empty search/filter results must have a clear empty state.

## Sample data
All candidate records are fictional and illustrative. Never replace them with real applicant data without explicit user-provided source data.

## Responsive behavior
- Desktop: persistent left sidebar and wide applicant table.
- Tablet: narrower sidebar and two-column metrics.
- Mobile: hide sidebar, stack page controls and metrics, keep the table horizontally scrollable rather than compressing or hiding required fields.

## Validation checklist
- All assignment fields are visible in the table or candidate profile.
- Every requested applicant action is functional.
- Search, filters, and sorting work together.
- Metric counts match the underlying candidate statuses.
- Add-applicant flow validates required fields.
- Schedule flow requires date and time.
- No real candidate data or external integrations are implied by the prototype.

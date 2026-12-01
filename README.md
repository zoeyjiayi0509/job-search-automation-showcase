# Automated Job Search System

Portfolio case study — a self-running pipeline that scans, verifies, tailors and
tracks a full job search, built to keep every application honest, deduplicated
and verifiable.

**Live page:** https://automated-job-search-case-study.racingoleander32.chatgpt.site/

**GitHub Pages:** https://zoeyjiayi0509.github.io/job-search-automation-showcase/

## Two views, one link

The showcase is one page with two views, switched in place from the toggle
at the top (no second URL, no page reload):

- **Job-seeker view** (default) — scan, verify, tailor and track every
  application from one board.
- **Recruiter view** — screen candidates against fixed criteria (work
  experience, salary, VEVO work rights, background checks) with every verdict
  explained. Eight fictional sample candidates only; all screening results
  are simulated. The recruiter view used to be a separate page
  (`recruiter-view.html`); it is now merged into `index.html`.

## Snapshot — 1 December 2026

| Measure | Value |
|---|---|
| Roles tracked | 297 |
| — Considering | 198 |
| — Applied | 96 |
| — Interviews in progress | 3 |
| Applications logged 27 Nov – 1 Dec 2026 | 65 |
| Companies on file | 559 |
| Employer careers pages verified with a direct URL | 462 |

Roles by category: Business & Data Analysis 167, Operations & Administration 75,
Logistics 38, AI Automation 17.

Companies list: main list 500, candidates under review 29, excluded
(New Zealand) 30.

## How it works

1. **Scan.** Daily scans across SEEK, Indeed and LinkedIn, plus
   recruitment-agency sites and a verified list of 500+ employer careers pages.
   Remote boards are covered too. Each scan is deduplicated against the board
   before anything new is added.
2. **Verify.** Every role is checked before it reaches the board: a direct link
   to the ad, salary, location and closing date. No-salary ads are listed only
   with a labelled external salary reference. Roles that require a driver's
   licence or a security clearance are skipped.
3. **Tailor & apply.** One customised resume and one separate cover letter per
   role, checked against a standing rule set before anything is submitted.
   Every file attached to the board is verified by content hash before it
   counts as filed.
4. **Track.** Ten-minute syncs keep the board, the record files and nine
   overview spaces in step. Email and platform watches catch replies, views
   and rejections. Rejections are removed from the board and logged with the
   reason. Expired roles are removed the same way.

## Automation workflow

An eight-step pipeline runs every role from discovery to follow-up. Steps that
run fully automatically are discovery, deduplication and verification, document
preparation and checking, synchronisation, employer-activity watches, and
clearing closed opportunities. Two steps need a person's decision or
confirmation: confirming the documents before submission, and starting the flow
from a board card's Apply button. Automation does the scanning, checking and
syncing; no application is ever submitted without confirmation.

## Explore the board

The live page has tabbed panels for the funnel (Considering 198, Applied 96,
Interview 3), the category breakdown, and the companies list, plus a filter for
the example entries by status. A What-if slider is included as a separate panel
clearly labelled "Modelled — not real"; it only shifts roles between Considering
and Applied and invents no conversion rates or outcomes. The verified snapshot
is kept separately as "Real snapshot — live board totals on 1 December 2026".

## Verification discipline

- **Direct ad link, always.** Every role needs a link to the ad page itself,
  never a search page.
- **Verify before reporting.** Worker and sync reports are re-checked against
  live sources and the actual stored bytes before anything is acted on or
  reported.
- **Attachments by hash.** A file counts as filed only when the stored copy's
  hash matches the source.
- **Label the source.** Ad-stated salary and external salary references are
  never mixed up.
- **One change, one place.** A manual edit in any overview space syncs back to
  the records, so a later sync never overwrites it.

## Privacy

Company names are anonymised in this showcase; statuses and role types are
real. No personal information is published here — no name, email, phone,
address, date of birth, visa details or salary expectations. Figures are live
board totals on the snapshot date.

## Files

- `index.html` — the complete showcase page (single self-contained file, no
  external images or scripts). Holds both views: the job-seeker view and the
  recruiter view, switched in place from the toggle at the top. The page's
  only download is Download PDF.
- `data/stats.json` — the verified snapshot figures behind the page.

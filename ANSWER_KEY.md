# Brightleaf Supply Co — SEO Test Fixture: Answer Key

Maps every row of `SEO_Audit_Checklist_Standard.xlsx` to where the issue is planted in this site.
Numbers match the `Sl No` column in the "SEO Checklist" tab.

| # | Check | Severity | Location | What's planted | Expected result |
|---|---|---|---|---|---|
| 1 | H1 – Duplicate Content | Warning | `index.html` + `about.html` | Both pages use the exact H1 "Quality Supplies for Every Job" | Fail (duplicate count = 1) |
| 2 | H1 – Length | Warning | `diy-renovation-tips.html` | H1 is 98 characters | Fail (> 70) |
| 3 | H2 – Duplicate Content | Warning | `diy-renovation-tips.html` | "Getting Started" H2 appears twice on the same page | Fail |
| 4 | H2 – Missing | Warning | `services.html` | Full page of body copy, zero H2 tags | Fail |
| 5 | H2 – Length | Warning | `diy-renovation-tips.html` | Second H2 is 91 characters | Fail (> 70) |
| 6 | Image Alt Text – Missing/Empty | Issue | `about.html` | `<img src="images/team.jpg">` has no `alt` attribute at all | Fail |
| 7 | Image Alt Text – Length | Warning | `diy-renovation-tips.html` | `diy-tools.jpg` alt text is 141 characters, keyword-stuffed | Fail (> 125) |
| 8 | Image File Size | Warning | `diy-renovation-tips.html` | `images/diy-tools.jpg` is ~2.2 MB | Fail (> 100 KB) |
| 9 | Image Size Attributes | Issue | `about.html` | `team.jpg` has no `width`/`height` | Fail |
| 10 | Canonical Tag – Missing | Issue | `index.html` | No `<link rel="canonical">` anywhere in `<head>` | Fail |
| 11 | Canonical Tag – Unresolved | Issue | `services.html` | Canonical points to `old-services-page-removed.html`, which doesn't exist (404) | Fail |
| 12 | Content Readability | Warning | `services.html` | Dense, jargon-heavy paragraph — measured Flesch Reading Ease ≈ **-53** | Fail (< 60) |
| 13 | Noindex Directive | Issue | `about.html` | `<meta name="robots" content="noindex">` on a normal, real content page | Fail (flag for manual review — not on the allow-list) |
| 14 | Meta Description – Length | Warning | `index.html` (missing → 0 chars) and `diy-renovation-tips.html` (213 chars) | One page has no description at all; the other overshoots the upper limit | Both Fail |
| 15 | Meta Description – Pixel Width | Warning | Same two pages as #14 | Rendered pixel width is 0 (missing) and well over ~920px | Both Fail |
| 16 | Page Title – Minimum Length | Warning | `index.html` | Title is `"Brightleaf"` — 10 characters | Fail (< 30) |
| 17 | Page Title – Minimum Pixel Width | Warning | `index.html` | Same short title | Fail (< 285px) |
| 18 | Page Title – Maximum Length | Warning | `about.html` | Title is 92 characters | Fail (> 60) |
| 19 | Page Title – Maximum Pixel Width | Warning | `about.html` | Same long title | Fail (> 600px) |
| 20 | URL Contains Spaces | Issue | `our services.html` | Literal space in the filename/URL | Fail |
| 21 | URL Length | Warning | `commercial-grade-galvanized-steel-brackets-and-heavy-duty-fasteners-for-large-scale-construction-and-industrial-projects.html` | Full URL is 162 characters | Fail (> 115) |
| 22 | URL Contains Non-ASCII Characters | Issue | `señor-hardware-deals.html` | `ñ` in the filename/URL | Fail |

## Pages with no deliberate issues (controls)
- `index.html`'s hero image (`hero.jpg`): correct alt text, correct `width`/`height`, 12 KB — should **Pass** every image check.
- All pages otherwise use clean HTML structure so a scanner has real signal to separate true positives from false positives.

## Notes
- Canonical/URL values assume the site is served from `https://brightleafsupply.example.com/`. If you host this fixture elsewhere, update the `<link rel="canonical">` hrefs to match, or the "unresolved" and "length" checks will point at the wrong domain.
- `old-services-page-removed.html` is intentionally **not** included in this fixture — its absence is what makes the canonical on `services.html` unresolved.

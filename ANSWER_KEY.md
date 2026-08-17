# Cedar Ridge Outdoor Gear — SEO Test Fixture #2: Answer Key

A second, independent ground-truth site for `SEO_Audit_Checklist_Standard.xlsx`, built with
different pages, wording, and value combinations than the Brightleaf Supply Co fixture — useful
for confirming a scanner generalizes rather than overfitting to one corpus. Numbers match the
`Sl No` column in the "SEO Checklist" tab.

| # | Check | Severity | Location | What's planted | Expected result |
|---|---|---|---|---|---|
| 1 | H1 – Duplicate Content | Warning | `index.html` + `shop.html` | Both use the exact H1 "Gear Up for Your Next Adventure" | Fail |
| 2 | H1 – Length | Warning | `about.html` | H1 is 95 characters | Fail (> 70) |
| 3 | H2 – Duplicate Content | Warning | `packing-guide.html` | "Before You Go" H2 appears twice | Fail |
| 4 | H2 – Missing | Warning | `shop.html` | Full page of body copy, zero H2 tags | Fail |
| 5 | H2 – Length | Warning | `packing-guide.html` | Middle H2 is 82 characters | Fail (> 70) |
| 6 | Image Alt Text – Missing/Empty | Issue | `about.html` | `team.jpg` has no `alt` attribute at all | Fail |
| 7 | Image Alt Text – Length | Warning | `packing-guide.html` | `backpack-checklist.jpg` alt is 139 characters, keyword-stuffed | Fail (> 125) |
| 8 | Image File Size | Warning | `packing-guide.html` | `images/backpack-checklist.jpg` is ~2.2 MB | Fail (> 100 KB) |
| 9 | Image Size Attributes | Issue | `shop.html` | `shop-hero.jpg` has `alt` but no `width`/`height` | Fail |
| 10 | Canonical Tag – Missing | Issue | `index.html` | No `<link rel="canonical">` in `<head>` | Fail |
| 11 | Canonical Tag – Unresolved | Issue | `shop.html` | Canonical points to `shop-legacy-catalog.html`, which doesn't exist (404) | Fail |
| 12 | Content Readability | Warning | `about.html` | Dense jargon paragraph — measured Flesch Reading Ease ≈ **-98** | Fail (< 60) |
| 13 | Noindex Directive | Issue | `packing-guide.html` | `<meta name="robots" content="noindex">` on real content | Fail (flag for manual review) |
| 14 | Meta Description – Length | Warning | `index.html` (missing → 0 chars) and `packing-guide.html` (195 chars) | One missing, one over the upper limit | Both Fail |
| 15 | Meta Description – Pixel Width | Warning | Same two pages as #14 | 0px and well over ~920px | Both Fail |
| 16 | Page Title – Min Length | Warning | `index.html` | Title is `"Cedar Ridge"` — 12 characters | Fail (< 30) |
| 17 | Page Title – Min Pixel Width | Warning | `index.html` | Same short title | Fail (< 285px) |
| 18 | Page Title – Max Length | Warning | `about.html` | Title is 96 characters | Fail (> 60) |
| 19 | Page Title – Max Pixel Width | Warning | `about.html` | Same long title | Fail (> 600px) |
| 20 | URL Contains Spaces | Issue | `trail maps.html` | Literal space in filename/URL | Fail |
| 21 | URL Length | Warning | `ultralight-backpacking-tents-sleeping-bags-and-cooking-systems-for-thru-hikers-and-weekend-adventurers.html` | Full URL is 142 characters | Fail (> 115) |
| 22 | URL Contains Non-ASCII Characters | Issue | `río-canyon-expedition-bundle.html` | `í` in filename/URL | Fail |

## Controls (should Pass, not Fail)
- **`images/divider.png`** on `index.html` and `about.html`: a purely decorative divider
  graphic with `alt=""` set intentionally, plus correct `width`/`height`. This is the
  **correct** way to mark a decorative image — a scanner should treat this as a Pass on
  check #6, not lump it in with the genuinely missing `alt` on `about.html`'s team photo.
  If your scanner can't tell an explicit `alt=""` apart from a missing `alt` attribute
  entirely, this pair of images is the test for that.
- `about.html`'s canonical, and every title/description on pages not listed above, are
  within range — no issue there.

## Notes
- Canonical/URL values assume the site is served from `https://cedarridgegear.example.com/`.
  Update the hrefs if you host this fixture elsewhere.
- `shop-legacy-catalog.html` is intentionally **not** included — its absence is what makes
  `shop.html`'s canonical unresolved.

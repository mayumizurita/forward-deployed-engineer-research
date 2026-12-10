# Portfolio Improve

**Started December 9, 2026.** A classmate reviews my portfolio without coaching, I make a meaningful change, and they retry the same task. Builds on [Build A/B](./build.md).

## Links

| What | Link |
| --- | --- |
| Version B: home page + separate pages | [mayumizurita.github.io/portfolio/](https://mayumizurita.github.io/portfolio/) |
| Version A: one long page | [mayumizurita.github.io/portfolio/one-page.html](https://mayumizurita.github.io/portfolio/one-page.html) |
| Repository | [github.com/mayumizurita/portfolio](https://github.com/mayumizurita/portfolio) |
| Peer review issue | [Portfolio issue #1](https://github.com/mayumizurita/portfolio/issues/1) |

## 1. Peer review (no coaching)

**Task given** (same in both versions): name my target role; find both case studies, my contribution, my résumé, both profiles (LinkedIn and GitHub) and all three repositories.

| Field | Result |
| --- | --- |
| Reviewer and date | Jit (Jit380), December 9, 2026 |
| Device | Laptop |
| Named the target role? | Yes, in both versions, but only found it in the About section; asked for it in the introduction |
| Found both case studies and my contribution? | Found both case studies and live/code links; my FixWise part is still "coming soon" (labeled In progress) |
| Found résumé, both profiles, all three repositories? | Yes; résumé from the nav and download button, profiles in the header; this portfolio's code only in the footer |
| Where they looked first / hesitated | Started with Version A; hesitated on the target role (About section) and on this site's code (footer) |
| Which version they'd use and why | Version A, "for quickly reviewing a candidate"; said B is organized and useful for exploring each project |

**Swap:** I reviewed Jit's portfolio in return, with the same task, on a laptop on December 10, 2026: [issue #12 on Jit's repository](https://github.com/Jit380/is117005-portfolio-research/issues/12).

| What I found | My suggestion |
| --- | --- |
| Target role names two fields, not a specific job | Name one target role or posting |
| Résumé only through "Request my résumé" (GitHub sign-in) | Add a public résumé PDF or download link |
| AutoClarity has no finished / in-progress label | Add a status label |
| Portfolio code only in the footer; button order differs between cards | Put the code link near the top and keep buttons in the same order |

## 2. Chosen layout

**Version B (home page + separate pages).** I chose B because separate pages keep each project organized and easy to explore, and the header gets a recruiter anywhere in one click. Jit preferred A for a quick scan, so my change below puts the key facts at the top of B's home page.

## 3. Meaningful change

| Feedback (quote or issue link) | What I changed | Commit |
| --- | --- | --- |
| "I would move your target role into the introduction" ([issue #1](https://github.com/mayumizurita/portfolio/issues/1)) | Added a **Target role: Forward Deployed Engineer intern at Pace** line right under my intro, linked to the posting, in both versions | [842c3df](https://github.com/mayumizurita/portfolio/commit/842c3df) |
| "make the portfolio source code more accessible without requiring the reader to scroll to the footer" | Added a **This site's code** link next to LinkedIn and GitHub at the top of both versions | [842c3df](https://github.com/mayumizurita/portfolio/commit/842c3df) |
| "update your individual contribution to FixWise" | Done December 10: added my live FixWise site, both versions, my part and my three merged AutoClarity fixes, and marked the case study **Finished** | [Portfolio commits](https://github.com/mayumizurita/portfolio/commits/main) |

## 4. Retry

| Field | Result |
| --- | --- |
| Same task, same reviewer, date | Jit, December 10, 2026 ([reply on issue #1](https://github.com/mayumizurita/portfolio/issues/1)) |
| Did the change fix the problem? | Yes. Jit said the target role is "much clearer" in the intro and the code link near my profiles is easier to find. Jit still preferred A at first, but said B's separate case-study pages keep the information organized and "addresses my original concerns." |

## 5. Final checks

Audit by the AI on December 9, 2026, before the review:

- **Links:** every link on both versions and all pages was collected (13 outside links). All GitHub repositories exist and are public; the Cotton Fold record anchor (`SPEC.md#build-ab`) exists; the Pace posting was open when rechecked on December 9.
- **Images:** all 24 images on both versions load.
- **Layout:** 41 automated checks (39 before the change) pass on both versions (keyboard, 375 px phone width, accessibility scan, required links).
- **Dates and claims fixed:** the FixWise quote now says "about $780", matching the team research (the screenshot's sample shows $760 before tax); "team of 4" was removed because the team record uses placeholder names. Still to confirm: whether Cotton Fold should say "Finished" while its own Improve stage is open.
- **Privacy:** no phone number or personal email on the site; the full career reflection stays in Canvas.
- **Group work:** FixWise is labeled **Finished**. On December 10 I replaced "coming soon" with my live FixWise site, both versions, my part, and links to my three fixes for AutoClarity, our team's shared product, which Jit merged on December 10. The outside-student test is still open; I will update the same case-study page if it changes anything.

[Build A/B](./build.md) · [Portfolio plan](./plan.md) · [Back to overview](./index.md)

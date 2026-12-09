# Portfolio Build A/B

**Built December 9, 2026** from the [Portfolio plan](./plan.md). Two working versions of the same portfolio, with the same content, published on GitHub Pages.

## Links

| What | Link |
| --- | --- |
| **Version B:** home page + separate pages (planned choice) | [mayumizurita.github.io/portfolio/](https://mayumizurita.github.io/portfolio/) |
| **Version A:** one long page | [mayumizurita.github.io/portfolio/one-page.html](https://mayumizurita.github.io/portfolio/one-page.html) |
| Repository | [github.com/mayumizurita/portfolio](https://github.com/mayumizurita/portfolio) |
| Setup | [README → Run it](https://github.com/mayumizurita/portfolio#run-it): `npm ci`, `npm run dev`; `npm run build` then `npm run check` runs every check |
| Classmate test | [Issue #1 on the portfolio repository](https://github.com/mayumizurita/portfolio/issues/1) |

## Brand brief

- **Reader:** an internship recruiter or engineer skimming for a couple of minutes, often on a phone.
- **Three words a recruiter should leave with:** professional, understanding (of information systems), educated.
- **Archetype:** Sage, meaning clear explanations before claims.
- **Look (redesigned December 9 after my review):** navy #1B2A4A and warm coral #E8735A on a warm off-white #FBF7F3; Poppins headings and Inter text; no boxed sections, short text and open space. I asked for this because the first build looked AI-made: too many boxes, too much text, too crowded.
- **Honest persuasion:** *authority* comes from real projects with working links and checks, not from calling myself an expert. *Reciprocity* comes from short case studies and process notes offered before asking for contact.

## What stays the same and what changes

- **Same in both:** every word, image and link. Both versions read one content file (`src/content.js`) and use the same components (`ProjectCard`, `CaseStudy`, `Resume` …). Both have a navy header with LinkedIn, GitHub and résumé icons, a one-line intro, "Selected work" with large screenshots, an About section below it with the target role, and a contact section. How the site was made is one line in the footer, with details here.
- **Changes:** Version B has a header with Home · About · Projects · Résumé. Projects opens a Projects page, and each project opens its own page. Navigation uses one piece of React **state** (the current page), and the screen is drawn from it. Version A keeps the intro, work, About and résumé on one scrolling page with jump links; only the case studies open as their own pages (changed December 9 at my request, so readers don't scroll past everything to reach project details).

## Professor's portfolio checklist

| Item | Where |
| --- | --- |
| Introduction: study, interests, next opportunity | Home intro and About (both) |
| T-shirt case study: working site, repository, choices, checks | Cotton Fold case study |
| Group case study: site/repository, actual contribution | FixWise case study, labeled **In progress**; my contribution is **Pending** until my second version is done |
| Portfolio source | Header, footer and contact links to the portfolio repository |
| GitHub, LinkedIn, readable résumé | Header icons, About, Résumé page and PDF (public version without phone or email) |
| Contact and review | LinkedIn message; classmate test in issue #1, retest in Improve |

## What I built and how AI helped

| | |
| --- | --- |
| **Me** | Chose the target role and the Pace task that shapes the site; chose home page + separate pages; picked the three words, the About section, the header icons and more images (from my professor's guidance); wrote the introduction; reviewed the first build and chose the redesign (fewer boxes and words, Poppins + Inter, navy and coral); supplied the résumé; created the GitHub repository and turned on Pages. |
| **AI (Claude)** | Wrote the React code for both versions, the About draft (from my résumé), the automated checks and this record. Took screenshots of my projects for the cards. |
| **Not done yet** | My photo (placeholder "MZ" for now); FixWise contribution; editing the AI-drafted About text. |

## Check results

Automated checks run by the AI on December 9, 2026 in Chromium against the built site (`npm run check`). The GitHub Actions workflow reruns them before every publish.

| Check (from the Plan) | Version A | Version B |
| --- | --- | --- |
| Intro names major, school and internship goal | Pass | Pass |
| Target role and Pace task shown | Pass | Pass |
| T-shirt case study reachable in one click | Pass | Pass |
| FixWise labeled in progress, contribution pending | Pass | Pass |
| Résumé reachable from navigation; no phone or email on the site | Pass | Pass |
| LinkedIn, GitHub, all 3 repositories and résumé PDF linked | Pass | Pass |
| Résumé PDF loads | Pass | Pass |
| Keyboard: skip link first, then Tab through links in order | Pass | Pass |
| Accessibility scan (axe, WCAG 2.1 AA) | Pass | Pass |
| No page errors | Pass | Pass |
| Phone 375 px: no sideways scrolling; name and intro on the first screen | Pass | Pass |
| Phone: FixWise code link visible in its case study | Pass | Pass |

Published site opened in a browser on December 9: both versions load, all images show, the résumé PDF opens. A passing accessibility scan is not full accessibility proof.

**Classmate test (no coaching):** *Pending.* Task in [issue #1](https://github.com/mayumizurita/portfolio/issues/1): find both projects, my part and my résumé, then open my profiles and code, in both versions.

## Provisional choice

**Version B (home page + separate pages)**, as planned. A recruiter can open just the project they care about, and each page is short on a phone. *To confirm after the classmate test.*

[Portfolio plan](./plan.md) · [Back to overview](./index.md)

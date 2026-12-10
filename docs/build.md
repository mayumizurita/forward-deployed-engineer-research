# Portfolio Build A/B

**Built December 9, 2026** from the [Portfolio plan](./plan.md). Two working versions of the same portfolio, with the same content, published on GitHub Pages.

## Links

| What | Link |
| --- | --- |
| **Version B:** home page + separate pages (final choice) | [mayumizurita.github.io/portfolio/](https://mayumizurita.github.io/portfolio/) |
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

- **Same in both:** every word, image and link. Both versions read one content file (`src/content.js`) and use the same components (`ProjectRow`, `CaseStudy`, `Resume` …). Both have a navy header with LinkedIn, GitHub and résumé icons; a hero with my headshot, one-line intro, **Download résumé (PDF)** and LinkedIn/GitHub links; a quiet skills strip; **Featured Projects** with large screenshots, a Finished/In progress badge, who-did-what tags and **Live site** / **View code** buttons; an About section with my photo at work and the target role; a **Get in touch** section; and a navy footer with my name, the year and profile icons.
- **Changes:** Version B has a header with Home · About · Projects · Résumé. Projects opens a Projects page, and each project opens its own page. Navigation uses one piece of React **state** (the current page), and the screen is drawn from it. Version A keeps the intro, work, About and résumé on one scrolling page with jump links; only the case studies open as their own pages (changed December 9 at my request, so readers don't scroll past everything to reach project details).

## Professor's portfolio checklist

| Item | Where |
| --- | --- |
| Introduction: study, interests, next opportunity | Home intro and About (both) |
| T-shirt case study: working site, repository, choices, checks | Cotton Fold case study |
| Group case study: site/repository, actual contribution | FixWise case study, labeled **In progress**; my contribution is **Pending** until my second version is done. *Updated December 10: now labeled **Finished**, with my part filled in (see [Improve](./improve.md)).* |
| Portfolio source | Header, footer and contact links to the portfolio repository |
| GitHub, LinkedIn, readable résumé | Header icons, About, Résumé page and PDF (public version without phone or email) |
| Contact and review | **Get in touch** section (LinkedIn message, or a public GitHub issue for site feedback); classmate test in issue #1, retest in Improve |

## What I built and how AI helped

| | |
| --- | --- |
| **Me** | Chose the target role and the Pace task that shapes the site; chose home page + separate pages; picked the three words, the About section, the header icons and more images (from my professor's guidance); wrote the introduction; supplied my résumé, headshot and work photo; reviewed the first build and chose the redesign (fewer boxes and words, Poppins + Inter, navy and coral); asked for the Projects page, separate case-study pages in Version A, the Get in touch section (modeled on my professor's site), the skills strip, badges, buttons, footer and the "Featured Projects" heading; created the GitHub repository and turned on Pages. |
| **AI (Claude)** | Wrote the React code for both versions, the About and Get in touch drafts (I approved them), the automated checks and this record. Took screenshots of my projects, cropped and compressed my photos. |
| **Not done yet** | FixWise contribution (my second version is in progress). |

## Check results

Automated checks run by the AI on December 9, 2026 in Chromium against the built site (`npm run check`, 39 checks). The GitHub Actions workflow reruns them before every publish, so a failing check blocks the update.

| Check (from the Plan) | Version A | Version B |
| --- | --- | --- |
| Intro names major, school and class year | Pass | Pass |
| Target role and Pace task shown | Pass | Pass |
| T-shirt case study opens as its own page | Pass | Pass |
| FixWise labeled in progress, my part "coming soon" | Pass | Pass |
| Header **Projects** opens a Projects page; FixWise opens from it | — | Pass |
| Résumé reachable from navigation; no phone or email on the site | Pass | Pass |
| Every project: status badge, who-did-what tags, Live site and View code | Pass | Pass |
| Hero: LinkedIn and GitHub links, Download résumé (PDF); skills strip shown | Pass | Pass |
| Get in touch links to LinkedIn and GitHub issues | Pass | Pass |
| Footer: name, year, LinkedIn and GitHub icons | Pass | Pass |
| LinkedIn, GitHub, all 3 repositories and résumé PDF linked; PDF loads | Pass | Pass |
| Keyboard: skip link first, then Tab through links in order | Pass | Pass |
| Accessibility scan (axe, WCAG 2.1 AA) | Pass | Pass |
| No page errors | Pass | Pass |
| Phone 375 px: no sideways scrolling; name and intro on the first screen | Pass | Pass |
| Phone: FixWise "View code" visible in its case study | Pass | Pass |

Published site opened in a browser on December 9 after each update: both versions load, all images (including my headshot and work photo) show, the résumé PDF opens. A passing accessibility scan is not full accessibility proof.

**Classmate test (no coaching):** Done by Jit (Jit380) on a laptop, December 9, 2026, in [issue #1](https://github.com/mayumizurita/portfolio/issues/1). Jit finished all six tasks in both versions without help. Both times Jit found my target role only in the About section, found the portfolio's code only in the footer, and saw that my FixWise part is still "coming soon". Jit preferred Version A for quickly scanning a candidate, and said Version B is organized and useful for exploring each project.

## Final choice

**Version B (home page + separate pages).** I chose B because separate pages keep each project organized and easy to explore, and the header gets a recruiter anywhere in one click. My classmate preferred A for a quick scan, so in [Improve](./improve.md) I moved the target role and the site's code link to the top of the home page, which gives B the quick overview Jit wanted.

**Next:** [Portfolio Improve](./improve.md).

[Portfolio plan](./plan.md) · [Back to overview](./index.md)

# Portfolio plan

**Draft · December 9, 2026.** How I will build my portfolio site, based on this research. Items marked *To do* still need my input.

## Role, reader and goal

| | |
| --- | --- |
| **Target role** | [Pace · Forward Deployed Engineer, Intern](./jobs/pace-intern.md) (NYC, on-site, summer). Still open on December 9, 2026. |
| **Reader** | A Pace recruiter or engineer who has about two minutes, often on a phone. |
| **Goal** | Show that I can understand a customer's problem, build something that works for them, and check that it works. |
| **Task that shapes the site** | From the Pace posting: *"Work with customers to understand their operations."* Every case study opens with the customer and their problem before showing code. |

## Two layouts compared

| | A · One long page | B · Home page + case-study pages |
| --- | --- | --- |
| How it works | All sections stacked: intro, projects, résumé, contact | Short home page with project cards; each card opens its own case study |
| Good for | Quick scrolling | A reader who wants depth on one project; direct links to share |
| Weak on | Long on a phone; hard to link to one project | One extra click |
| **Choice** | | **B.** Each case study needs room for problem → build → check → change, and a recruiter can open just the one that interests them. |

## Tools compared

| | Plain HTML, CSS and JavaScript | React with Vite |
| --- | --- | --- |
| Strengths | Nothing to install; fast; what I used for the T-shirt store | Reusable components (one `ProjectCard` for every project); matches what I learned from the React documentary |
| Costs | Repeating the same card markup on each page | Build step; more to learn |
| **Choice** | | **React with Vite**, published on GitHub Pages from a new repository. |

## Look and impression

Clean and professional: white background, one dark text color, one accent color, plenty of space, and a readable system font. **Impression:** organized and trustworthy, like someone a customer would be comfortable working with. Each case study uses the same four headings (Problem · What I built · How I checked it · What changed) so a reader always knows where to look.

## User stories and checks

| # | Story | Check |
| --- | --- | --- |
| 1 | As a recruiter, I want to see the target role and what I can do within the first screen, so I can decide whether to keep reading. | On a phone, the role and a one-line summary are visible without scrolling. |
| 2 | As a recruiter, I want to open the T-shirt store case study and try the live store, so I can see a working project. | On a phone, reach the live store from the home page in two taps or fewer. Choose size M, quantity 2: the total shows **$56.00**. Place the demo order: a confirmation with a reference like `CF-YYYYMMDD-XXXX` appears. Reload: the same reference and $56.00 are still in order history. *(Revised after classmate feedback, see below.)* |
| 3 | As a teammate's reader, I want to find what I built in the FixWise group project and open the code on a phone. | On a phone, open the FixWise case study, find "My contribution," and open the repository. The page says the project is in progress. |
| 4 | As a hiring engineer, I want links to my GitHub, LinkedIn and all three repositories in one place. | Every link opens the right page: [GitHub](https://github.com/mayumizurita), [LinkedIn](https://www.linkedin.com/in/mayumi-zurita-6a15633a8/), [T-shirt repo](https://github.com/mayumizurita/is117brand_studio), [FixWise repo](https://github.com/mayumizurita/fixwise-car-repair-research), portfolio repo. |
| 5 | As a recruiter, I want to view or download my résumé without hunting for it. | The résumé opens from the navigation on every page, on desktop and phone. |

## Content plan

- **Home:** role, short intro, project cards, links.
- **T-shirt store case study (Cotton Fold):** customer, competitor-based design choice, both versions, demo order check, what changed after testing.
- **FixWise case study:** customer and goal, my contribution, a teammate's change I checked. *To do (later): add my FixWise contribution once the group project is finished.* Labeled **In progress** until the group project is finished; I will update the same page.
- **Résumé:** web version plus PDF. Phone number and personal email are left off the public site.
- **Links:** GitHub, LinkedIn, and the T-shirt, FixWise and portfolio repositories.
- **Not on the site:** my full career reflection stays private in Canvas.

## One React idea, using my site

**The idea that stood out to me from the [React documentary](https://www.youtube.com/watch?v=8pDqJVdNa44): UI as a function of state.** Instead of changing the page by hand step by step, you describe what the page should look like for any given state, and React redraws it whenever the state changes.

**On my T-shirt store:** the state is the selected size, the quantity and the bag. When a shopper picks size M and quantity 2, the price total, the bag count and the "Place order" button all update from that state. I don't update each one separately.

**On my portfolio:** a `ProjectCard` **component** (a reusable piece of a page) shows each project's title, customer, result and links; I write it once and use it for the T-shirt store, FixWise and this research site. A filter, "Show: All / Individual / Group", is **state**. The list of cards on screen is a function of that state: change the filter and the same cards are redrawn to match. FixWise's card reads its "In progress" label from the same data, so updating the project later updates the card everywhere.

## AI review, one decision at a time

I asked AI to review the research and plan one decision at a time, then read and revised each suggestion before asking for any code.

| Decision | AI suggestion | What I kept or changed |
| --- | --- | --- |
| Target role | Pace intern, because it matches business plus software | Kept. Rechecked the posting on December 9 (still open). |
| Layout | Home page plus case-study pages | Kept; added the same four headings to every case study. |
| Tools | React with Vite | Kept, so I can practice components. |
| Résumé privacy | Remove phone and email from the public version | Kept; LinkedIn is the contact link. |
| *To do* | | *Add any decision I changed myself.* |

## Quality checks planned

- **Keyboard:** using only Tab, Shift+Tab and Enter, reach every link and button in order. The focus outline is always visible. A "Skip to content" link comes first.
- **Phone:** test on my own phone and a 375 px browser width. No sideways scrolling, text readable without zoom, tap targets at least 44 px.
- **Private data:** no phone number, home address or personal email on the site; career reflection stays in Canvas; no keys or passwords in the repository; screenshots checked for personal details before upload.

## What to measure

**Measure:** how many visitors click "View code" or "Résumé," which shows whether readers go beyond the home page.
**Tool:** [GoatCounter](https://www.goatcounter.com/), free and without cookies, so no consent banner is needed. *Plan only; not installed.*

## Classmate feedback

Requested in [issue #6](https://github.com/mayumizurita/forward-deployed-engineer-research/issues/6). **Reviewer:** Jit380, December 10, 2026.

| | |
| --- | --- |
| **Story chosen** | #2 (reach the live T-shirt store and try it) |
| **Their explanation** | A recruiter wants to open the Cotton Fold case study and try the real store, to see a working product rather than just read about it. |
| **How they would test it** | On a phone: open Cotton Fold, reach the live store in two taps, choose size M, add two shirts, complete the demo checkout, refresh and check the order is still there. |
| **Their suggestion** | Make the pass criteria more specific: the expected total, the order confirmation and whether the order stays after refreshing. Keep **Live site** and **View code** buttons clearly visible. |

**What I changed:** story #2's check now names the exact result to look for: total $56.00 for size M × 2, a confirmation reference, and the same reference and total after a reload. The Live site and View code buttons were added to every project in the build.

**Built:** see [Portfolio Build A/B](./build.md).

[Back to overview](./index.md)

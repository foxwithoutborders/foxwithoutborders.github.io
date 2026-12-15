# Project tracker

Shared memory for everyone working on this repository (the owner, Claude, ChatGPT).
Read it after [RULES.md](RULES.md) and before starting a task. It is not a web page, but this
repository is public, so nothing private goes in here either (same rules as RULES.md § 2).

How to keep it useful:
- When a pull request changes the site's structure, adds or removes a page type, or finishes
  or creates an open item below, update this file **in the same pull request**.
- Write down decisions the owner made (with date), not ideas or proposals.
- Keep it short. Details belong in the pages or in pull request descriptions; history is in
  `git log`.

Last updated: 2026-12-14 (state of `main` at commit 308922b, after PR #111).

## 1. What the site is
- **Fox Without Borders** — https://foxwithoutborders.github.io — by "Yvan Fox".
- Content so far: a motorcycle journey through Latin America, Medellín to Ushuaia and back,
  July–December 2026 (Colombia, Ecuador, Peru, Chile, Argentina).
- Planned later: a vehicle-based overland journey through Asia and beyond (not started on
  the site; `vehicles/` folder from RULES.md § 4 not created yet).

## 2. Decisions by the owner
| Date | Decision |
|---|---|
| 2026-12-11 | Name "Fox Without Borders"; author "Yvan Fox"; free address foxwithoutborders.github.io (own domain only if the site gets an audience) |
| 2026-12-11 | Owner reviews and merges every pull request; assistants never merge or push to `main` |
| 2026-12-11 | Licence: text CC BY 4.0; photos and videos all rights reserved |
| 2026-12-14 | Working briefing for assistants (rules on workflow, privacy, structure, prices) — see section 4 |

## 3. What exists now
**Navigation (header):** Route · Countries · Planning · About.

| Part | Where | Count (2026-12-14) | Notes |
|---|---|---|---|
| Stories | `_posts/` | 26 (13 Jul → 27 Nov 2026) | Listed in travel order on `/route/` with previous/next links (`_layouts/post.html`) |
| Country pages | `countries/` | 5 + index | Each lists its stories via `_includes/country-stories.html`, using `countries:` in story front matter |
| Planning pages | `planning/` | 24 + index | Index grouped by `group:` |
| Home, About, Route | `index.md`, `about.md`, `route.md` | — | About has the licence and the contact form |
| Photos | `assets/images/<country>/`, `assets/images/route/` | — | `assets/images/forum/`: 600 px copies for forum posts, unlinked — keep |

**Planning pages by group**
- *Buying and selling the bike* (3): buying-a-motorcycle-in-colombia, paying-for-a-vehicle-in-cash, selling-a-motorcycle-in-colombia
- *Keeping the bike running* (8): fuel-range, power-at-altitude-and-in-wind, repairs-on-the-road, servicing-the-bike-in-argentina / -chile / -colombia / -peru, when-the-bike-wont-start
- *Riding* (5): navigation, riding-comfort, riding-down-mountains, road-safety-in-colombia, weather
- *On the road* (8): bike-and-gear, buying-gear, documents, finding-a-bed, finding-places-to-visit, phone-and-data, what-a-day-cost, what-things-cost

**Technical parts — don't change without a task from the owner**
- Contact form on About, sent through Formspree (PRs #109, #110). No email address on any page.
- Search-engine verification files: `google3804bda75c5a3eee.html`,
  `921879b76d394c00a33389d3acc10954.txt` — never delete.
- `.github/workflows/indexnow.yml` — submits the sitemap after every merge (PRs #106, #107).
- Plugins: jekyll-sitemap, jekyll-seo-tag, jekyll-feed, jekyll-redirect-from.

## 4. Working rules from the owner's briefing (2026-12-14) not yet in RULES.md
Until they are moved into RULES.md, they are binding as well:
- Before a change: check open pull requests and recent commits; if someone else is already
  working on the same page or topic, tell the owner instead of duplicating it. Check the fact
  isn't already on the site: one fact lives in one place, elsewhere link to it.
- In the PR description list every change (old wording → new wording) and the source of each
  fact. Before pushing a follow-up commit to an open PR, check it hasn't been merged.
- Explain an idea to the owner in plain words before building it. Don't assume facts or the
  order of events: ask. Don't ask questions he can't answer.
- Privacy additions: no names from bank statements, no amounts in CHF; blur plates and faces
  of private people (always children), no selfies, strip all metadata, max 1600 px wide.
  The October riding companion is only "a friend"; the rider in late November only "another
  traveller, a Colombian rider". No restaurant, bar or hotel names (describe the type);
  businesses that serve travellers (shops, brokers, ferry companies) may be named.
- Stories: `countries: [..]` in front matter; no "practical notes" section.
- Planning pages: `group:` must be one of the four groups above.
- Every page: one-line `description:` of about 140–160 characters.
- Prices only on `planning/what-things-cost.md` (by country, local currency); bike costs on
  the servicing and repair pages; gear on `planning/buying-gear.md`. No prices in stories.

## 5. Open items
| # | Item | Status |
|---|---|---|
| 1 | Move the briefing rules of section 4 into RULES.md, then shorten section 4 to a pointer | Waiting for owner's OK |

Add new items here when the owner asks for something that can't be finished in one pull
request, or when a page waits for information (e.g. a reply from an authority).

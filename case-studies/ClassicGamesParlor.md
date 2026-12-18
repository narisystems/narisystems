# Classic Games Parlor — a free games website, built for search

**Free, no-signup browser games: solitaire, minesweeper, hearts, checkers, word puzzles and more.**
Built by one person with AI, under NaRiSystems · Live since 5 Dec 2026 at [classicgamesparlor.com](https://classicgamesparlor.com) · No ads, no cookies, no account

> Source code is private (available on request). This page is the product story.

## Why a website, not an app
My apps teach one kind of lesson: store listings, installs and purchases. I wanted to test a different muscle, **getting found through search**, with a product that has no store and no install step. Card and board games are a good fit: huge, steady search demand, and people who want to play now, not sign up.

## How I decided what to build
- **Keyword research first.** I collected monthly search volumes for dozens of game terms in the US, and added UK, Canada and Australia as a group, since they need no translation. Then I looked at who actually ranks on page one for each term and judged how open it looked.
- **Aim at specific searches, not head terms.** "Solitaire" and "minesweeper" are dominated by established sites. I targeted narrower terms where I could offer something playable or clearly useful, such as a Minesweeper patterns guide, Ultimate Tic Tac Toe, Spider Solitaire by number of suits, and "hearts online".
- **Skip some terms on purpose.** Searches that attract gambling advertisers, or words with non-game meanings, are out. No game on the site ever involves money or betting.
- **India gets one cheap test game and nothing else.** The search volume is large but earns far less per visitor, so I limit effort there.

## Trade-offs I made
| Decision | Why |
|---|---|
| **SEO first, ads later.** No ads until steady traffic of roughly 5 to 10 thousand page views a month | At low traffic ads earn very little and cost speed, layout and consent banners. |
| **A lean plan instead of a 48-week roadmap** | An earlier requirements document was far too big for a few hours a week. I shipped a basic site, then added games in stages driven by what search data suggested. |
| **No thin or mass-produced pages** | Every page needs a playable game or original, useful content. This guards against low-quality pages, which search engines penalise. |
| **No cookies, no sign-up, anonymous usage counts only** | No consent banner, a faster page, and a simple privacy page that matches what the site does. |
| **Static site, no backend** | Cheap to host and fast, with almost nothing to break. |
| **Hosting on my existing account** | One less thing to learn or pay for. |

## What I learned the hard way
- **One deploy broke most of the games.** My publish step skipped files that had changed, so pages went live with mismatched code. I fixed the copy step to compare file contents and added a check to the deploy that fails if the live site is wrong. I also keep tagged releases so I know exactly which version is live.
- **Test the rules, not just the screens.** Automated tests cover game rules, saved games, computer players and full simulated games. For the daily solitaire deals I replayed all 1,830 recorded solutions through the real game rules to prove each deal can be won.
- **Don't trust early traffic.** Almost all analytics so far come from me and my own testing. I don't read them as demand.
- **Small details matter on phones.** Minesweeper boards rotate to fit a narrow screen, and cell sizes have minimum limits. I also avoid the browser's own confirm boxes, which some in-app browsers block.

## Where it stands
It's live with more than a dozen free games, plus guides and a cribbage score calculator, with the sitemap submitted to Google Search Console and Bing. I set the decision point in advance: about **June 2027**, judged on search impressions and games played per visitor, with a choice to grow, adjust, or stop. I'm giving it a few hours a week until then.

## What I took from it
1. Distribution is a product decision. Pick the search term before you pick the feature.
2. Rank the opportunity by who already ranks, not just by volume.
3. Set the date you'll judge it by, before you start.

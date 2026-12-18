# SubEagle — my first app, and a lesson in discovery

**Local-first Android subscription and bill tracker. No bank linking, no account.**
Built by one person with AI, under NaRiSystems · Live on Google Play (Production) · Free tier plus premium ($3.99/mo or $24.99/yr)

> Source code is private (available on request). This page is the product story.

## The problem
The average person juggles many subscriptions and has no single view of what they pay each month. They forget renewal dates and get surprise charges for services they no longer use. The popular fix is to link a bank account, which many people won't do.

## Why this app
- **First app, so the goal was learning a full launch.** I wanted one complete cycle (build, test, store listing, payments, launch) on a problem I understood, before betting on harder ones.
- **A clear positioning gap.** Rocket Money-style apps want bank access and charge more. Bare one-time apps (Bobby, Subby) are simple. I aimed in between: a fuller product, fully on-device, priced below the bank-linked tools.
- **Privacy as the pitch.** "Your financial data never leaves your phone" was a deliberate marketing position, not just an architecture choice.

## Trade-offs I made
| Decision | Why |
|---|---|
| **No bank linking, manual entry only** | Keeps the privacy promise and avoids a backend. The cost is more effort at setup. |
| **Free tier is the full tracker** (unlimited items, reminders, categories, dashboard, export) | Trust first. Premium sells things that add value but aren't needed to start: Drive backup, yearly spend analysis and price history. |
| **Subscription pricing** ($3.99/mo or $24.99/yr) | This is the one app where recurring revenue fits the category. I also considered cutting prices and adding a lifetime tier, but held pricing until there's real conversion data, so I'm not guessing twice. |
| **No ads** | The code supports ads but they're switched off, because they undercut a privacy-first message. |
| **Renamed "bills" to "subscriptions" everywhere** | Matches how people search and think. |
| **Android only** | One platform done well, with no Mac or Xcode dependency for a solo builder. |

## What I learned the hard way
- **Instrumentation can fail silently.** A one-character typo in the crash-reporting key meant crash reporting was off for about 10 weeks. I caught it later and rebuilt the release process around a script that validates keys before every build.
- **Test traffic isn't user traffic.** Early "traction" in my analytics turned out to be testing groups and Google's automated pre-launch device. I now check device models and test sources before reading any number as demand.
- **Distribution is a separate problem from the product.** The app's store listing wasn't appearing in non-brand searches. I ruled out installs, ratings, title format, keywords and category, and found only one pattern (new or recently updated listings rank better), which is unproven. I built a small script to compare ranked listings and re-check it over time, and I'm planning outreach instead of chasing rank.

## Where it stands
- **Next:** a V2 with a browse-first way to add subscriptions, plus a privacy fix I found myself (an analytics event that could include a subscription name, which contradicted my own privacy policy, now being changed to a count only).

## What I took from it
1. A clear positioning gap isn't enough. Discovery needs its own plan from day one.
2. Verify that your measurement works before you trust it.
3. Hold your own product to the claims you make in your privacy policy.

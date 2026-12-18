# DueHawk — never miss a renewal

**Private, offline Android tracker for everything that expires: insurance, licences, passports, registrations, warranties and memberships.**
Built by one person with AI, under NaRiSystems · Live on Google Play since late Oct 2026 · One-time premium unlock

> Source code is private (available on request). This page is the product story.

## The problem
People have a scattered pile of things that expire, and missing a date has real costs: fines, a lapse in cover, late fees. They track them in memory, sticky notes, buried emails or an old spreadsheet. The job has two halves, *where the document lives* and *when it needs attention*, and most tools do only one.

## Why this app
- **A crowded but leaderless niche.** There are many small, new apps (Renewly, DocuReminder, DocuAlert) and no loved incumbent. The plan was to win on execution and trust, not on being first.
- **A warm first audience.** People who already track subscriptions in my first app are the natural users for tracking everything else with a date on it.
- **It was the harder bet.** I treated DueHawk as the main bet of the portfolio and later reclassified it as a probe, after weighing it against the other apps and the open questions on price and demand.

## The key product decision: what *not* to be
Early on, the app tracked costs too. I took the cost field out entirely and repositioned it as a "lightweight document vault with reminders". Cost tracking is what my subscription app does, and two apps competing for the same job would split a small audience and confuse the brand. Categories are now about document types, not billing. The boundary is simple: **SubEagle owns recurring money-out, DueHawk owns things that expire.**

## Trade-offs I made
| Decision | Why |
|---|---|
| **100% on-device, no account, no cloud** | People are wary of uploading passports and policies. This is also the one thing cloud competitors can't copy. |
| **One-time purchase ($7.99 target, $9.99–12.99 considered)** | Fits an occasional-use app and the privacy message. The final price was a judgment call to be checked against real conversion. |
| **Premium = attachments, custom reminder timing, annual cost roll-up, Drive backup** | The basics (items, quick-add templates, reminders, app lock) stay free so the app earns trust before asking for money. |
| **App lock (PIN or biometric) is free and optional** | Privacy shouldn't be a paid feature, but forcing a lock would annoy people. |
| **Mark as renewed rolls the date forward automatically** | Removes the manual re-entry that makes renewal trackers feel like chores. |

## What testing caught
Real-device testing on the first extended session produced a long chain of confirmed bugs across notifications, app lock, categories, attachments and layout. Notifications were the biggest cluster, which fits the product: **reminders are half the product**, so I wired them into every add, edit and delete path instead of relying on a background sweep alone. I also added an interactive walkthrough and onboarding, modelled on my habit app.

## Launch
Internal testing, then Closed testing, then Production access on 22 Oct 2026 with a keyword-tuned store listing. A listing check two days later showed it appearing in the top ~17 for its target phrase in the US store, which supports (but doesn't prove) the idea that new listings get early exposure.

- **Next update:** in-app rate and feedback prompts, and anonymous usage analytics, with the listing, privacy policy and data-safety form updated to match.

## What I took from it
1. Define what your product is *not*, especially next to your own other products.
2. When a feature is half the product (here, reminders), make it reliable before adding anything else.
3. Keep trust-building features free and charge for convenience and depth.

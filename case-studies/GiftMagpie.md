# GiftMagpie — a cheap probe for the holiday gift window

**Private, offline Android app that remembers who you gave what, when, and what you spent.**
Built by one person with AI, under NaRiSystems · Live on Google Play since 24 Oct 2026 · six languages · $4.99 one-time unlock

> Source code is private (available on request). This page is the product story.

## The problem
People forget what they gave someone last year, lose the idea they had in March for a November birthday, overspend without noticing, and remember occasions too late to buy and ship anything. The data lives in memory, a notes app, or nowhere.

## Why this app, and why now
- **A deliberate experiment, not a flagship.** I was already betting on a harder app (DueHawk). GiftMagpie's job was to read organic demand cheaply before the winter gift-search spike. The rule I set: *if it takes as long as DueHawk, the probe has failed.*
- **A visible gap.** The big names (GiftList, Giftster, Elfster, GoWish) are cloud wishlist and registry platforms: account-based, share-a-link. Almost nobody serves the private, giver-side log: *my* history, *my* budget, *my* reminders. Their business model stops them following me to "offline, no account".
- **Fits my other apps.** Same audience as my subscription and renewal trackers (organised people who track dates and money), and a shared engine for dated, recurring, reminder-driven items.
- **Where I was wrong.** My first scan called the personal-tracker layer "leaderless". A second pass found direct competitors, including a privacy-first on-device tracker with a one-time premium, the closest match to my positioning. I flagged this before launch and treated the call as unproven, and I kept the scope small so being wrong would be cheap.

## Trade-offs I made
| Decision | Why |
|---|---|
| **Cut hard.** No accounts, sharing, wishlists, AI suggestions, price comparison, or photos in v1 | Each is either the registry giants' territory or not needed to test demand. Everything deferred was named, not built. |
| **Three gift states only** (idea → bought → given) | A fourth "decided" state overlapped with "bought" for most people. |
| **Free up to 5 people, no ads, no subscription** | Fits the private, pay-once positioning. I set the cap at 5 for launch and will revisit it once I can see how many users hit it and then buy. |
| **Dates derived, not stored** | A stored "next date" goes stale. Deriving it removed a whole class of rollover bugs. |
| **Simple spend tracking only** | A bigger budget feature would drift into my subscription tracker's territory. |
| **Lunar holidays entered by hand** | Avoids shipping a holiday-calendar dependency in a probe. |
| **Teal brand colour, magpie icon** | Third bird in the family (SubEagle → DueHawk → GiftMagpie), so the apps read as siblings. |

## What testing changed
Real-device feedback reshaped the data model twice. The first design linked many people to one occasion; on my own data every card read "0 of 1 covered", which told me nothing. I simplified to one occasion per person, then added a group ID so "Christmas for three people" still shows as one heading. A written decision log made it easy to see what I'd already settled and not re-argue it.

## Launch
Built in about a week from a reusable app template, then Internal testing → Closed testing (12 testers × 14 days) → Production on 24 Oct, ahead of the holiday window. A week later I shipped six languages (English, Spanish, Portuguese, German, French, Italian), with per-country holiday presets and an in-app language picker.

## Measuring it
Crash reporting and anonymous, content-free usage analytics from day one, since the traction read is the point of a probe. The decision window is 90 days from launch, read alongside my other apps.


## What I took from it
1. A probe needs a stated failure condition *before* you start, or it quietly becomes a flagship.
2. Check the competitor landscape twice. My first pass missed direct competitors.
3. Let real-device use break your data model early, while changing it is cheap.

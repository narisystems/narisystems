# Furry Love — pet health records that stay on your phone

**Local-first Android app for pet vaccines, medications, vet visits, weight and documents. No account, no ads.**
Built by one person with AI, under NaRiSystems · Live on Google Play · One-time $9.99 unlock

> Source code is private (available on request). This page is the product story.

## The problem
Pet owners need to keep track of vaccines, dose schedules, vet visits, weight and paperwork, often for several animals and across several vets. Records live in a drawer, a photo roll and memory, and a missed booster or dose is the cost.

## Why this app
- **Same formula, new domain.** My apps share one engine: dated items, reminders, a local database, backup and a one-time purchase. A pet's health calendar is a natural fit, and "private health records, no account" lands well with owners who don't want yet another login.
- **A bigger build on purpose.** This is my most complex app so far (pets, medicine schedules with Taken/Skip/Snooze, charts, scanned documents, PDF and CSV export). It is also the first one that stores sensitive documents with photos, so the safety and privacy work matters more.

## Trade-offs I made
| Decision | Why |
|---|---|
| **Free limits set tight at launch** (1 pet, 3 documents per pet, 3 photos per entry, 1 custom log type) | You can loosen limits after launch but you can't tighten them for existing users without upsetting them. A one-time price under $10 is also a small ask. I first planned a more generous free tier, then reversed it. |
| **Colour themes and accents never sold** | I judged they weren't worth paying for, so they stay out of the paywall and the listing. The paid tier is more pets, documents and logs, export, and bulk entry. |
| **Backup is free** | Losing records shouldn't cost money. It's one file the user keeps, and it's clearly labelled as unencrypted. |
| **Restore is all-or-nothing and shows a preview first** | A restore replaces everything, so the app checks the file, shows what's in it, and asks for confirmation. |
| **No medical advice, ever** | The app never gives a verdict on a value. Exports say "Recorded by the owner. Not a medical document." |
| **No exact-alarm permission** | A smaller permission footprint builds trust. An "Overdue" section on the agenda is the safety net if an alarm is delayed. |
| **Home-screen widget deferred to v2** | Not needed to test whether people want this. |

## What testing caught
- **A silent notification failure.** A missing declaration meant action buttons did nothing. Found in a technical spike on a real phone before I built on top of it.
- **A launch crash and a blank-name bug** found by crash monitoring from real testers (including one using a screen reader), and both fixed in later builds.
- **Data sanity rules.** No record can be dated before the pet's birth, and a value ten times off a pet's usual gets an "Is this right?" prompt. These came from testing against a generated dataset of 8 pets and about 3,500 records.
- **Phone-width testing.** I now run layout tests at real phone width, because default test sizes hid two real overflows.

## Launch
It went through the same path as my other apps: Internal testing, Closed testing, then Production on Google Play. Along the way I changed the store title to "Furry Love: Pet Health Tracker", because most searches say "tracker", with the brand first like my other apps.

## What I took from it
1. Launch with limits you can loosen, not ones you'll have to tighten.
2. In a health-adjacent category, decide what the product will *never* say, and write it into the UI.
3. Test with realistic data volumes and the real devices your users have.

# Heron — a quiet water reminder, built as a capped experiment

**Gentle, ad-free water reminder and drink tracker for Android.**
Built by one person with AI, under NaRiSystems · Live on Google Play since 16 Nov 2026 · Free, with an optional "Supporter" purchase ($2.49 / $4.99 / $9.99)

> Source code is private (available on request). This page is the product story.

## The problem
Most water apps are noisy: constant pop-ups, streak pressure and ads. People want a nudge that fits their day, stops once they've hit their goal, and doesn't need an account.

## Why this app, and why I knew the odds were poor
This one is a good example of a decision I made with eyes open.
- **My own research said "don't".** In my portfolio review I classed the water-tracker category as one dominated by giants (Leap and others), with Samsung Health and Google Fit built in for free and almost no willingness to pay. Earlier, a water tracker had already lost out to a habit app because of thin differentiation.
- **I built it anyway, but capped.** I wanted a measured answer to a narrow question: *what can a quiet, no-ads water app earn organically?* So I made it a deliberate **capped experiment** that "fails the main track on purpose", with a written spec, a fixed scope, and a rule that it must not delay my higher-priority apps.
- **Success was defined as installs and retention, not purchases.** I also set promote and freeze thresholds at day 45 and day 90 before launch, so the result decides what happens next.

## Trade-offs I made
| Decision | Why |
|---|---|
| **Honest "Supporter" model, not a paywall** | Any one of three tip-sized purchases unlocks extra history, CSV export and widget styles. I describe it as a way to support the app, because I don't think the free app justifies hard gating. |
| **Colour themes made free** | I first treated them as paid, then moved them to free: they didn't feel worth paying for, and listing them as paid felt like a stretch. |
| **Drive backup and CSV import free** | Losing your data shouldn't cost money. |
| **Gentle by design** | Notifications show exact amounts, never use full-screen pop-ups, and stop at the goal. The streak counts a day at 80% of goal. |
| **Contrast tested in code** | Every theme and accent is checked by an automated contrast test, so a pretty palette can't make text unreadable. |
| **Parked "other drinks" and insights for v2** | That is the likely real paid story. v1 stays minimal to read demand first. |

## What I learned
- **Tester feedback surfaces real device problems.** A tester on a different phone hit a launch crash ("database is locked"), which I fixed in a later build and recorded as the example of tester feedback in my Google Play Production-access application.
- **Honesty is a product choice.** I explicitly avoid award or ranking claims on the store graphic, and I keep release notes generic and accurate.

## Launch
Closed testing from about 31 Oct 2026, Production access approved in about two days, and live on 16 Nov. After launch, the crash-monitoring issues were all resolved within a few weeks, with no new ones in the following month.


## What I took from it
1. It's fine to try a weak-looking market if you cap the cost and define the question in advance.
2. Pre-commit to the numbers that will decide the outcome.
3. If you won't gate a feature behind a paywall in good conscience, say so, and price the purchase as support.

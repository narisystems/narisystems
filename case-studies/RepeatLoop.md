# RepeatLoop — a habit tracker that doesn't punish you

**Android habit tracker built around forgiving streaks, no ads and no subscription.**
Built by one person with AI, under NaRiSystems · Live on Google Play (Production) since 30 Sep 2026 · $9.99 one-time premium unlock

> Source code is private (available on request). This page is the product story.

## The problem
Habit apps lose people for three reasons: a missed day wipes out a long streak, switching phones loses the data, and reminders keep firing after you've already done the habit. Several competitors also gate core actions behind ads or a tiny free tier.

## Why this app
App #2 was chosen on purpose to diversify away from the first app, not to repeat it.
- **I reversed my first instinct.** I first leaned toward a net-worth tracker, which would have reused my first app's privacy-first finance story. But my first app hadn't launched yet, so a second finance app would have doubled the same unproven bet. I picked a different audience, a daily-use pattern instead of occasional use, and a different monetization lever, while keeping the same technical foundation so the risk was in the market and not in the build.
- **Chosen from three options** (habit, water/wellness, focus timer). Habits had the clearest gap. Water had thin differentiation, and focus timers face strong free built-in alternatives.
- **Research from reviews, not feature lists.** I mapped seven competitors and listed what users actually complain about: streak anxiety, data loss on phone change, misfiring notifications, stingy free tiers, ads blocking core actions, and slow check-in.

## Trade-offs I made
| Decision | Why |
|---|---|
| **One-time purchase, no subscription** | Subscription fatigue is a named complaint in this category, and the well-liked apps are one-time. Direct Play Billing was enough. I rejected a third-party subscription service as unnecessary overhead. |
| **Skips never break a streak.** Only a premium "Streak Freeze" covers a real miss, with a cooldown | Answers the biggest complaint (streak anxiety) while giving premium a clear job. I wrote the nine freeze rules down and kept them in one place in the code. |
| **Ads removed entirely** | They were a poor fit for an app opened daily, and they erode trust. |
| **No automatic daily background backup** | I built it, then removed it at my own request because it added risk for little value. |
| **Android only** | Same reasoning as my other apps. |
| **Deferred flexible monthly goals to v2** | A different data model that needs its own demand check. |

## What testing caught
- **Silent data corruption.** The database allowed duplicate completions for the same habit and day. I found it, added a uniqueness rule, and wrote a migration that cleans old data first. I then tested it as a real upgrade over a Play Store build, not a fresh install, which was the one irreversible risk.
- **A restore bug that would have hurt paying users.** After reinstalling and restoring a backup, Streak Freeze stopped covering past misses, because backups don't carry purchase dates. I fixed it by reading the original purchase time from Google Play.
- **The pattern behind most bugs:** two separate pieces of code implementing the same rule and drifting apart. The fix every time was one shared implementation.

## Launch
Internal testing, then Closed testing (12 testers × 14 days), then Production on 30 Sep. A post-launch update added anonymous analytics and the premium-date fix.


## What I took from it
1. When one bet is unproven, diversify the market risk and keep the technical risk low.
2. Mine reviews for complaints, then turn each complaint into a product rule.
3. Test upgrades on real data, because the worst bugs live in migrations.

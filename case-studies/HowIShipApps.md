# How I choose, build and ship apps

I set myself a challenge: take a real app all the way to production, and make it good enough to stand next to the best in its category. Over about six months that became six Android apps under the NaRiSystems name. This page describes the system behind them: how I decide what to build, what I refuse to build, and how I keep the work repeatable.

> **A collaboration between me and AI.** I took the product role. AI did much of the market research, the first drafts of specs, and much of the code. I wrote the briefs, made the product decisions, tested every build on a real phone, and own the outcomes. The case studies describe decisions I made, not code I typed.

## 1. Choosing what to build

Every idea has to pass a short set of filters before I spend any build time on it.

1. **Chatbot test.** Could someone do this with a pasted file and a chatbot? If so, there's no product. One-shot converters, summarisers and calculators fail. What survives is **private data that builds up over time, plus reminders**.
2. **Crowded vs. owned.** Every niche has competitors. The question is what kind: a loved, entrenched leader (avoid) or a crowd of small, undifferentiated apps with no leader (winnable on execution).
3. **Walls.** Does an OS rule, a Play policy, or a platform feature (such as Google building the same thing into Android) block the core value?
4. **A reason to come back.** If the app has data but nothing to remind you about, engagement and word of mouth will be weak.
5. **Capacity.** At most two apps in active development at once, so a new build doesn't start before an earlier one has produced a signal.

Two lessons shaped how I use the filters:
- **"Sounds open" is not "is open."** About 9 in 10 niches that felt underserved turned out to be saturated on a real check. Web research alone twice told me a name was clear when a direct store or trademark search proved otherwise, so every competitor and name finding now gets verified by hand.
- **Search for the narrowest version of the idea.** For GiftMagpie, my first scan found the big wishlist platforms and missed the small apps that were closest to my plan.

I built a small research agent to run this process: it proposes ideas, checks saturation, rates each one as a probe, a main bet or a pass, and records every verdict and what really happened afterwards. A separate critique step attacks its weakest claims, and I decide.

## 2. What I decided *not* to build

Saying no is half the job. Ideas I researched and rejected include:
- **Symptom tracker.** It was my front-runner for a while. A closer look showed an established, well-loved leader that already covered most of my planned differentiators, and I had no personal connection to the domain.
- **Landlord/rental tracker.** Monthly use is the weakest engagement in the portfolio.
- **"Where did I put it?" tracker.** Google added a similar feature to Android itself, and there's no reminder loop.
- **PDF and scan-to-Excel tools, invoice generators.** Chatbot-vulnerable, or competing with free.
- **Notification filters, clipboard managers.** Platform and policy walls.

One exception, deliberately: I built a **water reminder (Heron)** even though my own research ranked the category as dominated by giants. I capped it as a time-boxed experiment with written success thresholds. See the Heron case study.

## 3. Probes and bets

I treat apps as experiments, not launches.
- **Probe:** small, quick, cheap. It gets a **60–90 day clock** after launch and a pre-agreed rule: promote if there's real organic pull, freeze to maintenance if not.
- **Hard bet:** only one at a time, promoted on evidence, not by appointment.
- **Cheap to build isn't cheap to own.** Every live app is permanent maintenance, so I avoid piling up dead apps.
- Distribution, not app count, is the real constraint, so I only pick niches where store search does the marketing, and I link the apps to each other from day one.

## 4. How I decide on price

- **Default: free tier plus a one-time unlock.** "Pay once, can't be rug-pulled" is a selling point in a market full of subscriptions.
- **Subscription only where there's real ongoing cost or a proven winner** (so far, one app).
- **Never convert an existing one-time app to a subscription.**
- **Free tier earns trust; paid tier sells depth and convenience.** I don't gate things people expect to be safe, like backup or an app lock.
- **Launch with limits you can loosen, not tighten.**

## 5. How I build

- **I tried a multi-agent AI pipeline first and retired it.** Eight AI agents in sequence regenerated each app from scratch, including the hardest parts (notifications, backup, billing). The same bugs came back app after app, because lessons passed as prompt text were only followed some of the time. I changed course: new apps start from a **template of already-debugged infrastructure**, and I do the work in a code assistant with a written project guide.
- **Written decisions.** Each app has one current-state file and a decision log marked "don't re-litigate", so a decision made once stays made.
- **Automated guard tests** for the mistakes I've made before (hard-coded text, contrast, date handling, duplicated rules), plus a consistency checker that scans for known bug patterns.
- **Real-device testing is non-negotiable.** Most serious bugs passed the compiler and the tests and failed on a phone.

## 6. How I launch

A written launch playbook covers everything outside the code, in order: store setup, signing keys, crash and usage tracking, privacy policy, payments, sign-in, screenshots, listing, testing tracks and production access. Mistakes are turned into checklist items so they happen once. Every app goes through Internal testing, then Closed testing (12 testers for 14 days, which Google requires), then Production. Stores, privacy policy and data-safety answers have to say the same thing as the app really does.

## 7. How I measure

- Crash reporting (no personal data) and anonymous, content-free usage events from the first build.
- **I check the measurement before trusting it.** I've been fooled by my own test phone and by Google's automated test devices, and I've had crash reporting silently off for weeks. Now I verify the keys in every build and filter test traffic before I read any number as demand.
- Targets are set before launch, so the result decides what happens next.

## 8. What I'd do differently

- Run the in-store competitor check *before* committing to a name or a build, not after.
- Plan distribution at the same time as the product. My first app showed that a good product with no distribution plan gets no users.
- Stop building the system and ship sooner. I spent real time on the multi-agent pipeline before admitting it was slower than a simpler approach.

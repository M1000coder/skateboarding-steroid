# 🛹 Skateboarding Steroid

**Trick attempts, setup and session time tracked.**

Built for skaters and skate coaches: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Trick log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Skateboarding Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Trick success rate: Landed = 14, Attempts = 40 → **35.00 %**
- Attempts to land: Success rate (%) = 35, Lands wanted = 10 → **28.57 attempts**
- Session calories: Minutes = 90, Weight (kg) = 65 → **643.50 kcal**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/skateboarding-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Trick log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Trick success rate** (%)
- **Attempts to land** (attempts)
- **Session calories** (kcal)
- **Board cost per session** (€)
- **Wheel speed** (km/h)
- **Deck width guide** (inches)
- **Truck size guide** (mm)
- **Practice streak** (days)
- **Video clips to review** (clips)
- **Park entry value** (€/hour)
- **Progress rate** (tricks/month)
- **Push distance** (km)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.

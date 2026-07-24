# 🌬️ STOKED — A Wing Foiling Idle Saga

An over-the-top incremental/idle game about wing foiling, in the spirit of *Universal Paperclips*.
You start as a hopeless kook on a floaty **145-litre barge** and, session by session, become one
with the wind on a **45-litre pro sinker** you can't even stand still on.

**Play it:** open [`index.html`](index.html) in any modern browser. No build, no server, no
dependencies. Progress auto-saves to your browser (with offline earnings up to 8 hours).

---

## The core loop

```
   Sessions ──▶ STOKE ──▶ (you work better) ──▶ BANK ACCOUNT ($)
      ▲            │                                   │
      │            └──▶ buy SKILLS                buy GEAR + BOARDS
      └───────── better gear · smaller board · more skills ────────┘
```

- **Go Ride** (or press <kbd>Space</kbd>) to pump the wing and earn **Stoke**.
- Being stoked makes you sharper and happier, so you crush it at your day job — your
  **bank account grows on its own**, faster the more stoke you generate.
- Spend **stoke** on **skills**. Spend **money** on **gear** and **boards**.
- Every purchase feeds back into bigger sessions. Numbers go up. Way up.

## Gear (bought with money)

Four foil components, each with real data points and an escalating tier ladder:

| Component | Data points | Feel |
|-----------|-------------|------|
| 🗼 **Masts** | length · material · stiffness | control & depth |
| 🪽 **Front Wings** | area (cm²) · aspect ratio | lift & speed |
| 🔻 **Stabilizers** | area · sweep | turning & stability |
| ➖ **Fuselages** | length | pitch feel |

## Skills (bought with stoke)

A branching skill tree of real maneuvers, each permanently multiplying your stoke:
Water Start → First Flight → Heelside Riding → **Toeside Riding** → **Heelside Jibe** →
**Tack** → **Toeside Jibe** → **Switch** → **Switch Jibe** → **Switch Toeside Jibe** →
Duck Jibe → Air Jibe → First Send → Backloop → Frontloop → … all the way to **Transcendence**.

## Boards — the whole point

Downsizing is the game's "prestige" ladder. Each smaller board is harder to ride but
massively multiplies your stoke, and unlocks the next chapter of the story:

`145 (The Barge)` → `125` → `110` → `95` → `85` → `75` → `65` → `55` → **`45` (Pro Foil)**

## The Saga

A narrated storyline runs the whole way — the Ocean, the Wind, the Storm Front, the Sky, and
your own past self all have things to say as you go from your first flailing water-start to
foiling across open ocean through glowing plankton at midnight. Reach the end to trigger the
finale and **New Game+**, where everything you generate is multiplied again.

---

*Built as a single self-contained HTML file. Everything — art, physics of stoke, and your
entire legend — lives in your browser.*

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
- Spend **stoke** on **skills**. Spend **money** on **wings, gear** and **boards**.
- Every purchase feeds back into bigger sessions. Numbers go up. Way up.

## The wind & your quiver 🪂

The wind is **never the same twice** — it drifts live between light breezes and screaming
storms, and it gets wilder as you progress. Each session you must **rig the right inflatable
wing** for the conditions:

| Wing | Wind band | For… |
|------|-----------|------|
| **8.0 m** | 9–14 kn | light, floaty days |
| 7.0 / 6.0 / 5.5 / 5.0 m | 11–22 kn | the bread-and-butter range |
| 4.5 / 4.0 / 3.5 m | 18–33 kn | properly windy |
| 3.0 / **2.5 m** | 29–50 kn | when it's **NUKING** |

- Match the wind → **100% control** → maximum stoke.
- Rig **too big** for the wind → overpowered, sketchy, reduced control.
- Rig **too small** for the wind → **underpowered: you can't even get on foil** — *unless your
  skill level is high enough* to squeeze flight from almost nothing. Better riders can fly
  smaller wings in lighter wind.

Own a full quiver so you're covered whatever blows, and buy **The Wingmobile** to auto-rig the
ideal wing for you every session. You start with a free **8.0 m** and **6.0 m**.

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

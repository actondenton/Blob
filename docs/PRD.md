# Blob — Product Requirements Document

**Status:** Planning  
**Repo:** https://github.com/actondenton/Blob  
**Owner:** Solo developer (AI-assisted)  
**Target:** First Steam release (Windows PC baseline)

---

## 1. Summary

**Blob** follows **Bob**, a blob-like entity whose journey spans escalating **fauna-scale environments** toward **cosmic-scale dominance**. Play moves among three complementary modes—**Map**, **Action**, and **Grow**—so progression always feeds forward instead of fragmenting across unrelated screens.

**Action** frames encounters like a **Pokémon-style battle**: Bob faces another critter while the player **deploys skills** to resolve the event. Success yields **resources and abilities** spent in **Grow**, which improves Bob and **unlocks regions and events** visible on the **Map**.

The journey’s presentation is an **earnest sci-fi fable** with **sci-fi-leaning** **2.5D** art. The **finale** reveals the arc occurs inside a **simulation** arguing against **self-replicating, adapting nanomachines**, where **absurdist comedy** is allowed to land—humor concentrates late rather than dominating tone throughout.

---

## 2. Goals

- Ship **Steam 1.0** as a **complete narrative arc** across **four environments**, accepting **thin content per band** initially while preserving readable milestones per tier.
- Prove **fun and clarity** in **Action** before heavy investment in Map spectacle or Grow depth.
- Keep modes **economically linked**: Map exposes events → Action resolves → Grow spends drops → Map unlocks new scope.
- Document toolchain choices with **Decision log** rows whenever assumptions change.

## 3. Non-goals (until explicitly reopened)

- Multiplayer or synchronous PvP.
- Horror as a core genre pillar (biological strangeness only).
- Simultaneous launch ports (mobile/console)—Steam PC first.
- Deep Steam ops prose inside this PRD (defer depot/marketing checklists until needed).

---

## 4. Design pillars

| Pillar | Statement |
|--------|-----------|
| **Complementary modes** | Map, Action, and Grow each answer “what next?” without orphan mechanics. |
| **Readable escalation** | Micro → Mega fauna tiers raise difficulty and rewards predictably. |
| **Battle clarity** | Skill deployment stays legible inside Pokémon-like framing (timing/detail → future GDD). |
| **Sci-fi sincerity** | Earnest progression art/narration; absurdism reserved largely for finale thesis beat. |

---

## 5. Player experience & platforms

| Topic | Decision |
|-------|----------|
| **Store** | Steam (Windows **x64** depot first). |
| **Input** | Keyboard + mouse baseline; controller / Steam Deck stance **TBD** (state explicitly before launch marketing). |
| **Session shape** | TBD once Action tuning anchors cadence (document target session length after prototype). |

---

## 6. Core loop

```mermaid
flowchart LR
  Map["Map_view"]
  Action["Action_view"]
  Grow["Grow_view"]
  Map -->|"Select_event"| Action
  Action -->|"Rewards_skills"| Grow
  Grow -->|"Unlocks_regions_events"| Map
```

**Plain-language chain**

1. **Map** lists **events** Bob can enter.
2. **Action** resolves an event via skill-based encounter (battle-like presentation).
3. Rewards feed **Grow** (resources, abilities, unlock paths).
4. **Grow** upgrades Bob such that **new areas / events** appear or become selectable on **Map**.

---

## 7. Three views

| View | Purpose |
|------|---------|
| **Map** | Navigate Bob’s **spread** across fauna tiers; surface selectable **events** gated by progression. MVP may remain thin if loop closes (event picker + gating acceptable early). |
| **Action** | Highest MVP priority—enemy reads, skill UX, pacing, Pokémon-like encounter framing. |
| **Grow** | Spend drops from encounters into upgrades that strengthen Bob and **expand Map affordances**. MVP may ship lighter UI depth if sinks remain purposeful. |

---

## 8. Progression structure — four environments

| Tier | Name | Role |
|------|------|------|
| 1 | **Micro Fauna** | Opening band—tutorial-adjacent encounters, foundational skills. |
| 2 | **Meso Fauna** | Rising challenge/rewards; expands mechanical palette. |
| 3 | **Macro Fauna** | Higher stakes bands preview cosmic escalation. |
| 4 | **Mega Fauna** | Late-band difficulty/reward spike feeding finale thesis. |

**Spread** means progressing through these tiers with escalating **challenge**, **rewards**, and **abilities**.

---

## 9. Content scope — encounters (Steam 1.0 baseline)

| Requirement | Detail |
|-------------|--------|
| **Enemy count** | **≥12 distinct enemies** across **four** environments (~3 per tier guideline). |
| **Trivial encounters** | Non-combatant / guaranteed-success fights permitted for pacing, spectacle, onboarding—must still justify player time (avoid pure padding feel). |
| **Rare / signature foes** | Some encounters grant **unique skills** or modifiers—differentiate mechanically vs palette swaps wherever feasible. |
| **Rewards** | **All** progressed encounters contribute **Grow-usable resources** (specific pools → future **GDD**). |
| **Reference biology** | Unease via unfamiliar real organisms—**amoebas**, **nematodes**, **tardigrades**—without horror-forward systems; stranger mega-tier creatures later. |

---

## 10. Theme & narrative framing

| Layer | Guidance |
|-------|----------|
| **Main arc tone** | Earnest sci-fi fable driving empathy/stakes through fauna → cosmic escalation. |
| **Ending thesis** | Simulation framing warns against **self-replicating, adapting nanomachines**. |
| **Comedy placement** | Absurdist beats concentrate around finale revelation/completion rather than constant gag density. |
| **Horror** | Avoid survival-horror mechanics; biological weirdness supplies novelty tension only. |

**Open narrative work:** Decide how early to seed simulation clues vs exposition-heavy finale (track in Open questions).

---

## 11. MVP engineering priority

Ship proving order:

1. **Action** — battle UX, skill clarity, enemy differentiation baseline.
2. **Grow** — minimal viable sinks tying rewards to noticeable power/map unlocks.
3. **Map** — acceptable as **least-developed** for first viable slice if selection + gating communicates progression.

Expand Map spectacle and Grow depth after Action validates hook inside targeted **first-hour** window.

---

## 12. Applications & toolchain

### 12.1 Engine decision matrix (maintain living rows)

| Option | Pros | Cons | Decision |
|--------|------|------|----------|
| **Unity (LTS)** | Steam familiarity, tutorials, Asset Store, strong 2.5D pipelines | Scene merge hygiene with Git | **Lean / default until spike revisits** |
| **Godot 4** | Lightweight FOSS footprint | Fewer turnkey Pokémon-like UI references | Backup evaluation |
| **Unreal** | High fidelity potential | Heavy solo onboarding unless already fluent | Non-default |

**Unity implementation notes**

- Prefer **Unity LTS**; pair **2.5D** with orthographic/semi-perspective cameras or hybrid **2D sprites in 3D** space.
- Git ignore `Library/`, `Temp/`, logs; adopt YAML/text serialization + merge discipline for scenes or evaluate Plastic later.

### 12.2 Supporting authoring tools

| Domain | Suggested tools |
|--------|-----------------|
| **2D art** | Aseprite, Krita, Photoshop |
| **3D** | Blender |
| **UI / animation** | Unity UI / UI Toolkit; optional Spine |
| **Maps** | In-engine authoring or **Tiled** if grid-native maps help MVP |
| **Audio** | Audacity, Reaper; escalate to **FMOD / Wwise** only if buses demand |
| **VFX** | Unity particles + Shader Graph for goo/blob reads |

Document legal/source policy if **generative AI** contributes shipping assets.

---

## 13. Art & audio direction

- **Presentation:** **2.5D**, sci-fi leaning environments/enemy reads while preserving biological novelty at micro scales.
- **Audio:** Support earnest sci-fi tone musically; finale beat may shift instrumentation/comedy cues intentionally.

---

## 14. Steam & production (light touch)

### 14.1 Audience & positioning (draft placeholders)

| Field | Draft |
|-------|-------|
| **Audience** | Sci-fi incremental/strategy fans comfortable with Pokémon-like encounters |
| **Comparable hooks** | Battle readability + macro progression across escalating biology tiers |
| **Tags** | TBD once capsule narrative stabilizes |

### 14.2 Features stance

| Feature | MVP stance |
|---------|------------|
| **Achievements** | Nice-to-have after Action/Grow stabilize |
| **Steam Cloud** | Optional—prioritize corruption-safe autosaves locally first |
| **Trading cards** | Post-core milestone |

### 14.3 First-time Steam publisher checklist

- Register **Steamworks** partner + Steam Direct fee when builds become real; capture **App ID** early for tooling/plugins.
- Stand up **Windows x64** depot first; repeatable uploads via SteamCMD or CI later.
- Use **Steam Playtest** for blind UX feedback before launch crunch.
- Publish **store page** assets early (capsules, trailer hook, tags) to accumulate wishlists during production.
- Declare **Steam Deck** stance explicitly (`unsupported`, `unknown`, or aspirational Verified goal).
- Keep English-first unless localization scope is deliberate.

Deep procedural documentation stays external ([Steamworks Documentation](https://partner.steamgames.com/doc/home)).

---

## 15. Risks & mitigations

| Risk | Mitigation |
|------|------------|
| Breadth-first arc strains solo bandwidth | Minimum authored milestones each fauna tier before advancing scope creep |
| Three-view UX fragmentation | Weekly validation that rewards visibly unlock Map/Grow pathways |
| Trivial fights feel like padding | Attach tutorial reinforcement, spectacle, or economy sinks |
| Simulation finale blindsides players | Outline clue cadence (see Open questions) |
| Pokémon-like combat variance thin | Budget signature mechanics for rare foes + rotating modifiers |
| First Steam ship unknowns | Follow §14.3 checklist; prioritize stability + first-hour hook |

---

## 16. Critical review backlog (stress tests)

Issues below graduate into Decision log or GDD when resolved.

- Player-facing **resource naming** tying Grow purchases to Map unlock clarity.
- Minimum fights/elites/unlocks **per fauna tier** checklist for thin-but-authored bands.
- Steam launch **Deck/controller** commitments vs explicit deferrals.

---

## 17. Decision log

| Date | Decision | Notes |
|------|----------|-------|
| 2026-05-14 | Steam PC target | Windows depot priority |
| 2026-05-14 | Unity lean | Godot/Unreal documented as evaluations |
| 2026-05-14 | 2.5D sci-fi presentation | Hybrid camera/asset pipeline |
| 2026-05-14 | Four fauna tiers | Micro → Meso → Macro → Mega |
| 2026-05-14 | ≥12 enemies baseline | Mix trivial, standard, rare/signature |
| 2026-05-14 | MVP engineering order | Action → Grow → Map |
| 2026-05-14 | Simulation finale thesis | Nanomachine caution + absurdist comedy allowance |

---

## 18. Open questions

| ID | Question | Owner |
|----|----------|-------|
| OQ-01 | Player-facing names for primary Grow currencies/resources? | TBD |
| OQ-02 | Minimum authored milestones per fauna tier (counts of fights/elites/unlocks)? | TBD |
| OQ-03 | Simulation clue pacing vs finale exposition strategy | TBD |
| OQ-04 | Steam Deck / partial controller support vs explicit unsupported statement | TBD |
| OQ-05 | Target first-hour hook metric (time to first meaningful Grow unlock)? | TBD |

---

## 19. Companion docs

| Doc | Purpose |
|-----|---------|
| `docs/GDD.md` (future) | Numeric balancing—stats, cooldowns, economy tables |

---

## Document workflow

- **Decision log** supersedes conflicting narrative paragraphs when drift occurs—append rows instead of silent rewrites.
- Promote answered Open questions into Decision log entries with dates.

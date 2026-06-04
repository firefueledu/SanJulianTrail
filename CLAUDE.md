# THE SAN JULIAN ST TRAIL — Project Notes for Claude

A single-file, self-contained HTML game. Retro-CRT, Oregon-Trail-style EMS
training simulation aimed at EMT-level (BLS-scope) audiences. Players run
calls on a deficit budget while making it back from Lincoln Heights to
quarters in Skid Row.

© 2026 Fire Fueled Education LLC. See `COPYRIGHT` for license terms.

---

## Project Layout

```
index.html       The entire game — HTML, CSS, and ~1700 lines of JS in one file.
manifest.json    PWA manifest (installable).
sw.js            Service worker (offline + cache versioning).
icon.svg         Vector app icon (PWA, favicon).
icon-512.png     PWA icon, 512px.
firebase.json    Firebase Hosting headers.
COPYRIGHT        Ownership and licensing notice.
README.md        Player/deployer instructions.
CLAUDE.md        This file.
```

Everything lives in `index.html`. The other files exist only for PWA
behavior or deployment.

---

## Scope: BLS / EMT

This is a **BLS-scope** training tool. The game intentionally excludes
ALS-only skills (IV access, IV meds, advanced airways, cardiac drugs,
field I&D, etc.). Wrong-answer distractors that reference ALS skills are
tagged `(ALS — outside BLS scope)` so students learn the scope line.

Scope marker is visible on the boot screen (`> SCOPE OF PRACTICE
............... [BLS / EMT]`) and the title screen subtitle.

When editing PROC or CALLS, **keep additions BLS**. Check against the
LA County DHS skill sheets the user provided (NPA, OPA, naloxone, oral
glucose, epi auto-injector).

---

## Architecture

The JS lives in one `<script>` block at the bottom of `index.html`.
Top-down structure:

1. **Constants** — `CLASSES`, `STORE`, `COUNTS`, `BOOLS`, `ROUTES`,
   `EMPTY`, `PROC`, `CALLS`, `SKIDCALLS`, `EXPOSURES`, `RIPPLES`,
   `ROADS`, `SCAVS`, `CREWCHECKS`, `FILTHS`, `BARRIERS`, `CATAS`,
   `HEAT_CAP`, `MORALE_TIERS`.

2. **State** — global `S` (game state object), populated by `newState(cls)`.

3. **Utility/UI** — `render()`, `hud()`, `setScreen()`, `navBack()`,
   `navHome()`, etc.

4. **Screen functions** — `bootScreen()`, `titleScreen()`,
   `selectScreen()`, `storeScreen()`, `confirmStart()`,
   `chooseRouteScreen()`.

5. **Stop/event loop** — `nextStop()`, `advance()`, `gradeMeta()`,
   render functions for each event type (`renderCall`, `renderRoad`,
   `renderScav`, `renderEmpty`, `renderCrewCheck`, `renderFilth`,
   `renderBarrier`, `renderCata`, `renderExposure`).

6. **Call/decision flow** — `activeOptions()`, `captainDelegate()`,
   `renderCall()`, `pickCall()`, `classMod()`, `finalizeCall()`,
   `renderDet()`, `pickDet()`.

7. **Procedure runner** — `runProcedure()`, `renderProc()`, `pickProc()`,
   `renderProcDone()`.

8. **Result shell** — `showResult()` (the central hub; applies meta,
   morale, ripples, transport flow, etc.).

9. **End screens** — `winScreen()`, `failScreen()`, `sickFailScreen()`.

10. **Timers** — all timer mechanics are currently inert. The rush-timer
    machinery (`startRushTimer()` / `rushTimeoutXxx()` / `rushTimerHTML()`)
    still exists but no class sets the `rushed` flag, so it never fires or
    renders (Tiller Killer's 15s timer was removed). `startQuestionTimer()`
    / `applyHiddenSpeedTimer()` are no-op stubs (Ray's hidden speed timer
    was removed). All are kept only so existing call sites stay valid.

`bootScreen()` is the entry point at the bottom of the script.

---

## Classes (player roles)

Five classes, each with `flags` that drive mechanics. Adding a new class
means adding flags AND wiring them into the right code path
(`finalizeCall`, `showResult`, etc.).

| Class | Multiplier | Key flags | Defining mechanic |
|---|---|---|---|
| Captain Clipboard | ×1.0 | `command`, `paperwork`, `morale` | Answers/runs every call like the rest (learns the skills); +bonus on command calls. Morale starts at 2. **Delegate** (mastery shortcut, like Tiller's Send It): on a `crewCan` call whose skill he's already learned, an appended DELEGATE option (`renderCall`) → `resolveDelegate` is **morale-gated** — morale ≥3 → crew nails it (+8, +8% home, saved); ≤2 → they fumble (−8, +2 heat). Rewards morale management. **The Narrative** (`paperwork`, his downside): in `showResult`, a clean call (good tone, isCall) has a ~40% chance of +1 holding (the EPCR eats scene time). Deliberately gentle — fires **only on good calls** (never compounds a bad one) and **capped at 3/shift** via `S.docTax`, so it nudges, doesn't drag. |
| Pump Panel Pete | ×1.5 | `fixer`, `improv` | Auto-clears road hazards (`fixer`) and decons contamination/FILTH (engineer). **Improv gamble** (`improv`): every medical call gets an appended IMPROVISE option (`renderCall`) → `resolveImprov` rolls ~40% clever save (+10, +6% home) vs ~60% wrong-tool (−9, +2 heat). Teaches right-tool-for-the-patient. |
| Tiller Killer | ×2.0 | `fixer`, `shortDist`, `sendit` | +3% bonus progress per stop (`shortDist`); **auto-opens barriers** and auto-clears road hazards (no choice — automatic success). **Send It** (`sendit`, mastery shortcut): a skill is added to `S.learnedSkills` when its procedure completes (`finalizeCall`). `renderCall` appends a SEND IT option **only on calls whose skill he's already learned** — so the first time he must run the full procedure (learn the steps); after that he may gamble. `resolveSendIt` rolls ~55% (+4 pts, +10% home, saved) vs ~45% fumble (−9, +2 heat). Teaches: mastery isn't a license to skip steps. |
| Diesel Bolus Dave | ×2.5 | `fast`, `code3` | Time-critical bonus + no distance reset on transport (`fast`). **Code 3 driving** (`code3`): each metered result rolls in `showResult` — ~82% +4% home, ~18% EVOC incident (−8% home, +1 heat). Teaches emergency-vehicle ops/due-regard. No skill-skipping; normal patient stakes (no-death net removed — all classes share the clinical core). |
| Stay-and-Play Ray | ×3.0 | `byBook`, `sceneTime`, `morale` | +1 score per clean skill; +1 holding per skill (`attendantTax`). **Upside-only climb:** right call +1 ★ / wrong call −1 ★, morale 0–2 read as neutral (`effMoraleIdx` floors at STEADY) — bonuses only, no penalty (no timer). **Auto Zyn gamble:** `newState` starts him at morale 2 (STEADY/neutral) with `zynOn` + `inv.zyn=12` (≈6 calls of fuse) — no purchase; Zyn/Energy are hidden from his store. He needs +3 to reach 5 (top) before the fuse burns out → `S.moraleLocked` (permanent DIALED IN, fuse zeroed); fail → `S.zynCrashed` = the *only* path to real MUTINY (slam to 0, frozen). |


---

## Morale system

Universal stat (`S.morale`, 0–5). Used by Captain and Ray (both have
`flags.morale`), and by **any class that buys a Zyn can** (sets
`S.zynOn`). The gate `moraleOn()` (= `S.flags.morale || S.zynOn`) drives
the HUD display and tier effects; class-specific morale *changes* still
key on `flags.command` (Captain) / `flags.sceneTime` (Ray). Different
triggers, shared HUD display, shared tier effects.

**Zyn can** (`STORE` item `zynCan:true`): on purchase grants +3 morale
and 15 pouches (`S.inv.zyn`), and sets `S.zynOn`. While the can lasts the
crew can *climb* toward 5 via good calls (Captain/Ray through their own
triggers; other classes through a generic good-save/bad-call block, all
routed via `gainMorale`/`loseMorale`). `showResult` burns 2 pouches per
call; at 0 it **slams morale to 0, clears `S.zynOn`, and sets
`S.zynCrashed`** — the comedown. `S.zynCrashed` keeps `moraleOn()` true
(so MUTINY tier penalties persist for the rest of the shift) and makes
`gainMorale` a no-op (morale is frozen at 0 — no recovery, and a second
can won't re-activate it). Intended play: front-load the can, peak while
it lasts, and time the burnout to land near quarters.

```
MORALE_TIERS:
  0 MUTINY     +1 holding per call, −2 pts/call (red, death-spiral)
  1 TIRED      −1 pt/call
  2 STEADY     neutral (Captain's starting tier)
  3 RUNNING HOT +2% home/stop
  4 RUNNING HOT +4% home/stop, +2 pts/call (same tier, hotter)
  5 DIALED IN  +6% home/stop, +4 pts/call (top tier; Ray's Zyn-race goal; `S.moraleLocked` makes it permanent)
```

Tiers are applied uniformly in `showResult` after the gain/loss block.
Captain drops −2 ★ on bad calls ("easily lost"); Ray moves ±1 ★ (right
call +1, wrong call −1). Ray's climb is **upside-only**: `effMoraleIdx()`
floors his effective tier at STEADY (morale 0–2 = neutral), so wrong
calls only cost progress toward the 3/4/5 bonuses, never an active
penalty. The single exception is `S.zynCrashed` (failed Zyn race), which
reads through to real MUTINY at 0. See his Zyn race in the class table
and the Zyn section below.

---

## Heat / HOLDING + MCI triage last stand

`S.backlog` ("HOLDING") is the second loss axis — calls stacking up. `HEAT_CAP` is **10**. When `advance()` sees `backlog>=HEAT_CAP` it no longer instant-fails — it fires **`renderTriage()`**, a START-triage mini-game (the rare last stand). Each patient is sorted IMMEDIATE/DELAYED/MINOR/DECEASED (`TRIAGE` bank, `TRIAGE_TEACH` explains each): a **correct sort drops HOLDING by 1**; a **wrong sort while still maxed (backlog>=cap, i.e. you've cleared none) → `failScreen()`**; once you've cleared ≥1 a miss just doesn't clear that patient. Round runs up to 10 patients (or until HOLDING 0). Final HOLDING = 10 − (correct); **all 10 right → 0 (clean slate)**, then `renderTriageDone()` → `nextStop()` resumes the run. Composure score still uses `HEAT_CAP`/`peakHeat`.
## Routes

Three routes from Lincoln Heights → quarters. Each has `mods` that
modify event probabilities (`scav`, `road`, `crew`, `filth`, `barrier`,
`empty`, `transport`).

- **DOWN MAIN · FAST + LOADED** — high call density, most transports,
  heavy Skid Row near quarters
- **MISSION & ALAMEDA · BALANCED** — average everything
- **AROUND THE 5 · SLOW + SAFE** — fewest transports/barriers, lots of
  empty stops

Route choice fires:
- Once at start (after S&M)
- Once mid-route at 50% progress (auto-trigger)
- Once after every required transport for non-Dave classes
  (via `S._needsHospitalRoute` flag)

---

## The transport flow

When `r.transport && r.saved===true` fires:
- **Diesel Bolus Dave** (`flags.fast`): no penalty (free, every time).
- **Holding an Energy Drink** (`S.inv.energy > 0`): spends one charge to
  absorb the reset — no penalty, no hospital re-route. Each Energy Drink
  bought (`give:{energy:1}`, $15) = one transport protected. This is a
  rationed, purchasable version of Dave's perk for the other classes.
- **Everyone else**: progress −30%, sets `S._needsHospitalRoute = true`.
  Next `nextStop()` triggers `chooseRouteScreen('hospital')` before
  incrementing the stop counter.

Energy charges show in `suppliesStrip()` as the `FUEL` chip when held.

---

## The ripple system

Every medical call has a chance of spawning a downstream consequence
(`RIPPLES.good` / `RIPPLES.bad`). Good outcomes → 55% chance of positive
ripple; bad outcomes → 55% chance of negative; mid outcomes → 30%
either way. Ripples modify progress, holding, score, supplies, and/or
trigger a scavenger find.

---

## The exposure system (Oregon-Trail-style "diseases")

`EXPOSURES` fires as its own event type during nextStop, scaling with
Skid Row proximity. Each exposure adds to `S.exposed` (cumulative,
displayed in HUD as `EXPOSED N`) and `S.expoLog` (titles listed on the
win screen under "WHAT YOU TOOK HOME").

The urgent BBP clock (`S.sick`, separate from `S.exposed`) is started
only by certain catastrophes (`CATAS` entries with `kind:'needle'`) and
ticks down each `advance()`; reaching 0 triggers `sickFailScreen()`.

---

## Environmental obstacles & universal counters

Four event types are **role-gated** — one class clears them automatically
(free, no item, best payoff), and the renderer/resolver branches on that:

| Obstacle | Specialist (auto) | Counter item (one-use) |
|---|---|---|
| Road hazard (`ROADS`) | Engineer / AO (`flags.fixer`) | `toolroll` |
| Barrier (`BARRIERS`) | AO (`S.cls==='ao'`) | `halligan` (everyone starts with 1) |
| Contamination (`FILTHS`) | Engineer (`S.cls==='engineer'`) | `deconkit` |
| Crew check (`CREWCHECKS`) | Captain (`S.cls==='captain'`) | `protocard` |

So **no class is ever locked out of an obstacle** — any class can carry a
cheap consumable as insurance. Each counter follows the halligan pattern:
the render function offers a two-button choice (use the item vs. eat it)
when the player isn't the specialist but holds the item; the resolver
decrements the item and grants partial credit. Payoff tiers are tuned
**specialist (free, best) > item-user (one-use, good) > nothing
(penalty)** so specialists keep their edge and the "every seat earns its
keep" lesson survives.

Counter items live in **`STORE`** (cheap: $30–40) and **`SCAVS`**
(findable on the trail), and are registered in **`COUNTS`** (tracked
consumables, not `STANDARD`). They surface in `suppliesStrip()` only when
held (like Zyn), as `TOOLS` / `DECON` / `SOP` chips.

---

## After-Action Review (the learning debrief)

The learning payload of the game. Every clinical decision is logged as a
**concept** (hit/miss) into `S.concepts` (`{ label: {hit,miss} }`), then
the three end screens (`winScreen` / `failScreen` / `sickFailScreen`)
render `aarBlock()` — a personalized study list: **REVIEW BEFORE NEXT
SHIFT** (any concept missed at least once) and **RAN IT CLEAN** (hit,
never missed).

Two logging hooks, both routed through `logConcept(label, correct)`:

1. **`showResult()`** — when `meta.isCall` is set, logs `S.current`'s
   concept with `correct = (tone==='good')`. Because *every* call path
   (`finalizeCall`, det follow-ups, no-supply fallbacks, and the
   `resolveDelegate` / `resolveImprov` / `resolveSendIt` gambles) funnels
   through `showResult` with `isCall:true`, this one hook captures all of
   them.
2. **`pickProc()`** — logs each procedure step under the skill's `PROC`
   name with `correct = (okRaw>=1)`.

Concept labels come from `conceptLabel(call)`:
- Skill calls map via `CALL_SKILL` to their **`PROC` name**, so the
  call-level decision and the step-level executions **merge into one
  concept** (e.g. the OPA call + its procedure steps all aggregate under
  `OROPHARYNGEAL AIRWAY`). Keeps the debrief deduplicated.
- Non-skill calls map via `TOPICS` (keyed by call `id`).
- `SKIDCALLS` have no `id`, so they fall back through `TITLE_TOPICS`
  (keyed by uppercased title) and finally to the cleaned title.

**When adding a CALL/SKIDCALL or PROC:** if it teaches a new concept, add
a `TOPICS[id]` (or `TITLE_TOPICS[title]`) entry, or a `CALL_SKILL[id]`
mapping if it runs an existing procedure — otherwise it falls back to its
raw title in the debrief (still works, just less concept-named).

### Field guide (browsable reference)

`guideScreen(i)` — the Oregon-Trail "guidebook": a no-stakes BLS quick
reference reachable from the **title screen** (the `📋 FIELD GUIDE`
button). Content lives in the `GUIDE[]` array (`{t, body}`, body is an
HTML string). `guideScreen()` with no arg shows the topic index; with an
index it shows that card plus PREV / ALL TOPICS / NEXT navigation.
`'guide'` is in `setScreen`'s no-HOME list (like `'learn'`); the screen
provides its own BACK TO TITLE.

Sections distill the same LA County DHS protocol numbers used in the
`PROC` teach text (scope line, assessment framework, normal vitals, the 5
skill sheets, 6 Rights / DICCE, bleeding/shock, cold/heat). **Keep guide
content in sync** when a `PROC` threshold or dose changes — they're
authored to match.

### Re-rep (in-run spaced repetition)

Botch a clinical call and it comes back later in the **same run** for a
second, spaced attempt — "run through it again to learn it."

- `showResult` (the same `meta.isCall` hook): on a `bad` outcome, the call
  `id` is pushed to `S.reReps` with `due: S.stopCount + 2` (a 2-stop
  cooldown so it isn't immediate). Capped at 3 queued; **CALLS-only**
  (`SKIDCALLS` have no `id` to re-serve).
- `nextStop` calls `dueReRep()` before normal call selection; a due entry
  is served immediately (bypassing the skid-bias roll), sets `S._reRep`,
  and is recorded in `S.repped`.
- `renderCall` shows a ↻ **SECOND LOOK** banner when `S._reRep` is set,
  then clears it.
- **Once per call per run** (`S.repped`) — re-botching an already-repped
  call does *not* re-queue it, so it never nags or loops. If the run ends
  before a re-rep fires, the concept still shows in the end-screen AAR.

---

## Scoring (Oregon-Trail-style breakdown)

`winScreen()` shows an itemized shift report. Score formula:

```
subtotal = decisions + patients + speed + composure + cash + supplies
           + scav − expoPenalty
final    = subtotal × class.mult
```

Where:
- decisions = `S.score` (running total from call/proc picks)
- patients = `S.saved*25 − S.lost*30`
- speed = `(16 − S.stopCount) * 4`
- composure = `(HEAT_CAP − S.peakHeat) * 3`
- cash = `S.budget` left over
- supplies = `4*units + 12*equip` remaining in `S.inv`
- scav = `S.scavenged * 5`
- expoPenalty = `S.exposed * 4`

---

## Randomized presentation (token engine)

`makeDemo(call)` rolls per-call surface details: `age` (call.ageMin/ageMax), `male` (random unless the call sets `male`/`female`), `name` (FIRST_M/FIRST_F pools), `loc` (STREETS pool). `applyTokens(str, demo)` substitutes `{age} {name} {loc} {he}/{him}/{his} {man}` (+ capitalized `{He}` etc.) in `scene`/`sceneVars`/`q`/`qVars`/det scenes. Combined with multiple `sceneVars`/`qVars` and shuffled options, every call instance reads differently — but the clinical decision/options/teaching are authored and fixed. **Do NOT randomize clinically-decisive values (vitals, the right answer); only surface flavor.** To vary a call, add `{name}`/`{loc}`/pronoun tokens and more `sceneVars`.
## Shop: standard issue vs. buyable

Most BLS gear is **`STANDARD`** (always on the rig, infinite, never bought or consumed): airway adjuncts (OPA/NPA), BVM, O2, cannula, NRB, suction, gloves, gauze, bandages, blanket, cold packs, oral glucose, strips. `needMet(k)` treats any `STANDARD` key as always satisfied, and `finalizeCall` skips consuming them. The shop (`STORE`) only sells the **scarce/premium** loadout decisions: **AED, Naloxone, Glucometer, Tourniquet** (+ the Zyn/Energy vices). Prices are set so a low-budget class can't grab all four — you prioritize. So a call's `needs` either always passes (standard) or is a real "did you buy it?" gate (the four buyables). To add a new required item, decide standard vs. buyable: standard → add to `STANDARD`; buyable → add to `STORE`.
## Common edits

**Item-gated calls (no procedure):** a non-skill option may carry `needs` (and `consume`); `pickCall` honors it with a no-supply fallback (`noSupplyText`/`noSupplyTeach`/`noSupplySc`/`noSupplySaved`). Used by the gear calls — `arrest`(aed), `resp`(oxygen+nrb), `lowflow`(oxygen+cannula), `bleed`(tourniquet), `wound`(gauze+bandage), `aspir`(suction), `cold`(blanket), `heat`(icepack) — so every shop item is required somewhere.
**Adding a CALL:** copy an existing entry's shape. Required fields:
`id`, `crewCan`, `direct`, `title`, `who`, `scene` or `sceneVars`,
`q` or `qVars`, `options[]` (each option has `l`, `key`, and an outcome
shape: `ok:'good'/'mid'/'bad'`, `sc`, `saved`, `text`, `teach`, plus
optional `skill`, `needs`, `consume`, `transport`, `det`).

**Adding a SKIDCALL:** same as CALL but lives in `SKIDCALLS`. Calls
biased into the pool more heavily as Skid Row proximity rises.

**Adding a PROC step:** `PROC[skill].steps[].o[]` — each step has
`q`/`qV`, `teach`, and `o[]` options where `ok` is `0` / `0.5` / `1`
(or a function returning a number).

**Adding an EXPOSURE:** add to `EXPOSURES[]`. Required: `title`, `who`,
`scene`, `sickAdd`, `heatAdd`, `sc`, `teach`.

**Adding a RIPPLE:** add to `RIPPLES.good[]` or `RIPPLES.bad[]`. Each
ripple object has `title`, `effect`, plus any of `prog`, `heat`, `sc`,
`morale`, `scav`, `inv`/`invDelta`.

---

## Cache busting

After **any** edit that changes user-visible behavior, **bump the service
worker cache version** in `sw.js`:

```js
const CACHE = 'sjt-vN';   // increment N
```

Without bumping, deployed users will keep hitting the cached old
version because `sw.js` is cache-first.

Currently at `sjt-v56`.

---

## Testing locally

It's a static HTML file. Just `open index.html` in a browser. No build
step. No dependencies beyond Google Fonts (which the page loads from the
CDN; falls back gracefully offline).

After service worker has registered once, hard-refresh (⌘+Shift+R) to
bypass the cache when iterating.

---

## Coding conventions

- **No build step.** Plain JS + CSS + HTML in one file. Keep it that way.
- **Single-quote strings** in JS except when interpolating; **double-quote** when
  the string contains apostrophes (avoid escape hell).
- **Curly Unicode quotes** (`"`/`"`/`'`/`'`) inside strings to avoid
  conflicting with the delimiters.
- **Em-dashes** (`—`) in all UI copy — never `--` or ` - `.
- **`var(--body)`, `var(--pixel)`, `var(--crt)`** for fonts. Don't
  hardcode font-family.
- **CSS custom properties** for all colors (`--green`, `--amber`,
  `--red`, `--ink`, etc.). Don't hex-code colors inline.
- **VT323** for body and gameplay text (DOS / Turbo Pascal / Oregon
  Trail vibe). **Press Start 2P** only for the giant game title.
- **All sizes pixel-tuned for 24–60yo readability.** When adding new
  UI, default to 17px+ body, 13px+ for labels.

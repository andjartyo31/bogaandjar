# Design Document

## Overview

The Cat Petting App is a single self-contained HTML file that requires no build step, no server, and no external assets. Everything — markup, styles, SVG, and JavaScript — lives inline. The user interacts with a minimalist SVG cat centred on a pastel page. Each completed pet stroke fires the Reaction Engine, advances the Happiness Bar, spawns particles, plays a synthesised sound, and increments a persistent Pet Counter. Cosmetic milestone rewards trigger at 50, 100, and 500 total pets. When the user stops interacting the cat returns to an idle breathing/blinking loop.

The design deliberately avoids frameworks and build tooling. Tailwind CSS is loaded from its CDN Play script (a single `<script>` tag), which is the one permitted network reference — it delivers a self-contained runtime that inlines all utility classes and adds no external stylesheet dependency at runtime. All other resources are inline.

---

## Architecture

### High-Level Structure

```
index.html
├── <head>
│   ├── Tailwind CDN Play script
│   └── <style> — custom keyframes, CSS variables, cubic-bezier transitions
├── <body>  — Tailwind utility classes for layout and pastel palette
│   ├── #app-container        — centred flex column, viewport-height
│   ├── #cat-stage            — SVG cat + overlay decorations
│   │   ├── <svg id="cat">    — cat illustration
│   │   └── #overlay          — bow / hat milestone overlays (positioned absolute)
│   ├── #happiness-bar-wrap   — label + progress track
│   └── #hud                  — pet counter label + mute toggle button
└── <script>
    ├── StateStore             — central reactive state object
    ├── PettingEngine          — pointer / touch event handling
    ├── ReactionEngine         — state machine for 5 reaction states
    ├── ParticleSystem         — DOM particle spawning and LRU eviction
    ├── AudioEngine            — Web Audio API synthesis
    ├── HappinessController    — bar fill logic and idle decay
    ├── MilestoneManager       — threshold detection and cosmetic reward display
    └── IdleController         — idle timer, breathing animation, random blink
```

### Data Flow

```
User gesture (mouse / touch)
        │
        ▼
  PettingEngine ──► StateStore.petCount++
        │                    │
        │                    ▼
        │            MilestoneManager (checks thresholds)
        │
        ▼
  ReactionEngine ──► applies CSS class to <svg id="cat">
        │
        ├──► ParticleSystem.spawn(type, count)
        └──► AudioEngine.play(sound)

HappinessController listens to petCount changes (fills bar)
HappinessController also runs a 10 s idle decay interval
IdleController runs a 3 s idle timeout; sets cat to idle CSS state
```

---

## Components and Interfaces

### StateStore

A plain object that holds all runtime state. No framework reactivity — consumers poll or subscribe via a minimal `on(event, fn)` / `emit(event)` micro-event bus embedded in the same object.

```js
StateStore = {
  petCount: Number,          // loaded from localStorage on init
  happiness: Number,         // 0–100, session-only
  isMuted: Boolean,
  currentReaction: String,   // 'happy' | 'playful' | 'sleepy' | 'surprised' | 'ticklish' | null
  previousReaction: String,
  isAnimating: Boolean,      // true while a reaction animation is in progress
  isIdle: Boolean,
  milestonesFired: Set,      // Set<50 | 100 | 500> — per-session, prevents re-fire
  // micro-event bus
  on(event, fn),
  emit(event, payload),
}
```

### PettingEngine

Attaches `pointerdown`, `pointermove`, `pointerup`, and `pointercancel` listeners to the SVG cat element. Uses a 100 ms throttle (via `Date.now()` delta) to limit `petMove` events. On `pointerup` / touch-end inside the Pet_Zone it emits `petComplete`.

**Public interface:**

```js
PettingEngine.init(catEl)
// Emits via StateStore: 'petComplete'
```

**Throttle logic:** stores `lastMoveTime`; a move event is processed only when `now - lastMoveTime >= 100`.

**Boundary exit:** on `pointermove` with `buttons === 0` (button released outside element), pauses tracking.

### ReactionEngine

A state machine with five states. Maintains `previousReaction` to enforce the no-repeat rule. If the random pick equals `previousReaction`, it re-picks once.

```
States: happy | playful | sleepy | surprised | ticklish
```

On `petComplete`:
1. Checks `StateStore.isAnimating` — if true, skips.
2. Picks a reaction, applying the no-repeat rule.
3. Sets `StateStore.isAnimating = true`.
4. Removes all previous reaction CSS classes from `#cat`.
5. Adds the new reaction class (e.g. `cat--happy`).
6. Calls `ParticleSystem.spawn(...)` and `AudioEngine.play(...)` for the reaction.
7. After `Math.max(400, animDuration)` ms, sets `StateStore.isAnimating = false` and emits `reactionComplete`.

**Public interface:**

```js
ReactionEngine.init()
ReactionEngine.react() // called by PettingEngine on petComplete
```

### ParticleSystem

Manages a capped pool of DOM nodes appended to `#app-container` with `position: fixed`.

**Particle object:**

```js
{ el: HTMLElement, createdAt: Number }
```

**Pool:** a `particles` array (max 30). Before spawning, if `particles.length >= 30`, the oldest element is removed from DOM and spliced from the array.

**Spawn flow:**
1. Create a `<span>` with the emoji/text content and CSS classes for the animation.
2. Position it at a random offset within the cat's bounding rect (`getBoundingClientRect`).
3. Push to `particles` array.
4. After animation duration (`800–1400 ms` randomised via `animation-duration` CSS property), remove from DOM and splice from `particles`.

**Public interface:**

```js
ParticleSystem.spawn(type: 'heart' | 'sparkle' | 'zzz' | 'golden', count: number)
```

### AudioEngine

Wraps the Web Audio API in a lazy-init pattern (creates `AudioContext` on first user interaction to satisfy browser autoplay policy).

**Sounds:**

| Name  | Synthesis technique |
|-------|-------------------|
| purr  | Two `OscillatorNode`s at ~80 Hz and ~120 Hz (slight frequency modulation) with a `GainNode`; fades in and out over 600 ms |
| meow  | Single `OscillatorNode` sweeping from 400 Hz → 900 Hz → 500 Hz over 300 ms via `frequency.linearRampToValueAtTime` |
| boop  | Short `OscillatorNode` at 600 Hz with 80 ms attack/decay envelope |

All sounds route through a master `GainNode` whose gain is set to 0 when muted.

**Public interface:**

```js
AudioEngine.init()
AudioEngine.play(sound: 'purr' | 'meow' | 'boop')
AudioEngine.setMuted(muted: Boolean)
```

**Latency:** `AudioContext.currentTime` is used for all scheduling; playback starts at `ctx.currentTime + 0.001` to meet the ≤50 ms requirement.

### HappinessController

Listens to `petComplete` events. Increments `happiness` by 5 (capped at 100). Updates the CSS width of `#happiness-fill`. On reaching 100 triggers `ParticleSystem.spawn('heart', 10)`.

Idle decay: a `setInterval` running every 1000 ms checks whether the user has been idle for ≥10 s (tracked via `lastPetTime`). If so, decrements `happiness` by 2 per tick, clamped at 0, and updates the bar.

**Public interface:**

```js
HappinessController.init()
HappinessController.onPet()
```

### MilestoneManager

On every `petComplete`, reads `StateStore.petCount`. For each threshold in `[50, 100, 500]` that has not yet been in `milestonesFired` and is now ≤ `petCount`, fires the milestone.

**Milestone effects:**

| Threshold | Effect |
|-----------|--------|
| 50  | `ParticleSystem.spawn('golden', 15)` for 10 s (repeated bursts every 1 s) |
| 100 | 50-pet effect + show `#bow-overlay` for 10 s |
| 500 | 50-pet effect + show `#hat-overlay` for 10 s |

After 10 s the interval is cleared and overlays are hidden.

**Public interface:**

```js
MilestoneManager.init()
MilestoneManager.check(petCount: Number)
```

### IdleController

Sets a 3 s `setTimeout` that resets on every `petComplete`. When it fires, adds CSS class `cat--idle` to `#cat` and sets `StateStore.isIdle = true`. The idle class triggers the breathing keyframe animation via CSS. A separate `setInterval` (3–7 s random) adds and removes `cat--blink` for the random blink.

On `petComplete`, clears both timers, removes `cat--idle` and `cat--blink`, and restarts.

**Public interface:**

```js
IdleController.init()
IdleController.reset()   // called by PettingEngine on petComplete
```

---

## Data Models

### SVG Cat Structure

The cat is a single `<svg>` element with named child groups. All animated parts have stable `id` attributes so JavaScript and CSS can target them.

```
<svg id="cat" viewBox="0 0 200 220">
  <g id="cat-body">
    <ellipse id="body-main" />        <!-- torso -->
    <ellipse id="head" />             <!-- head circle -->
    <g id="ear-left">
      <polygon id="ear-left-outer" />
      <polygon id="ear-left-inner" />
    </g>
    <g id="ear-right">
      <polygon id="ear-right-outer" />
      <polygon id="ear-right-inner" />
    </g>
    <g id="face">
      <g id="eyes">
        <ellipse id="eye-left" />
        <ellipse id="eye-right" />
        <!-- reaction overlays (happy arcs, dilated pupils) hidden by default -->
        <path id="eye-left-happy" class="hidden" />
        <path id="eye-right-happy" class="hidden" />
      </g>
      <ellipse id="nose" />
      <g id="whiskers">
        <line id="whisker-l1" /><line id="whisker-l2" /><line id="whisker-l3" />
        <line id="whisker-r1" /><line id="whisker-r2" /><line id="whisker-r3" />
      </g>
    </g>
    <path id="tail" />
  </g>
</svg>
```

### CSS Reaction Classes Applied to `#cat`

| Class | Affected elements | Mechanism |
|-------|-----------------|-----------|
| `cat--happy` | `#eye-left/right` hidden, `#eye-left/right-happy` shown; `#head` scale-up | CSS class toggle + transition |
| `cat--playful` | `#ear-left/right` rotate ±15°, `#head` rotate 10° | `@keyframes ear-wiggle`, `@keyframes head-tilt` |
| `cat--sleepy` | `#eye-left/right` scaleY(0.3), `#body-main` scaleY(1.05) | `@keyframes slow-blink`, `@keyframes stretch` |
| `cat--surprised` | `#eye-left/right` scaleX(1.3) scaleY(1.3), whiskers translateX ±3px | `@keyframes dilate`, `@keyframes whisker-twitch` |
| `cat--ticklish` | `#cat-body` rotate ±5° alternating, `#tail` wiggle | `@keyframes body-roll`, `@keyframes tail-shake` |
| `cat--idle` | `#cat-body` scaleY oscillation 1→1.03→1 | `@keyframes breathe` (infinite, 2–4 s) |
| `cat--blink` | `#eye-left/right` scaleY(0.05) → scaleY(1) | `@keyframes blink` (200 ms, one-shot) |

### Happiness Bar DOM

```html
<div id="happiness-bar-wrap">
  <span id="happiness-label">Love</span>
  <div id="happiness-track">
    <div id="happiness-fill" style="width: 0%"></div>
  </div>
</div>
```

`#happiness-fill` width is set via inline style. The CSS transition (`transition: width 300ms cubic-bezier(0.34, 1.56, 0.64, 1)`) handles the animated fill change.

### HUD DOM

```html
<div id="hud">
  <span id="pet-counter-label">🐾 <span id="pet-count">0</span> pets</span>
  <button id="mute-toggle" aria-label="Toggle sound">🔊</button>
</div>
```

### StateStore Shape (TypeScript-style annotation for documentation)

```ts
interface AppState {
  petCount: number;           // persisted in localStorage['catPetCount']
  happiness: number;          // 0–100, session-only
  isMuted: boolean;           // session-only
  currentReaction: ReactionState | null;
  previousReaction: ReactionState | null;
  isAnimating: boolean;
  isIdle: boolean;
  milestonesFired: Set<50 | 100 | 500>;
  lastPetTime: number;        // Date.now() of last petComplete
}

type ReactionState = 'happy' | 'playful' | 'sleepy' | 'surprised' | 'ticklish';
```

### localStorage Schema

| Key | Type | Description |
|-----|------|-------------|
| `catPetCount` | `string` (integer) | Cumulative pet count. Read on load; written within 500 ms of each increment. Absent key treated as 0. |

### Particle DOM Node

```html
<span class="particle particle--heart" style="
  left: {x}px; top: {y}px;
  animation-duration: {800–1400}ms;
">❤️</span>
```

Particles are `position: fixed`, pointer-events: none. The keyframe `@keyframes float-up` moves them `translateY(-{60–120}px)` and fades `opacity 1 → 0`.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Happiness bar fill is monotonically bounded

*For any* sequence of pet strokes, the Happiness Bar fill level SHALL always remain within [0, 100]; incrementing from below 100 by 5 SHALL never exceed 100, and idle decay SHALL never drop below 0.

**Validates: Requirements 3.2, 3.5**

### Property 2: Reaction state no-repeat

*For any* sequence of two consecutive pet strokes, the Reaction State selected for the second stroke SHALL differ from the Reaction State selected for the first stroke.

**Validates: Requirements 4.7**

### Property 3: Particle pool cap

*For any* sequence of particle spawn calls, the number of simultaneously active particles SHALL never exceed 30; each call that would breach the cap SHALL first evict the oldest active particle.

**Validates: Requirements 5.5**

### Property 4: Pet counter persistence round-trip

*For any* pet count value written to localStorage, re-reading `catPetCount` from localStorage and initialising the counter SHALL yield the same integer value.

**Validates: Requirements 8.3, 8.4**

### Property 5: Mute suppresses audio without side effects

*For any* reaction that triggers a sound and any mute state, when muted the audio output gain SHALL be 0 and all visual animations and game-state changes SHALL proceed identically to the unmuted case.

**Validates: Requirements 6.4**

### Property 6: Milestone effect fires exactly once per threshold per session

*For any* pet count sequence that crosses a milestone threshold (50, 100, or 500) one or more times in a single session, the cosmetic reward effect for that threshold SHALL be activated exactly once.

**Validates: Requirements 9.2, 9.7**

### Property 7: Reaction engine uniform distribution (no bias)

*For any* large sequence of pet strokes (≥500), the empirical frequency of each of the five Reaction States SHALL fall within [10%, 30%], confirming the pseudo-random selection is reasonably uniform and not degenerate.

**Validates: Requirements 4.1**

### Property 8: Petting event throttle

*For any* continuous pointer-move gesture, the number of `petMove` events emitted within any 100 ms window SHALL be at most 1.

**Validates: Requirements 2.3**

---

## Error Handling

### Web Audio API unavailability

`AudioEngine.init()` wraps `new AudioContext()` in a try/catch. If construction fails (or `window.AudioContext` is undefined), `AudioEngine.play()` becomes a no-op. No error is surfaced to the user (Requirement 6.7).

### localStorage unavailability

`StateStore` wraps every `localStorage.getItem` / `setItem` call in a try/catch. On failure, the counter defaults to 0 for the session and writes are silently dropped (Requirement 8.5).

### Pointer events on unsupported browsers

The app falls back to `mousedown` / `mousemove` / `mouseup` and `touchstart` / `touchmove` / `touchend` listeners if the Pointer Events API is unavailable, detected with `'PointerEvent' in window`.

### Animation already in progress

`ReactionEngine.react()` checks `StateStore.isAnimating` and exits early if true. This prevents queuing multiple overlapping reaction animations (Requirement 4.8).

### Particle DOM failure

If `document.createElement` or `appendChild` throws (edge case in sandboxed environments), the exception is caught and the spawn is skipped so the rest of the interaction proceeds normally.

---

## Testing Strategy

### Unit Tests

Unit tests cover deterministic logic using concrete examples:

- **ReactionEngine no-repeat rule**: given `previousReaction = 'happy'` and a seeded RNG that always returns `'happy'`, the engine produces any other state after one re-pick.
- **HappinessController clamping**: happiness at 98 + pet → 100 (not 103); happiness at 1 with decay → 0 (not −1).
- **MilestoneManager threshold detection**: pet count 49 → 50 fires the 50-milestone; count 51 → 55 does not re-fire it.
- **Pet counter localStorage**: write 42, reload, read back 42; absent key → 0.
- **Throttle logic**: two move events 50 ms apart produce one processed event; two events 150 ms apart produce two.

### Property-Based Tests

The app is pure JavaScript with well-defined inputs and outputs on its logic layer, making it suitable for property-based testing. The [fast-check](https://github.com/dubzzz/fast-check) library is used (browser-compatible, CDN-deliverable, no build required).

Each property test runs a minimum of **100 iterations**.

Each test is tagged with a comment in the format:
`// Feature: cat-petting-app, Property N: <property text>`

**Property 1 — Happiness bounds**
Generate: an arbitrary sequence of `[petComplete | idleTick]` events of length 1–200.
Assert: happiness after every event is in [0, 100].
`// Feature: cat-petting-app, Property 1: happiness fill is always within [0, 100]`

**Property 2 — Reaction no-repeat**
Generate: an arbitrary sequence of pet strokes (length 2–100) with a seeded RNG.
Assert: for every adjacent pair `(reaction[i], reaction[i+1])`, they differ.
`// Feature: cat-petting-app, Property 2: consecutive reactions always differ`

**Property 3 — Particle pool cap**
Generate: an arbitrary sequence of `spawn(type, count)` calls (1–50 calls, 1–10 particles each).
Assert: after each call, `particles.length <= 30`.
`// Feature: cat-petting-app, Property 3: active particle count never exceeds 30`

**Property 4 — Pet counter round-trip**
Generate: arbitrary integer pet counts in [0, 10 000].
Assert: `parsePetCount(serializePetCount(n)) === n`.
`// Feature: cat-petting-app, Property 4: localStorage round-trip preserves pet count`

**Property 5 — Mute side-effects**
Generate: arbitrary pet strokes with `isMuted` randomly toggled between strokes.
Assert: `happiness` and `petCount` advance identically regardless of mute state; muted gain node value is 0, unmuted is > 0.
`// Feature: cat-petting-app, Property 5: mute state does not affect non-audio game state`

**Property 6 — Milestone fires once**
Generate: arbitrary sequences of pet counts (including counts that jump over thresholds by multiple increments).
Assert: `milestonesFired` contains each threshold at most once after all increments are applied.
`// Feature: cat-petting-app, Property 6: each milestone fires at most once per session`

**Property 7 — Reaction distribution**
Generate: 500 sequential pet strokes with `Math.random`.
Assert: each of the 5 reaction states appears between 50 and 150 times (10%–30%).
`// Feature: cat-petting-app, Property 7: reaction distribution is reasonably uniform`

**Property 8 — Throttle rate limiting**
Generate: arbitrary sequences of `pointermove` timestamps at intervals between 1 ms and 500 ms.
Assert: within any 100 ms window, at most 1 `petMove` event is emitted.
`// Feature: cat-petting-app, Property 8: petMove events respect 100 ms throttle`

### Integration / Smoke Tests

- Load the HTML file in a headless browser (Playwright); verify `#cat` and `#happiness-fill` are present in the DOM.
- Simulate a pointer drag over `#cat` and confirm `#pet-count` increments.
- Confirm the app renders without console errors in Chrome, Firefox, and Safari.
- Confirm the app renders correctly at 320 px and 1920 px viewport widths.

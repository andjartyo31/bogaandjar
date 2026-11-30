# Implementation Plan: Cat Petting App

## Overview

Build a single self-contained `index.html` file — no build step, no server, no external assets beyond the Tailwind CDN Play script. Each task layer builds on the previous: scaffold → cat illustration → input handling → game logic → audio/visual effects → persistence → tests.

## Tasks

- [ ] 1. Project scaffold — single HTML file with Tailwind CDN and base layout
  - Create `index.html` with `<!DOCTYPE html>`, UTF-8 charset, and viewport meta tag
  - Add the Tailwind CDN Play `<script>` tag as the only external network reference
  - Add a `<style>` block for CSS custom properties (pastel colour palette: soft cream, blush pink, warm gray, lavender) and placeholder `@keyframes` stubs
  - Add `<body>` with `#app-container` (centred flex column, viewport-height), `#cat-stage`, `#happiness-bar-wrap`, and `#hud` skeleton elements using Tailwind utility classes
  - Add `<script>` block containing an empty `StateStore` object, `on(event, fn)` / `emit(event, payload)` micro-event bus, and `DOMContentLoaded` wiring call
  - _Requirements: 1.1, 1.2, 1.5_

- [ ] 2. SVG cat illustration with stable IDs
  - [ ] 2.1 Build the SVG cat body structure
    - Write the `<svg id="cat" viewBox="0 0 200 220">` element inside `#cat-stage` with all child groups and elements matching the design's SVG structure: `#cat-body`, `#body-main`, `#head`, `#ear-left` / `#ear-right` groups with inner/outer polygons, `#face`, `#eyes` group, `#eye-left` / `#eye-right` ellipses, `#eye-left-happy` / `#eye-right-happy` paths (hidden by default), `#nose`, `#whiskers` group with six `<line>` elements, `#tail`
    - Apply pastel fill colours and smooth SVG curves (rounded ellipses for body/head) to meet the minimalist aesthetic
    - Wrap the SVG in a centred container with rounded corners and drop shadow (Requirement 1.4)
    - _Requirements: 1.3, 1.4_
  - [ ] 2.2 Add hover scale transform to the Pet_Zone
    - Add a CSS rule targeting `#cat:hover` that applies `transform: scale(1.03)` with a `transition: transform 200ms cubic-bezier(0.34, 1.56, 0.64, 1)`
    - Verify scale stays within the 1.02–1.05 range specified in the design
    - _Requirements: 10.2_

- [ ] 3. StateStore — central reactive state object
  - Implement the full `StateStore` as a plain object with all fields: `petCount`, `happiness`, `isMuted`, `currentReaction`, `previousReaction`, `isAnimating`, `isIdle`, `milestonesFired` (Set), `lastPetTime`
  - Implement the `on(event, fn)` subscriber registry and `emit(event, payload)` dispatcher
  - On init, read `catPetCount` from `localStorage` (wrapped in try/catch; default 0 if absent or on error) and set `petCount`
  - _Requirements: 8.4, 8.5_

- [ ] 4. PettingEngine — pointer and touch event handling
  - [ ] 4.1 Implement pointer event listeners with 100 ms throttle
    - Attach `pointerdown`, `pointermove`, `pointerup`, and `pointercancel` listeners to `#cat`
    - Store `lastMoveTime`; emit a `petMove` event only when `Date.now() - lastMoveTime >= 100`
    - On `pointerup` inside the Pet_Zone, emit `petComplete` via `StateStore`
    - Add a fallback to `mousedown`/`mousemove`/`mouseup` and `touchstart`/`touchmove`/`touchend` when `'PointerEvent' in window` is false
    - _Requirements: 2.1, 2.2, 2.3_
  - [ ] 4.2 Implement boundary exit pause and re-entry resume
    - On `pointermove` when `event.buttons === 0` (button released outside element), pause tracking by clearing the active-gesture flag
    - Resume tracking when the pointer re-enters the Pet_Zone with the button still held
    - _Requirements: 2.4_
  - [ ]* 4.3 Write property test for petting event throttle (Property 8)
    - Generate arbitrary sequences of `pointermove` timestamps at intervals between 1 ms and 500 ms using fast-check
    - Assert that within any 100 ms window, at most 1 `petMove` event is emitted
    - **Property 8: Petting event throttle**
    - **Validates: Requirements 2.3**

- [ ] 5. HappinessController — bar fill, increment, and idle decay
  - [ ] 5.1 Implement pet increment and bar update
    - Subscribe to `petComplete`; increment `StateStore.happiness` by 5, clamped at 100
    - Set `#happiness-fill` inline `width` style; CSS transition (`300ms cubic-bezier(0.34, 1.56, 0.64, 1)`) on `#happiness-fill` handles the animated fill
    - When happiness reaches 100, call `ParticleSystem.spawn('heart', 10)` (stub until ParticleSystem is built)
    - Write the `#happiness-bar-wrap` DOM: label "Love", `#happiness-track`, `#happiness-fill`
    - _Requirements: 3.1, 3.2, 3.3, 3.4_
  - [ ] 5.2 Implement 10-second idle decay interval
    - Run `setInterval` every 1000 ms; if `Date.now() - StateStore.lastPetTime >= 10000`, decrement `happiness` by 2, clamped at 0, and update bar width
    - Update `StateStore.lastPetTime` on every `petComplete`
    - _Requirements: 3.5_
  - [ ]* 5.3 Write property test for happiness bounds (Property 1)
    - Generate arbitrary sequences of `petComplete` and idle-tick events (length 1–200) using fast-check
    - Assert happiness after every event is within [0, 100]
    - **Property 1: Happiness bar fill is monotonically bounded**
    - **Validates: Requirements 3.2, 3.5**

- [ ] 6. ReactionEngine — 5-state machine with animation lock
  - [ ] 6.1 Implement state selection with no-repeat guard
    - On `petComplete`, check `StateStore.isAnimating`; return early if true
    - Pick a random state from `['happy', 'playful', 'sleepy', 'surprised', 'ticklish']`; if it equals `previousReaction`, re-pick once
    - Update `StateStore.previousReaction` and `StateStore.currentReaction`
    - _Requirements: 4.1, 4.7_
  - [ ] 6.2 Apply reaction CSS class and dispatch side effects
    - Remove all `cat--*` reaction classes from `#cat`; add the new reaction class
    - Set `StateStore.isAnimating = true`
    - Call `ParticleSystem.spawn(...)` and `AudioEngine.play(...)` stubs with the correct arguments per reaction (see design Component table for each state's effects)
    - After `Math.max(400, animDuration)` ms, set `isAnimating = false` and emit `reactionComplete`
    - _Requirements: 4.2, 4.3, 4.4, 4.5, 4.6, 4.8_
  - [ ]* 6.3 Write property test for reaction no-repeat (Property 2)
    - Generate arbitrary sequences of pet strokes (length 2–100) with a seeded RNG using fast-check
    - Assert that for every adjacent pair `(reaction[i], reaction[i+1])` they differ
    - **Property 2: Reaction state no-repeat**
    - **Validates: Requirements 4.7**
  - [ ]* 6.4 Write property test for reaction distribution (Property 7)
    - Generate 500 sequential pet strokes using `Math.random`
    - Assert each of the 5 states appears between 50 and 150 times (10%–30%)
    - **Property 7: Reaction engine uniform distribution (no bias)**
    - **Validates: Requirements 4.1**

- [ ] 7. Per-reaction CSS keyframe animations
  - [ ] 7.1 Implement squash-and-stretch base and Happy / Sleepy animations
    - Add `@keyframes squash-stretch` applied at reaction start: scaleY 0.9 → 1.1 → 1.0 over 300 ms (before settling into reaction pose, full sequence ≤600 ms per Requirement 10.3)
    - `cat--happy`: toggle `#eye-left/right` to `display:none` and `#eye-left/right-happy` to visible; add `transform: scale(1.08)` on `#head`
    - `cat--sleepy`: add `@keyframes slow-blink` (scaleY 1 → 0.3 → 1 over 400 ms on eyes) and `@keyframes stretch` (scaleY 1 → 1.05 on body)
    - _Requirements: 4.2, 4.4, 10.1, 10.3_
  - [ ] 7.2 Implement Playful, Surprised, and Ticklish animations
    - `cat--playful`: add `@keyframes ear-wiggle` (rotate ±15° on ear groups) and `@keyframes head-tilt` (rotate 10° on `#head`)
    - `cat--surprised`: add `@keyframes dilate` (scaleX 1.3 scaleY 1.3 on eyes) and `@keyframes whisker-twitch` (translateX ±3px on whisker lines)
    - `cat--ticklish`: add `@keyframes body-roll` (rotate ±5° alternating on `#cat-body`) and `@keyframes tail-shake` on `#tail`
    - Apply `cubic-bezier` or spring-approximation easing on all deformation transitions (Requirement 10.1)
    - _Requirements: 4.3, 4.5, 4.6, 10.1_

- [ ] 8. IdleController — breathing animation and random blink
  - [ ] 8.1 Implement 3-second idle timeout and breathing keyframe
    - Start a 3 s `setTimeout` on init; reset it on every `petComplete`
    - When it fires, add `cat--idle` to `#cat` and set `StateStore.isIdle = true`
    - Add `@keyframes breathe` (scaleY oscillation 1 → 1.03 → 1, infinite, 2–4 s cycle, applied by `cat--idle`) to the `<style>` block
    - On `petComplete`, clear the timeout, remove `cat--idle` and `cat--blink`, restart the timer
    - _Requirements: 7.1, 7.2, 7.4_
  - [ ] 8.2 Implement random eye-blink interval
    - While in idle state, schedule a `setTimeout` with a random duration between 3000 ms and 7000 ms; on fire, add `cat--blink` to `#cat` for 200 ms then remove it, then reschedule
    - Add `@keyframes blink` (scaleY 1 → 0.05 → 1 over 200 ms, one-shot) for `cat--blink`
    - _Requirements: 7.3_

- [ ] 9. ParticleSystem — DOM particle spawning with 30-particle LRU cap
  - [ ] 9.1 Implement particle spawn and float-up animation
    - Create `<span>` nodes with appropriate emoji (❤️ for heart, ✨ for sparkle, 💛 for golden, `Zzz` text for zzz), `position: fixed`, `pointer-events: none`
    - Position each particle at a random offset within `#cat`'s `getBoundingClientRect()`
    - Set a randomised `animation-duration` between 800 ms and 1400 ms and randomised upward travel between 60 px and 120 px via `@keyframes float-up` (`translateY(-{n}px)` + `opacity 1 → 0`)
    - After animation duration, remove the node from DOM and splice from the `particles` array
    - _Requirements: 5.1, 5.2, 5.3, 5.4_
  - [ ] 9.2 Implement 30-particle LRU cap with oldest-eviction
    - Before each spawn, if `particles.length >= 30`, remove the oldest particle's DOM node and splice it from the array
    - _Requirements: 5.5_
  - [ ]* 9.3 Write property test for particle pool cap (Property 3)
    - Generate arbitrary sequences of `spawn(type, count)` calls (1–50 calls, 1–10 particles each) using fast-check
    - Assert that after each call `particles.length <= 30`
    - **Property 3: Particle pool cap**
    - **Validates: Requirements 5.5**

- [ ] 10. AudioEngine — Web Audio API synthesis and mute toggle
  - [ ] 10.1 Implement lazy AudioContext init and purr/meow/boop synthesis
    - Wrap `new AudioContext()` in a try/catch inside `AudioEngine.init()`; if unavailable, all subsequent `play()` calls are no-ops (Requirement 6.7)
    - Synthesise `purr`: two `OscillatorNode`s at ~80 Hz and ~120 Hz with slight FM, routed through a `GainNode`; fade in/out over 600 ms
    - Synthesise `meow`: single `OscillatorNode` sweeping 400 Hz → 900 Hz → 500 Hz over 300 ms via `frequency.linearRampToValueAtTime`
    - Synthesise `boop`: `OscillatorNode` at 600 Hz with 80 ms attack/decay envelope
    - Schedule all sounds starting at `ctx.currentTime + 0.001` to meet the ≤50 ms latency requirement (Requirement 6.3)
    - _Requirements: 6.1, 6.2, 6.3, 6.7_
  - [ ] 10.2 Implement master GainNode mute toggle and Mute_Toggle button
    - Route all sounds through a master `GainNode`; `setMuted(true)` sets gain to 0, `setMuted(false)` restores it to 1
    - Write the `#hud` DOM: `#pet-counter-label` with `#pet-count` span, and `#mute-toggle` button in a fixed corner
    - Toggle icon between 🔊 and 🔇 on click; update `StateStore.isMuted`
    - _Requirements: 6.4, 6.5, 6.6_
  - [ ]* 10.3 Write property test for mute side effects (Property 5)
    - Generate arbitrary pet strokes with `isMuted` randomly toggled between strokes using fast-check
    - Assert `happiness` and `petCount` advance identically regardless of mute state; assert muted master gain is 0 and unmuted gain is > 0
    - **Property 5: Mute suppresses audio without side effects**
    - **Validates: Requirements 6.4**

- [ ] 11. Pet counter UI and localStorage persistence
  - [ ] 11.1 Implement counter increment and localStorage write
    - On `petComplete`, increment `StateStore.petCount` by 1 and update `#pet-count` text content
    - Write `localStorage.setItem('catPetCount', petCount)` within 500 ms of increment (wrapped in try/catch; silently drop on error)
    - _Requirements: 8.1, 8.2, 8.3, 8.5_
  - [ ]* 11.2 Write property test for pet counter round-trip (Property 4)
    - Generate arbitrary integer pet counts in [0, 10 000] using fast-check
    - Assert `parsePetCount(serializePetCount(n)) === n`
    - **Property 4: Pet counter persistence round-trip**
    - **Validates: Requirements 8.3, 8.4**

- [ ] 12. MilestoneManager — threshold detection and cosmetic rewards
  - [ ] 12.1 Implement threshold detection and golden sparkle effect
    - On every `petComplete`, check each threshold in `[50, 100, 500]` not yet in `milestonesFired`; fire if `petCount >= threshold`
    - Add threshold to `milestonesFired` immediately to prevent re-fire within session
    - For all milestones: start a `setInterval` that calls `ParticleSystem.spawn('golden', 15)` once per second; clear after 10 s
    - _Requirements: 9.1, 9.2, 9.3, 9.7_
  - [ ] 12.2 Implement bow and hat overlays for 100 and 500 milestones
    - Add `#bow-overlay` and `#hat-overlay` elements (SVG inline or CSS shapes) inside `#cat-stage`, hidden by default via `display:none`
    - When 100-pet milestone fires, show `#bow-overlay`; when 500-pet milestone fires, show `#hat-overlay`
    - After 10 s, hide the respective overlay and stop the golden sparkle interval
    - _Requirements: 9.4, 9.5, 9.6_
  - [ ]* 12.3 Write property test for milestone fires-once guarantee (Property 6)
    - Generate arbitrary sequences of pet counts (including counts that jump over thresholds) using fast-check
    - Assert `milestonesFired` contains each threshold at most once after all increments are applied
    - **Property 6: Milestone effect fires exactly once per threshold per session**
    - **Validates: Requirements 9.2, 9.7**

- [ ] 13. Checkpoint — wire all modules together and verify core flow
  - Connect all module init calls in `DOMContentLoaded`: `StateStore`, `AudioEngine.init()`, `PettingEngine.init(catEl)`, `ReactionEngine.init()`, `HappinessController.init()`, `IdleController.init()`, `MilestoneManager.init()`
  - Confirm that a pointer drag over `#cat` increments `#pet-count`, fills the happiness bar, triggers a reaction CSS class, and spawns particles
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 14. Touch responsiveness and mobile polish
  - Set `touch-action: none` on `#cat` to prevent scroll interference during petting gestures
  - Verify the layout adapts correctly at 320 px viewport width: cat scales down, bar and HUD remain visible and tappable
  - Add `user-select: none` and `-webkit-tap-highlight-color: transparent` to prevent text selection and tap flash on mobile
  - Confirm functional parity between touch and mouse input paths (Requirement 1.6)
  - _Requirements: 1.5, 1.6_

- [ ] 15. Set up fast-check for property-based tests
  - Add a `<script src="https://cdn.jsdelivr.net/npm/fast-check/...">` tag in a separate `tests.html` file (or inline in `index.html` behind a `?test` query param guard) so the PBT library is available without a build step
  - Expose the testable pure-logic functions (`serializePetCount`, `parsePetCount`, throttle logic, `ReactionEngine.react`, `HappinessController.onPet`, `ParticleSystem.spawn`, `MilestoneManager.check`) from the module scope so test code can call them directly
  - Write a minimal test runner that logs pass/fail to the console for each property
  - _Requirements: design Testing Strategy section_

- [ ] 16. Final checkpoint — full property-based test run
  - Run all eight property tests (Properties 1–8) and confirm each passes for ≥100 iterations
  - Verify the app renders without console errors at 320 px and 1920 px viewport widths
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints 13 and 16 ensure incremental validation at logical milestones
- Property tests (tasks 4.3, 5.3, 6.3, 6.4, 9.3, 10.3, 11.2, 12.3) validate universal correctness properties from the design document
- The entire app must remain a single `index.html` file; test scaffolding may live in a separate `tests.html`
- Tailwind CDN Play is the only permitted external network reference

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "3"] },
    { "id": 2, "tasks": ["2.2", "4.1"] },
    { "id": 3, "tasks": ["4.2"] },
    { "id": 4, "tasks": ["5.1", "6.1"] },
    { "id": 5, "tasks": ["5.2", "6.2", "8.1"] },
    { "id": 6, "tasks": ["7.1", "8.2"] },
    { "id": 7, "tasks": ["7.2", "9.1"] },
    { "id": 8, "tasks": ["9.2", "10.1"] },
    { "id": 9, "tasks": ["10.2", "11.1"] },
    { "id": 10, "tasks": ["12.1"] },
    { "id": 11, "tasks": ["12.2"] },
    { "id": 12, "tasks": ["13"] },
    { "id": 13, "tasks": ["14", "15"] },
    { "id": 14, "tasks": ["4.3", "5.3", "6.3", "6.4", "9.3", "10.3", "11.2", "12.3"] },
    { "id": 15, "tasks": ["16"] }
  ]
}
```

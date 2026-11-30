# Requirements Document

## Introduction

The Cat Petting App is a self-contained, single-page clicker web application delivered as one HTML file. The user pets an on-screen minimalist SVG cat using mouse or touch input. Petting triggers one of five randomised reaction states, advances a happiness bar, generates particles and Web Audio API sound effects, and accumulates a persistent pet counter with cosmetic milestone rewards at 50, 100, and 500 pets. The app targets modern mobile and desktop browsers and requires no external assets, servers, or build tools.

## Glossary

- **App**: The single HTML file that constitutes the entire cat petting application.
- **Cat**: The interactive SVG/CSS illustration of a minimalist cat displayed in the centre of the page.
- **Pet_Zone**: The clickable/touchable bounding area of the Cat that registers petting input.
- **Petting_Engine**: The JavaScript module responsible for detecting petting gestures and computing their intensity.
- **Reaction_Engine**: The JavaScript module that randomly selects and applies one of the five reaction states in response to a pet stroke.
- **Reaction_State**: One of the five named cat behaviours: Happy, Playful, Sleepy, Surprised, or Ticklish.
- **Happiness_Bar**: The visual progress meter that reflects accumulated petting within the current session.
- **Particle_System**: The subsystem that spawns and animates floating visual particles (hearts, sparkles, Zzz notes).
- **Audio_Engine**: The Web Audio API–based subsystem that programmatically synthesises and plays sound effects.
- **Pet_Counter**: The cumulative count of all pets ever given, persisted in localStorage.
- **Milestone**: A threshold value of the Pet_Counter (50, 100, or 500) at which a temporary cosmetic reward is displayed.
- **Idle_Timer**: A timer that fires when the user has not interacted with the Pet_Zone for 3 consecutive seconds.
- **Mute_Toggle**: The on-screen button that enables or disables Audio_Engine output.

---

## Requirements

### Requirement 1: Visual Layout and Cat Illustration

**User Story:** As a user, I want to see a cute, minimalist cat centred on a pastel-themed page so that the app is immediately inviting and visually coherent.

#### Acceptance Criteria

1. THE App SHALL render all content within a single HTML file that includes inline CSS and JavaScript, with no references to external stylesheets, scripts, or image assets.
2. THE App SHALL apply a pastel colour palette consisting of soft cream, blush pink, warm gray, and subtle lavender as the primary background and accent colours.
3. THE App SHALL display the Cat as a vector illustration composed of SVG or pure CSS shapes, including smooth curves, two eyes, a nose, whiskers, and two ears.
4. THE Cat SHALL be presented inside a centred container with rounded corners and a smooth drop shadow.
5. THE App SHALL be fully responsive, adapting layout and Cat scale so that all interactive elements remain accessible on viewport widths from 320 px to 2560 px.
6. THE App SHALL support touch input on mobile devices with the same functional parity as mouse input on desktop browsers.

---

### Requirement 2: Petting Gesture Detection

**User Story:** As a user, I want petting the cat with mouse drags or touch strokes to register as deliberate input so that the app responds to natural, continuous gestures rather than single clicks.

#### Acceptance Criteria

1. WHEN the user moves the pointer or a touch point continuously over the Pet_Zone, THE Petting_Engine SHALL register each pixel of movement as petting input.
2. WHEN the user lifts the mouse button or ends a touch gesture over the Pet_Zone, THE Petting_Engine SHALL treat the gesture as a completed pet stroke and increment the Pet_Counter by one.
3. WHILE the pointer or touch point is held down and moving within the Pet_Zone, THE Petting_Engine SHALL emit a petting event no more frequently than once every 100 ms to prevent event flooding.
4. IF the pointer or touch point exits the Pet_Zone boundary during an active gesture, THEN THE Petting_Engine SHALL pause gesture tracking until the pointer re-enters the Pet_Zone with the button still held.

---

### Requirement 3: Happiness Bar

**User Story:** As a user, I want to see a visual meter fill up as I pet the cat so that I get immediate feedback showing my petting progress.

#### Acceptance Criteria

1. THE App SHALL display the Happiness_Bar as a horizontal progress element labelled "Happiness" or "Love" visible at all times during a session.
2. WHEN a pet stroke is completed, THE Happiness_Bar SHALL increase its fill level by a fixed increment of 5 percentage points, up to a maximum of 100%.
3. WHILE the Happiness_Bar is below 100%, THE App SHALL animate the fill change using a CSS transition with a duration between 200 ms and 400 ms.
4. WHEN the Happiness_Bar reaches 100%, THE Happiness_Bar SHALL remain at 100% and THE Particle_System SHALL emit a burst of at least 10 heart particles.
5. WHEN the user has not interacted with the Pet_Zone for 10 consecutive seconds, THE Happiness_Bar SHALL decrease its fill level by 2 percentage points per second until it reaches 0%.

---

### Requirement 4: Random Reaction Engine

**User Story:** As a user, I want each petting session to trigger one of several delightful cat reactions so that the experience stays surprising and engaging.

#### Acceptance Criteria

1. WHEN a pet stroke is completed, THE Reaction_Engine SHALL select one Reaction_State from the pool of five states (Happy, Playful, Sleepy, Surprised, Ticklish) using a uniform pseudo-random distribution.
2. WHEN the Happy Reaction_State is selected, THE Cat SHALL display closed-arc eyes (^ ^), THE Particle_System SHALL emit floating heart particles, and THE Audio_Engine SHALL play the purr sound effect.
3. WHEN the Playful Reaction_State is selected, THE Cat SHALL animate an ear wiggle and a head tilt, and THE Audio_Engine SHALL play the meow sound effect.
4. WHEN the Sleepy Reaction_State is selected, THE Cat SHALL animate a slow stretch and a slow blink, and THE Audio_Engine SHALL play no sound (silent state).
5. WHEN the Surprised Reaction_State is selected, THE Cat SHALL animate dilated eyes and twitching whiskers, and THE Audio_Engine SHALL play the boop sound effect.
6. WHEN the Ticklish Reaction_State is selected, THE Cat SHALL animate a slight body roll and a tail shake.
7. THE Reaction_Engine SHALL ensure the same Reaction_State is not selected on two consecutive pet strokes; if the random selection matches the previous state, THE Reaction_Engine SHALL re-select once.
8. WHEN any Reaction_State animation begins, THE App SHALL complete that animation before a new Reaction_State animation may start, with a minimum animation duration of 400 ms.

---

### Requirement 5: Particle System

**User Story:** As a user, I want to see charming floating particles during interactions so that petting the cat feels rewarding and visually lively.

#### Acceptance Criteria

1. WHEN a Happy or Playful Reaction_State is active, THE Particle_System SHALL spawn between 3 and 7 heart or sparkle particles originating from the Cat's body area.
2. WHEN the Sleepy Reaction_State is active, THE Particle_System SHALL spawn between 1 and 3 "Zzz" text particles originating near the Cat's head.
3. WHEN particles are spawned, THE Particle_System SHALL animate each particle moving upward between 60 px and 120 px over a duration between 800 ms and 1400 ms before fading out to opacity 0.
4. WHEN a particle's animation completes, THE Particle_System SHALL remove the particle's DOM node.
5. THE Particle_System SHALL support a maximum of 30 simultaneously active particles; IF a new particle would exceed this limit, THEN THE Particle_System SHALL remove the oldest active particle before spawning the new one.

---

### Requirement 6: Web Audio Engine

**User Story:** As a user, I want to hear cute, synthesised sound effects when I pet the cat so that the experience is multi-sensory without requiring any audio file downloads.

#### Acceptance Criteria

1. THE Audio_Engine SHALL synthesise all sound effects programmatically using the Web Audio API, with no references to external audio files or data URIs containing audio data.
2. THE Audio_Engine SHALL provide three distinct synthesised sounds: a purr (continuous low-frequency oscillation), a meow (frequency-swept tone), and a boop (short percussive tone).
3. WHEN a sound effect is triggered, THE Audio_Engine SHALL begin playback within 50 ms of the trigger event.
4. WHEN the Mute_Toggle is in the muted state, THE Audio_Engine SHALL suppress all sound output without affecting any visual animation or game logic.
5. THE App SHALL display the Mute_Toggle as a button in a fixed corner of the viewport, visible at all times.
6. WHEN the user activates the Mute_Toggle, THE App SHALL switch between muted and unmuted states and update the Mute_Toggle icon to reflect the current state.
7. WHERE the browser does not support the Web Audio API, THE App SHALL continue to function without audio and SHALL NOT display an error to the user.

---

### Requirement 7: Idle Animations

**User Story:** As a user, I want the cat to stay alive and animated even when I'm not actively petting it so that the app feels like a living companion rather than a static image.

#### Acceptance Criteria

1. WHEN the Idle_Timer fires (3 seconds after the last petting interaction), THE Cat SHALL enter the idle state.
2. WHILE the Cat is in the idle state, THE Cat SHALL display a continuous subtle breathing animation with a cycle duration between 2 s and 4 s.
3. WHILE the Cat is in the idle state, THE Cat SHALL perform a random eye blink at a random interval between 3 s and 7 s.
4. WHEN the user initiates a new petting gesture, THE Cat SHALL immediately exit the idle state and cancel any active idle animation.

---

### Requirement 8: Pet Counter and Persistence

**User Story:** As a user, I want my total pet count to be saved between visits so that I can see my long-term history with the cat.

#### Acceptance Criteria

1. THE App SHALL display the Pet_Counter as a visible numeric label on the page at all times.
2. WHEN a pet stroke is completed, THE Pet_Counter SHALL increment by one.
3. WHEN the Pet_Counter value changes, THE App SHALL write the updated value to localStorage under the key `catPetCount` within 500 ms.
4. WHEN the App loads, THE App SHALL read the `catPetCount` key from localStorage and initialise the Pet_Counter to that value; IF the key is absent, THE App SHALL initialise the Pet_Counter to 0.
5. WHERE the browser does not support localStorage, THE App SHALL initialise the Pet_Counter to 0 for the session and SHALL NOT display an error to the user.

---

### Requirement 9: Streak Milestones and Cosmetic Rewards

**User Story:** As a user, I want to unlock special visual effects at milestone pet counts so that long-term petting feels progressively rewarding.

#### Acceptance Criteria

1. THE App SHALL define three Milestone thresholds: 50, 100, and 500 total pets.
2. WHEN the Pet_Counter reaches a Milestone threshold for the first time in a session, THE App SHALL activate the corresponding cosmetic reward effect for a duration of 10 seconds.
3. WHEN the 50-pet Milestone is reached, THE App SHALL display a golden sparkle particle burst effect around the Cat.
4. WHEN the 100-pet Milestone is reached, THE App SHALL display a small decorative bow overlay on the Cat in addition to the golden sparkle effect.
5. WHEN the 500-pet Milestone is reached, THE App SHALL display a small decorative hat overlay on the Cat in addition to the golden sparkle effect.
6. WHEN a Milestone effect duration expires, THE App SHALL remove any overlay decorations and cease the golden sparkle particle burst.
7. IF the Pet_Counter passes through multiple Milestone thresholds in a single session, THEN THE App SHALL activate each Milestone effect independently as each threshold is crossed.

---

### Requirement 10: Animation Quality and CSS Physics

**User Story:** As a user, I want the cat's movements and transitions to feel smooth and physically natural so that the app has a polished, premium feel.

#### Acceptance Criteria

1. THE App SHALL apply CSS transitions using cubic-bezier or spring-approximation easing curves for all Cat deformation animations (squash, stretch, hover, reaction states).
2. WHEN the user hovers over the Pet_Zone, THE Cat SHALL apply a subtle scale-up transform between 1.02 and 1.05 using a CSS transition of 150 ms to 300 ms.
3. WHEN a reaction animation begins, THE Cat SHALL apply a squash-and-stretch deformation sequence before settling into the reaction pose, with the full sequence completing within 600 ms.
4. THE App SHALL maintain a rendered frame rate of at least 30 fps on a device with a mid-range mobile GPU during active particle emission and reaction animation.

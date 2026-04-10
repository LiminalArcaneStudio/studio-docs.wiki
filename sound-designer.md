# Sound Designer

**Liminal Arcane — Role Definition Document**
**Version 1.0**

---

## Role Overview

The Sound Designer is responsible for the full audio identity of Liminal Arcane — every sound effect, ambient layer, and piece of music the player hears. This role covers both sound design and music composition, making it one of the most creatively self-contained positions on the team. The Sound Designer is the sole owner of how the game sounds, and that ownership carries significant creative weight.

Audio in games is not a finishing layer — it shapes how every moment feels. The Sound Designer works closely with the Game Director to ensure that the audio direction is established early, evolved deliberately, and delivered in a form the Lead Programmer can integrate cleanly into the engine.

### At a Glance

| Attribute | Details |
|---|---|
| Role Title | Sound Designer |
| Reports To | Game Director |
| Key Collaborators | Game Director, Lead Programmer |
| Primary Scope | SFX, Music Composition, Ambience & Atmosphere |
| Engine Integration | Handled by Lead Programmer — Sound Designer delivers final assets |

---

## Core Responsibilities

### 1. Audio Direction & Identity

Before individual assets are produced, the sonic identity of the game needs to be defined. The Sound Designer leads this in close collaboration with the Game Director:

- Establishing the overall audio direction: tone, palette, stylistic references, and the emotional register the game's sound should occupy
- Developing an audio style guide that documents the approach to SFX, music, and ambience so the direction remains consistent throughout production
- Creating early proof-of-concept audio — test sounds, temp tracks, or reference mixes — to validate the direction before full production begins
- Maintaining audio consistency across the game as new content is added, flagging drift from the established direction early

> **Note — Final Direction**
> The Sound Designer leads the audio direction and brings deep craft expertise to it. The Game Director holds final approval. If there is a disagreement on a direction decision, raise it as a conversation — the door is always open — but the Game Director's decision is final.

---

### 2. Sound Effects

The Sound Designer is responsible for producing all SFX used in the game:

- Player SFX: footsteps, ability activations, combat impacts, item interactions, UI feedback sounds
- Enemy and NPC SFX: vocalizations, movement, attacks, and death sounds
- Environmental SFX: interactive objects, traps, doors, weather, and world-state audio events
- UI SFX: menu navigation, selection confirms, alerts, and system feedback
- Cinematic and cutscene SFX: scripted event sounds and one-shot audio moments
- Producing sounds at the correct format, sample rate, and loudness standard for engine delivery

> **Boundary — Lead Programmer**
> The Sound Designer produces and delivers final SFX assets. All engine-side work — audio event setup, mixer routing, parameter configuration, trigger logic, and middleware integration — is handled by the Lead Programmer. If a sound is not behaving as intended in-engine, raise it with the Lead Programmer rather than attempting to modify engine settings directly.

---

### 3. Music Composition

The Sound Designer composes all music for Liminal Arcane:

- Composing the game's musical identity: themes, leitmotifs, and tonal anchors that carry emotional continuity across the experience
- Producing area and biome music: looping ambient tracks and location-specific compositions that reinforce the sense of place
- Producing dynamic or adaptive music stems that the Lead Programmer can layer and transition between based on game state
- Composing cinematic and cutscene music timed to scripted sequences, delivered in sync with the Game Director's scene timing
- Producing menu and UI music: title screen, pause, and system-level compositions
- Delivering stems, loops, and one-shot pieces in formats and structures specified for integration

> **Note — Adaptive Music**
> If the game uses adaptive or layered music systems (e.g., stems that transition based on combat state, tension, or location), the Sound Designer and Lead Programmer should align early on the technical structure. The Sound Designer composes to the agreed system; the Lead Programmer builds and manages the runtime logic.

---

### 4. Ambience & Atmosphere

The Sound Designer owns the ambient layer of the game's audio:

- Designing ambient soundscapes for each distinct area or biome: background atmosphere, layered environmental textures, and spatial audio beds
- Producing natural and artificial sound loops: wind, water, machinery, crowds, wildlife, and other persistent environmental audio
- Coordinating with the Game Director on which areas require unique ambience versus shared or layered assets
- Ensuring ambient audio complements rather than competes with music and SFX in the mix

---

### 5. Voice Acting & Dialogue Recording *(Extended Scope)*

When voiced dialogue is in scope, the Sound Designer manages the full voice production pipeline:

- Writing recording briefs for each voice contributor: lines, delivery notes, and basic technical guidance to ensure raw recordings arrive in usable condition
- Receiving raw recordings from remote contributors and performing cleanup: noise reduction, EQ, level normalization, and take editing
- Directing retakes remotely when a performance or recording quality needs adjustment
- Delivering final processed voice files to the Lead Programmer for engine integration

> **Note — Scope Activation**
> Voice acting responsibilities are not active until dialogue recording is formally scoped and approved by the Game Director. When that happens, the recording pipeline and brief format will be defined collaboratively before contributors are brought in. Voice contributors record remotely and submit files to the Sound Designer — no centralized recording setup is required.

---

### 6. Asset Delivery & Pipeline

During Pre-Production, the Sound Designer consults with the Lead Programmer on the TDD sections covering audio system architecture, middleware choice, adaptive music structure, and delivery specs. The Sound Designer's input at this stage is essential — these decisions directly constrain all audio work that follows.

Once the TDD is established:

- Delivering all audio files at the correct format, sample rate, bit depth, and loudness normalization standard as defined in the TDD
- Following naming conventions and folder structures established at the start of production
- Providing clear documentation alongside deliveries: what each file is, where it belongs, and any notes relevant to integration
- Communicating proactively when a deliverable is blocked, behind schedule, or needs a scope adjustment
- Participating in regular check-ins with the Game Director to review work-in-progress, align on priorities, and surface problems early

---

## Working With This Role

### Working With the Game Director

The Game Director provides audio direction, references, and context for each area of the game. Expect active collaboration during early production when the audio identity is being established, and ongoing feedback throughout. Bring audio early and often — temp tracks and rough passes are more useful than polished work delivered late.

### Working With the Lead Programmer

The Lead Programmer is the Sound Designer's integration partner. Align early on delivery formats, naming conventions, and the structure of any adaptive music systems. When an audio asset isn't behaving correctly in-engine, the Lead Programmer is the first point of contact.

### What to Expect from This Role

- Audio that serves the game's tone and direction, not just technically adequate sound
- Early direction-setting work before production begins, so the team has a sonic reference point
- Clean, organized deliveries that are ready for integration without additional cleanup
- Proactive communication when a brief is unclear, a deadline is at risk, or a creative direction doesn't feel right

### What This Role Expects from You

- Clear briefs before audio production begins: what the sound or piece needs to communicate, references, and any technical constraints
- Timely feedback during iteration — not just at the point of final delivery
- Early notice when a scope, deadline, or direction is changing
- Respect for the Sound Designer's craft expertise within the established direction

---

## What This Role Is Not

- Engine-side audio implementation — event setup, mixer configuration, trigger logic, and middleware are handled by the Lead Programmer
- Voice casting decisions — who performs a role is a Game Director decision, though the Sound Designer provides input on performance quality
- Visual or art work of any kind — owned by the 2D and 3D Artists
- Community management or marketing content — owned by the Community Manager
- Programming or technical engine work — owned by the Lead Programmer

---

## Summary

The Sound Designer owns everything the player hears — every footstep, ability, ambience layer, and musical theme. It's a role that combines technical precision with deep creative craft, and it covers both sound design and composition in full. The Game Director is an active collaborator on audio direction; the Lead Programmer handles all in-engine integration. Deliver clean assets, communicate early, and bring your full creative voice to the work.

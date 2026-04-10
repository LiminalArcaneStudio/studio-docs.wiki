# Development Methodology

**Liminal Arcane — Studio Documentation**

---

## Overview

Liminal Arcane's development process is adapted from the Software Development Life Cycle (SDLC). The classic SDLC phases have been restructured to fit the realities of indie game development — leaner documentation, creative-first thinking, and small team dynamics. The goal is enough structure to keep work organized and decisions traceable, without overhead that slows things down.

Every project at Liminal Arcane moves through seven phases. Some phases are short; some are long. All of them are intentional.

---

## The Seven Phases

### Phase 1 — Concept

**Goal:** Determine whether an idea is worth pursuing.

A project begins with a [Project Proposal](Project-Proposal-Template). Any team member can submit one. Outside collaborators may also submit a proposal, but this is rare and requires discussion with the full team before submission is accepted for review.

The Game Director reviews all proposals. Approved proposals move to Pre-Production. Rejected proposals receive written feedback.

**Key output:** Approved Project Proposal

**Who owns it:** Project Owner (submits), Game Director (approves)

---

### Phase 2 — Pre-Production

**Goal:** Define the game fully enough that the team can build it confidently.

Pre-Production is the most important phase and the one most studios rush. It ends when the Game Design Document is complete and signed off — not before. No full production work begins until the GDD exists.

Pre-Production includes:
- Writing the Game Design Document (GDD) — owned by the Project Owner and Game Director collaboratively
- Writing the Technical Design Document (TDD) — owned by the Lead Programmer, approved by the Game Director, with artists and Sound Designer consulted on the sections that constrain their work
- Assembling the team and assigning roles
- Establishing the art style (Art Style Guide)
- Establishing the audio direction (Audio Style Guide)
- Prototyping core mechanics to validate assumptions before committing to full production
- Setting up pipelines: version control, folder structure, naming conventions, build workflow
- Defining the first production milestone

**Key outputs:** GDD, TDD, Art Style Guide, Audio Style Guide, working prototype (if applicable)

**Who owns it:** Game Director (production setup, pipelines, GDD approval), Project Owner (narrative and character direction within GDD), Lead Programmer (TDD)

---

### Phase 3 — Production

**Goal:** Build the game.

Production is structured in sprints. Each sprint has a defined set of tasks, a clear owner for each task, and a target completion date. The Game Director manages the sprint backlog and runs check-ins.

Production principles:
- Work in short cycles — ship something testable at the end of every sprint
- Scope is managed actively — if something is taking longer than planned, it gets flagged and resolved, not quietly carried over
- The GDD is the source of truth — changes to design go through the Game Director and are reflected in the GDD before they are built

**Key outputs:** Regular stable builds, updated Milestone & Roadmap

**Who owns it:** Game Director (production management), Lead Programmer (technical execution)

---

### Phase 4 — Alpha

**Goal:** Achieve feature completeness.

Alpha is reached when all core systems and content are implemented, even if rough. The game is playable from start to finish. Alpha is not about polish — it is about confirming that everything that needs to exist, exists.

Alpha criteria:
- All gameplay systems implemented
- All levels and areas present in some form
- Core audio and visual assets in place (may be placeholder quality)
- No progression-blocking bugs

**Key output:** Alpha build

**Who owns it:** Lead Programmer (build stability), Game Director (scope sign-off)

---

### Phase 5 — Beta

**Goal:** Achieve content completeness and prepare for release.

Beta begins when Alpha is signed off. The focus shifts from building to polishing, fixing, and balancing. No new features are added in Beta — if something new is proposed, it goes in the backlog for a post-release update.

Beta includes:
- Bug fixing and stability work
- Performance optimization
- Audio and visual polish
- Balance passes
- Playtesting — internal and, where possible, external
- Platform certification preparation if applicable

**Key output:** Beta build, bug tracker, test results

**Who owns it:** Lead Programmer (technical stability), Game Director (quality sign-off)

---

### Phase 6 — Release

**Goal:** Ship the game.

Release is not a single moment — it is a phase with its own checklist. Store pages, press materials, community announcements, and build certification all happen here. The Community Manager owns the external-facing side; the Lead Programmer owns the build.

**Key output:** Shipped game, press kit, store page

**Who owns it:** Community Manager (external), Lead Programmer (build), Game Director (final approval)

---

### Phase 7 — Post-Release

**Goal:** Support the game and respond to the audience.

Post-Release includes bug patches, balance updates, and any planned DLC or content additions. Each significant update goes through a lightweight version of the same process — scoped, built, tested, released.

**Key output:** Patch notes, updates, DLC (if applicable)

**Who owns it:** Game Director (scope), Lead Programmer (builds), Community Manager (community response)

---

## Sprint Structure

Production (Phase 3) and Beta (Phase 5) are organized into sprints.

| Element | Details |
|---|---|
| Sprint length | 2 weeks |
| Sprint start | Monday — Game Director sets goals and assigns tasks |
| Mid-sprint check-in | Monday of week 2 — async update in team channel |
| Sprint end | Monday of week 3 — review what shipped, what didn't, and why; new sprint begins |
| Backlog | Maintained by Game Director in task management tool |

---

## How Decisions Get Made

| Decision Type | Owner |
|---|---|
| Story & character direction | Project Owner — final say |
| Gameplay & systems design | Game Director — final say |
| Technical architecture | Lead Programmer — in alignment with Game Director |
| Scope changes | Game Director — final say |
| Task priorities & scheduling | Game Director |
| Public announcements | Community Manager owns; Game Director approves |
| Hiring / team changes | Game Director |

---

## Key Documents by Phase

| Phase | Document | Owner |
|---|---|---|
| Concept | [Project Proposal](Project-Proposal-Template) | Project Owner |
| Pre-Production | Game Design Document (GDD) | Project Owner + Game Director |
| Pre-Production | [Technical Design Document (TDD)](Technical-Design-Document-Template) | Lead Programmer |
| Pre-Production | Art Style Guide | Game Director + Artists |
| Pre-Production | Audio Style Guide | Game Director + Sound Designer |
| All | Milestone & Roadmap | Game Director |

---

## Definition of Done

A task is complete when:
- It meets the spec it was given
- It has been reviewed and approved by the appropriate role
- It has been integrated and tested in a stable build
- It is documented if documentation is relevant

A phase is complete when all key outputs exist, have been reviewed, and the Game Director has signed off on moving forward.

---

*Liminal Arcane — Internal Documentation — v1.0*

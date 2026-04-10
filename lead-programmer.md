# Lead Programmer

**Liminal Arcane — Role Definition Document**
**Version 1.0**

---

## Role Overview

The Lead Programmer is the technical foundation of Liminal Arcane. This role owns the architecture, implementation, and health of all code and engine systems. Every other discipline depends on stable, well-structured technical work to do their jobs — the Lead Programmer makes that possible.

The Lead Programmer works in close alignment with the Game Director, who sets the creative and production direction. Technical decisions within that direction are owned by this role. When those decisions have cross-discipline impact, the Lead Programmer is responsible for communicating them clearly and in advance.

### At a Glance

| Attribute | Details |
|---|---|
| Role | Lead Programmer |
| Reports To | Game Director |
| Primary Engine | Unity (with potential use of Unreal Engine and Godot) |
| Key Collaborators | Game Director, Sound Designer, 3D Artist, 2D Artist |
| Decision Authority | Technical architecture and implementation decisions, in alignment with Game Director |

---

## Core Responsibilities

### 1. Technical Architecture

The Lead Programmer owns the structural decisions that everything else is built on:

- Designing and maintaining the overall code architecture and system structure
- Writing and maintaining the Technical Design Document (TDD) during Pre-Production — defining engine setup, system architecture, asset specifications, and performance budgets across all disciplines
- Making engine-level decisions: Unity (primary), with Unreal Engine or Godot introduced if project needs require it
- Evaluating and integrating third-party tools, plugins, and middleware
- Ensuring systems are built to scale as the team and project grow
- Communicating architectural decisions and their implications to the Game Director before major commitments are made

> **Boundary — Game Director**
> Technical architecture decisions are owned by the Lead Programmer, but they must align with the Game Director's creative and production direction. If an architectural choice significantly impacts scope, timeline, or feature feasibility, that conversation happens before implementation — not after.

---

### 2. Core Systems Development

The Lead Programmer is responsible for building and maintaining the systems every other team member depends on:

- Gameplay systems: player mechanics, input, physics interactions, AI, game state management
- Animation systems: Animator Controllers, blend trees, transition logic, and cutscene sequencing
- UI and menu systems, in collaboration with 2D artists and the Game Director
- Save/load systems, settings, and persistent data
- Audio integration and event-driven sound systems
- Level scripting frameworks and event systems
- Performance profiling and optimization across all systems

---

### 3. Asset Integration & Pipeline

The Lead Programmer is responsible for integrating assets from artists into the engine. Artists deliver files — they do not work inside the engine directly.

- Importing and configuring 3D and 2D assets to meet technical specifications
- Setting up materials, shaders, and rendering configurations
- Collaborating with the 3D Artist (and the 2D Artist for 2D-specific cases) on custom shader development — the artist describes the intended visual result, the Lead Programmer implements it
- Flagging asset issues early to avoid rework — communication with artists happens before integration, not after
- Maintaining the asset pipeline so that handoffs between artists and engine are predictable and well-documented

> **Boundary — Artists**
> Artists are responsible for delivering assets that meet the agreed-upon technical specifications defined in the TDD. The Lead Programmer is responsible for defining those specs clearly and flagging deviations promptly. Artists do not work inside the engine — all in-engine setup, configuration, and integration is the Lead Programmer's responsibility.

---

### 4. Code Standards & Documentation

The Lead Programmer sets the technical bar for the project and is responsible for maintaining it:

- Writing and maintaining the TDD in consultation with artists (on asset specs and performance budgets) and the Sound Designer (on audio system architecture and delivery specs)
- Establishing and enforcing coding standards, naming conventions, and project structure
- Writing and maintaining technical documentation so systems are understandable to future team members
- Reviewing code if and when additional programmers join the team
- Keeping a running record of architectural decisions and their rationale

---

### 5. Version Control & Build Management

Stable, accessible builds are a shared dependency for the whole team. The Lead Programmer owns the workflow that makes that possible:

- Managing the version control repository, branching strategy, and commit standards
- Producing stable builds at regular intervals so the team can test and provide feedback
- Communicating build status, known issues, and upcoming breaking changes in advance
- Keeping the repository clean and free of unreviewed experimental work in shared branches

---

### 6. Cross-Discipline Technical Support

The Lead Programmer is a technical resource for every other discipline on the team:

- Supporting artists with shader needs, technical spec questions, and pipeline troubleshooting
- Supporting the Sound Designer with audio system integration, middleware setup, and event-driven implementation
- Partnering with the Game Director to scope features technically before they are committed to the schedule
- Flagging technical risks, constraints, or limitations as early as possible so the team can plan around them

---

## Engine & Technology

> **Primary Engine: Unity**
> Unity is the primary development environment for Liminal Arcane. Unreal Engine or Godot may be introduced for specific project needs or subprojects. Any engine changes are a Game Director decision made in consultation with the Lead Programmer, and will be communicated well in advance with a transition plan.

---

## Working With This Role

### How to Make a Technical Request

If you need a new tool, system, or feature from the Lead Programmer, bring it to the Game Director first for prioritization. The Lead Programmer's time is a shared resource and requests are sequenced intentionally.

### How to Report a Bug or Blocker

Report bugs and blockers as soon as you encounter them. Don't wait to see if they resolve themselves. Include as much detail as you can: what you were doing, what you expected, and what actually happened.

### What to Expect from This Role

- Stable, documented systems you can build on without guessing
- Clear technical specs before you start work that depends on them
- Early warning on anything that will affect your workflow or assets
- Responsive support when technical issues block your work

### What This Role Expects from You

- Deliver assets and content that meet the agreed technical specifications
- Communicate changes to your work that might affect integration before they happen
- Use the tools and pipelines as documented — workarounds create problems downstream
- Surface technical concerns early rather than waiting until a deadline

---

## What This Role Is Not

- Creative direction over gameplay, art, or audio — those decisions are owned by the Game Director, artists, and Sound Designer respectively
- Production management or sprint planning — owned by the Game Director
- Community management or marketing — owned by the Community Manager
- Art asset creation of any kind — 3D modeling, rigging, animation, texturing, and 2D illustration are owned by the artists
- Audio asset creation — owned by the Sound Designer
- Final approval on creative direction — the Lead Programmer's technical recommendations inform creative decisions but do not override them

---

## Summary

The Lead Programmer builds and maintains everything the team runs on. Architecture, systems, integration, builds, and pipelines — this role owns the technical foundation. It works in close alignment with the Game Director's direction, and serves every other discipline by making the engine a reliable, well-documented place to work.

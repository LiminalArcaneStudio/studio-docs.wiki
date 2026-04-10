# Technical Design Document Template

**Liminal Arcane — Studio Documentation**

---

## How to Use This Template

The Technical Design Document (TDD) is written by the **Lead Programmer** during Pre-Production, in parallel with the GDD. It defines the technical foundation the game is built on — architecture, systems, asset specifications, and performance budgets.

The TDD is approved by the **Game Director** before Production begins. It is not a solo document — sections that directly affect other disciplines are written in consultation with the relevant team members:

| Section | Consult |
|---|---|
| Engine & render pipeline | 3D Artist, 2D Artist |
| Asset technical specifications — 3D/2D | 3D Artist, 2D Artist |
| Asset technical specifications — Audio | Sound Designer |
| Audio system architecture | Sound Designer |
| Performance budgets | 3D Artist |

Once finalized, the TDD becomes the technical reference that artists and the Sound Designer work within. Changes to specs or budgets after the TDD is approved must go through the Game Director and Lead Programmer before they take effect.

---

---

# Technical Design Document

**Project:**
**Version:** 1.0
**Lead Programmer:**
**Game Director:**
**Date:**
**Status:** ☐ Draft &nbsp;&nbsp; ☐ In Review &nbsp;&nbsp; ☐ Approved

---

## 1. Overview

*A brief description of what this document covers and any important context about the technical approach for this project.*

---

## 2. Engine & Platform

| Attribute | Details |
|---|---|
| **Engine** | Unity — version: |
| **Render pipeline** | ☐ URP &nbsp;&nbsp; ☐ HDRP &nbsp;&nbsp; ☐ Built-in |
| **Target platform(s)** | |
| **Minimum specs (PC)** | OS: &nbsp;&nbsp; CPU: &nbsp;&nbsp; RAM: &nbsp;&nbsp; GPU: |
| **Recommended specs (PC)** | OS: &nbsp;&nbsp; CPU: &nbsp;&nbsp; RAM: &nbsp;&nbsp; GPU: |
| **Target frame rate** | |
| **Target resolution** | |

---

## 3. Architecture Overview

*A high-level description of the codebase structure — how systems relate to each other, what the main entry points are, and any architectural patterns being used (e.g. event-driven, component-based, service locator).*

### Core Systems

*List the major systems this game requires. Each will be detailed in Section 4.*

- [ ] Gameplay / Player Controller
- [ ] Enemy AI
- [ ] Game State Manager
- [ ] Save / Load System
- [ ] UI System
- [ ] Audio System
- [ ] Input System
- [ ] Level / Scene Management
- [ ] *(add others as needed)*

---

## 4. System Specifications

*One entry per core system. Add or remove as needed.*

---

### Gameplay / Player Controller

**Description:**
**Dependencies:**
**Performance notes:**
**Open questions:**

---

### Enemy AI

**Description:**
**Dependencies:**
**Performance notes:**
**Open questions:**

---

### Game State Manager

**Description:**
**Dependencies:**
**Performance notes:**
**Open questions:**

---

### Save / Load System

**Description:**
**Dependencies:**
**Performance notes:**
**Open questions:**

---

### UI System

**Description:**
**Dependencies:**
**Performance notes:**
**Open questions:**

---

### Audio System

*Consult Sound Designer on middleware choice and adaptive music architecture.*

**Middleware:** ☐ Unity Audio (native) &nbsp;&nbsp; ☐ FMOD &nbsp;&nbsp; ☐ Wwise &nbsp;&nbsp; ☐ Other: ________

**Description:**
**Adaptive music approach:**
**Dependencies:**
**Performance notes:**
**Open questions:**

---

### Input System

**Description:**
**Input package:** ☐ Legacy &nbsp;&nbsp; ☐ New Input System
**Supported input devices:**
**Open questions:**

---

### Level / Scene Management

**Description:**
**Loading approach:** ☐ Single scene &nbsp;&nbsp; ☐ Additive loading &nbsp;&nbsp; ☐ Other: ________
**Dependencies:**
**Open questions:**

---

## 5. Asset Technical Specifications

*These specs define the constraints artists and the Sound Designer deliver within. Finalize in consultation with each discipline before approval.*

---

### 3D Assets
*Consult 3D Artist*

| Spec | Value |
|---|---|
| **Export format** | FBX |
| **Polygon budget — player character** | |
| **Polygon budget — enemy characters** | |
| **Polygon budget — environment props (hero)** | |
| **Polygon budget — environment props (background)** | |
| **Texture resolution — characters** | |
| **Texture resolution — environment** | |
| **Texture resolution — props** | |
| **PBR maps required** | Albedo, Normal, Roughness, Metallic, *(others?)* |
| **Atlas requirements** | |
| **LOD levels required** | |
| **Rig standard** | ☐ Humanoid &nbsp;&nbsp; ☐ Generic &nbsp;&nbsp; ☐ Both |
| **Max bones per character** | |

---

### 2D Assets
*Consult 2D Artist*

| Spec | Value |
|---|---|
| **Sprite export format** | PNG |
| **UI texture resolution** | |
| **Icon size** | |
| **Sprite atlas use** | ☐ Yes &nbsp;&nbsp; ☐ No |
| **Pixels per unit** | |

---

### Audio Assets
*Consult Sound Designer*

| Spec | Value |
|---|---|
| **SFX format** | WAV |
| **Music format** | WAV / OGG |
| **Ambience format** | WAV |
| **Voice format** | WAV |
| **Sample rate** | 44.1kHz |
| **Bit depth** | 16-bit |
| **Loudness target (SFX)** | |
| **Loudness target (music)** | |
| **Adaptive music delivery** | ☐ Stems &nbsp;&nbsp; ☐ Layers &nbsp;&nbsp; ☐ Single tracks |
| **Compression in-engine** | |

---

## 6. Performance Budgets
*Consult 3D Artist on draw call and polygon targets*

| Budget | Target |
|---|---|
| **Target frame rate** | |
| **Max draw calls (gameplay)** | |
| **Max draw calls (UI heavy scenes)** | |
| **Total RAM budget** | |
| **Audio memory budget** | |
| **Texture memory budget** | |
| **Max simultaneous audio sources** | |

---

## 7. Third-Party Tools & Middleware

| Tool | Purpose | Version |
|---|---|---|
| | | |
| | | |

---

## 8. Version Control & Build Pipeline

| Element | Details |
|---|---|
| **Repository** | |
| **Branching strategy** | See [Version Control Guidelines](Version-Control-Guidelines) |
| **Build targets** | |
| **Build frequency** | |
| **CI/CD** | ☐ Yes &nbsp;&nbsp; ☐ No |

---

## 9. Known Constraints & Risks

*Technical risks, platform limitations, or architectural decisions that carry risk. Flag early — don't bury concerns.*

| Constraint / Risk | Impact | Mitigation |
|---|---|---|
| | | |
| | | |

---

## 10. Open Questions

*Technical decisions not yet made. Assign an owner and a target resolution date.*

| Question | Owner | Target Date |
|---|---|---|
| | | |
| | | |

---

## 11. Approval

| Role | Name | Date | Status |
|---|---|---|---|
| Lead Programmer | | | ☐ Authored |
| Game Director | | | ☐ Approved |

---

*Liminal Arcane — Internal Documentation — v1.0*

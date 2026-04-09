# 3D Artist

**Liminal Arcane — Role Definition Document**
**Version 1.0**

---

## Role Overview

The 3D Artist is responsible for the full spectrum of three-dimensional content on Liminal Arcane — from raw geometry to final in-engine presentation. This role covers modeling, rigging, animation, materials, and active collaboration on level design. It is a broad, craft-driven role that sits at the intersection of art and production.

The 3D Artist works closely and regularly with the Game Director, who serves as both creative collaborator and the technical integration point for all assets. The Game Director can also assist with sourcing or producing simpler assets, so the 3D Artist is not expected to handle every single mesh in isolation — but they are the owner of pipeline standards, quality, and consistency across all 3D work.

### At a Glance

| Attribute | Details |
|---|---|
| Role Title | 3D Artist |
| Reports To | Game Director |
| Primary Engine | Unity (with potential use of Unreal Engine and Godot) |
| Key Collaborators | Game Director |
| Scope | Modeling, Rigging, Animation, Materials & Texturing |
| Animation Scope | Gameplay animations and cinematics/cutscenes |

---

## Core Responsibilities

### 1. 3D Modeling

The 3D Artist is the primary creator of all three-dimensional assets for the game. This includes characters, creatures, props, environmental pieces, and any other in-game objects that require a mesh.

- Building models that meet the technical specifications provided by the Game Director: polygon budgets, scale, pivot placement, naming conventions, and engine-ready export formats
- Maintaining clean, optimized geometry suitable for real-time rendering in Unity (and potentially Unreal Engine or Godot)
- Producing assets at varying levels of detail as needed, and flagging LOD or performance concerns early
- Organizing assets clearly and consistently so they integrate into the project without ambiguity
- Iterating on models based on feedback from the Game Director before they are considered production-ready

> **Note — Asset Sourcing**
> The Game Director can assist with or source simpler assets (basic geometry, kitbash pieces, purchased or free-use packs). However, the 3D Artist owns the quality bar — any sourced asset that enters the project should be reviewed and, if necessary, adapted by the 3D Artist to meet the visual and technical standards of the game.

---

### 2. Rigging & Animation

The 3D Artist is responsible for rigging models and producing all animations required for gameplay and cinematics. This is a significant part of the role and extends well beyond idle and locomotion cycles.

- Rigging characters and relevant props with clean, animator-friendly bone hierarchies compatible with Unity's Humanoid and Generic Animator systems
- Producing gameplay animations: locomotion sets (walk, run, jump, fall, strafe), ability and combat animations, interaction and environmental responses, and death/hit reactions
- Producing cinematic and cutscene animations: character performances and scripted event animations that will be triggered and assembled in Unity by the Game Director
- Ensuring animations export cleanly and integrate into Unity's Animator Controller without technical issues
- Working with the Game Director to understand the animation budget (memory, performance) and staying within it
- Communicating early when a rig or animation requirement is unclear, impractical, or may need a design adjustment

> **Boundary — Animation Logic & Scene Assembly**
> The 3D Artist owns the creation of animation assets. Setting up Animator Controllers, blend trees, transitions, cutscene sequencing, and all runtime animation logic in Unity is handled by the Game Director. The 3D Artist delivers the animations; how and when they play in-engine is not their responsibility. If an animation is not behaving as expected in-engine, raise it with the Game Director rather than attempting to modify engine-side logic directly.

---

### 3. Materials & Texturing

The 3D Artist owns all PBR materials and textures applied to 3D assets. This is a technical discipline as much as an artistic one — texture sets are tightly coupled to the mesh's UV layout and must be production-ready for real-time rendering in Unity.

- Creating PBR-based texture sets: albedo/diffuse, normal, roughness/smoothness, metallic, emission, and any additional maps required by the shader pipeline
- Building and maintaining reusable materials in Unity that can be shared across asset categories where appropriate
- Working within the art style guide (co-developed with the Game Director) to ensure materials are visually cohesive across all assets
- Optimizing texture resolution and atlas layouts to meet the project's performance targets
- Flagging custom shader requirements to the Game Director early, as new shader development is handled on the programming side

> **Collaboration — 2D Artist**
> The 2D Artist may assist with texturing where applicable — particularly on painterly surface work, stylized detail layers, or decals that lean more toward illustration than technical map creation. The 3D Artist remains the owner of the texture pipeline and PBR map production. Any texture work contributed by the 2D Artist should be reviewed by the 3D Artist before it enters the project.

> **Boundary — Custom Shaders**
> Standard PBR materials and minor shader graph adjustments are within the 3D Artist's scope. Custom shader programming (HLSL, ShaderGraph systems beyond standard setups, VFX Graph) is handled by the Lead Programmer. If a visual effect requires a new shader, describe the intended look to the Game Director and collaborate on a solution.

---

### 4. Art Style Collaboration

The visual identity of Liminal Arcane is not handed down top-to-bottom — the 3D Artist is an active co-creator of the art style guide alongside the Game Director.

- Collaborating with the Game Director during pre-production and early production to define and document the game's 3D visual language: silhouette style, surface treatment, color approach, lighting expectations, and level of stylization
- Contributing concept sketches, mood boards, or test meshes to help establish and validate the direction
- Maintaining and updating the art style guide as the project evolves, and flagging inconsistencies when they appear
- Serving as a reference point for visual consistency: if a new asset doesn't fit the established style, it's the 3D Artist's responsibility to catch and raise that

> **Note — Final Direction**
> The 3D Artist co-develops the art style, but the Game Director holds final approval on creative direction. If there is a disagreement on a direction decision, raise it as a conversation — the door is always open — but the Game Director's decision is final.

---

### 5. Pipeline & Asset Delivery

- Exporting assets in the correct format for Unity integration (FBX for meshes and rigs, PNG/TGA for textures, unless otherwise specified)
- Following naming conventions, folder structures, and version control practices established at the start of production
- Communicating proactively when a task is blocked, behind schedule, or needs a scope adjustment — do not wait until a deadline to flag an issue
- Participating in regular check-ins with the Game Director to review work-in-progress, align on priorities, and surface problems early

---

## Working With the Game Director

### What to Expect from the Game Director

- Clear briefs for each asset: purpose, visual reference, technical constraints, and priority
- Timely feedback on work-in-progress, with reasoning behind changes requested
- Assistance with or sourcing of simpler assets where it makes sense to divide the workload
- Handling all engine-side integration, shader programming, animator logic, and build management
- Active collaboration on the art style guide — not a top-down directive

### What the Game Director Needs from the 3D Artist

- Assets delivered to spec, or a conversation early when a spec needs to change
- Proactive communication — if something is blocked, unclear, or behind, say so early
- Honest creative input — if something looks wrong or doesn't fit the style, speak up
- Consistency across the asset library, so the game feels like it was made by one team

---

## What This Role Is Not

- 2D art, UI design, concept art, or illustration — those fall to the 2D Artist
- Custom shader programming or engine-side VFX — handled by the Lead Programmer
- Animator Controller setup, blend trees, and animation state machine logic in Unity — handled by the Game Director
- Level design, layout, and asset placement in-engine — owned by the Game Director
- Marketing materials, dev log content, or community-facing assets — handled by the Community Manager

---

## Summary

This role has a wide surface area — modeling, rigging, animation, materials, and visual direction. That breadth is intentional. On a small team, versatility is one of the most valuable things a person can bring. The Game Director is an active partner in this work, not a gatekeeper. If you are unsure about a direction, ask. If you think something could be done better, say so. The goal is to make something great together, and that requires honest, ongoing conversation from day one.

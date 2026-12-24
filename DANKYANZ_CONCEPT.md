# DANKYANZ — Product & Technical Concept

**Document status:** Foundational design baseline  
**Product name:** DANKYANZ  
**Target platforms:** Android, Windows, Linux, Web  
**Leading engine candidate:** Godot 4.8  
**Purpose:** Transferable, self-contained reference for product design and fresh development work.

---

## 1. Product identity

DANKYANZ is a 2D shoot-'em-up (shmup) game with an integrated creation ecosystem and community content library.

Its core experience has three connected parts:

1. **Play** — enjoy the built-in DANKYANZ game and its official gameplay modes.
2. **Create** — make and modify game assets and playable gameplay experiences using integrated tools.
3. **Share** — distribute and discover creations through local packages and, later, an online Community Library.

DANKYANZ is **not** a general-purpose game engine, standalone game creator, or external game-development platform. Players create experiences using supported DANKYANZ systems, and those experiences run inside the DANKYANZ application and runtime.

The creative ceiling should be broad within the shmup domain. A creator should be able to build substantial custom gameplay, but not arbitrary applications or games requiring custom executable code.

### 1.1 Product principles

- Gameplay, creation, and sharing belong to one product.
- The built-in game is a first-class experience, not merely a sample project for the editors.
- Asset creation and gameplay creation are distinct activities with distinct tools.
- Official and community content use the same supported runtime capabilities.
- Full creation capability is a product goal on every target platform.
- Platform interfaces may differ substantially while sharing underlying data and editing behavior.
- Local creation and play must not depend on an online service.
- Development order may prioritize a subset of the eventual vision without silently removing features from that vision.

---

## 2. Gameplay experience

DANKYANZ is a 2D shmup. Its gameplay is based on player ships, weapons, projectiles, enemies, attack patterns, encounters, stages, and progression.

### 2.1 Gameplay modes and priority

The intended built-in gameplay modes have this priority:

1. **Roguelite — primary gameplay experience.**
2. **Arcade — secondary gameplay experience.**
3. **Story — supporting mode with the lowest priority.**

This is the priority for gameplay design and development, not a decision to remove any mode from the eventual product.

**Roguelite — primary**
- Progression is organized as a branching map or graph of nodes.
- Nodes can represent stages, battles, shops, events, bosses, or other supported activities.
- A run selects and sequences reusable gameplay content according to its progression rules.
- Run progression, meaningful route choices, rewards, shops, events, battles, and bosses form the central gameplay loop.
- Cooperative play is intended to be integrated into Roguelite.

**Arcade — secondary**
- Endless or continuously extending progression.
- Reusable encounter segments are selected and arranged through generation and difficulty rules.
- Cooperative play is intended to be integrated into Arcade.

**Story — lowest priority**
- Chapters contain ordered stages.
- A chapter can include bosses, narrative, and scripted gameplay events.
- Story is a progression structure, not a different kind of stage.
- Whether Story supports co-op is unresolved; do not assume either support or exclusion.

A **stage** is reusable gameplay content. It is not exclusive to Story and can be used by Roguelite, Arcade, or other supported progression structures.

### 2.2 Co-op is a participation capability

Co-op is not currently defined as a separate progression mode. The intended direction is to integrate cooperative participation into Roguelite and Arcade.

Keep these concerns conceptually separate:
- **Mode/progression:** how a run is structured and how content is selected and sequenced.
- **Participation:** how many players participate and how cooperative rules apply.

This avoids duplicating Arcade and Roguelite just to provide cooperative play. Networking implementation is deferred; the product intention does not imply that online networking must be built early.

Story co-op remains an open product decision.

### 2.3 Reusable gameplay content

The runtime and editors should distinguish at least these concepts:

- **Attack pattern:** reusable projectile behavior, timing, arrangement, and sequence. It references bullet assets; it is not itself a bullet asset.
- **Formation:** enemy arrangement and movement behavior.
- **Spawn / wave definition:** spawn locations, timing, groups, triggers, and wave progression.
- **Encounter:** composition and sequence of enemies, attacks, bosses, and combat events.
- **Stage:** playable environment containing encounters, spawn events, events, and completion conditions.
- **Progression definition:** rules that arrange stages, encounters, nodes, or endless segments into a mode or custom experience.

These are conceptual responsibilities. Exact file formats and schema boundaries remain to be designed.

---

## 3. Ship and equipment systems

The equipment relationship is:

**Ship → Gun → Bullet**

### 3.1 Ship

A ship definition can include:
- Appearance and animation.
- Transformation levels.
- Gun attachment positions / hardpoints.
- Power capacity for each transformation level.
- Other supported ship-specific gameplay properties.

The player collects level-up items to increase ship level. Taking damage lowers the ship level.

Each ship level has its own saved configuration, including equipment, appearance choices, guns, and decorations as supported by the game.

Switching transformation level activates that level's saved configuration. It does not rebuild or silently alter the configuration.

### 3.2 Gun

A gun definition can include:
- Appearance and animation.
- Firing rate.
- Firing pattern and direction.
- Bullet assignment.
- Other supported firing behavior.

A gun does not own the offensive power cost in the established model.

### 3.3 Bullet

A bullet definition can include:
- Appearance and animation.
- Movement behavior.
- Speed and range.
- Damage.
- Power cost.

The bullet owns its power cost. The ship transformation level owns its power capacity.

### 3.4 R&D and configuration validation

The built-in game's R&D economy supports activities such as:
- Attaching guns.
- Modifying guns.
- Attaching decorations.
- Researching or developing bullets.
- Unlocking configurations and other supported equipment options.

R&D validates a ship-level configuration against its power capacity before saving. Invalid configurations are rejected at the authoring/save boundary; the runtime should not rely on hidden overflow or automatic equipment disabling.

The official R&D economy belongs to built-in DANKYANZ gameplay. Community experiences may use supported progression and reward rules, but are not required to reproduce the official economy.

Do not charge players merely for opening an editor or experimenting. The intended economy concerns meaningful research, development, and unlocking within the official game.

---

## 4. Asset system

Assets are reusable visual and gameplay definitions used by the runtime and editors.

Expected asset categories include:
- Ships.
- Guns.
- Bullets.
- Enemies.
- Backgrounds.
- Decorations.
- Reusable visual effects (VFX), such as particles, trails, beams, and impact effects.
- Reusable shader definitions and presets.
- Other supporting visual or audio assets required by supported gameplay.

An asset's artwork and its game-specific behavior/metadata are related but distinct. The generic pixel document should not become polluted with DANKYANZ-specific gameplay properties.

### 4.1 Generic pixel document versus game asset definition

Keep two conceptual layers:

1. **Pixel document:** general pixel-art content such as images, layers, frames, palettes, and animation data.
2. **Game asset definition:** identifies a DANKYANZ asset and associates its artwork with game-specific properties such as pivots, sockets, collision geometry, and gameplay settings.

Specialized asset editors edit the game asset definition and its artwork together without forcing all game-specific fields into the generic pixel document format.

### 4.2 Minimum metadata seam

The runtime and Gameplay Editor need a small, stable asset metadata contract before the full Asset Editor exists. Establish this during the Playable Game stage so Gameplay Creation can use starter or imported artwork.

The initial metadata should account for:
- A stable persisted `asset_id`.
- A `metadata_version` for schema evolution.
- Pivot / origin.
- Explicit coordinate convention.
- Gun hardpoints and other attachment sockets.
- Hitbox and hurtbox geometry where applicable.
- Sprite/frame references and basic animation metadata.
- Association with imported PNG artwork.

Coordinate convention to establish:
- X increases to the right.
- Y increases downward, matching Godot 2D's usual screen-space orientation.
- Positions are pixel offsets relative to the declared pivot.
- Mirroring uses the same pivot-relative convention.
- Fractional coordinates, rounding, and pixel alignment need one explicit policy; do not allow different editors/runtime paths to interpret them differently.

The exact metadata serialization is not yet fixed.

### 4.3 Identity and references

Assets and gameplay entities that need cross-file references use stable persisted IDs. References must not depend solely on filenames or folder paths.

The project needs a reference-resolution policy so references survive application restarts, renames, and file relocation. ID generation, collision handling, copy/import behavior, and missing-reference recovery remain implementation design tasks.

---

## 5. Asset Editor

The Asset Editor is an integrated pixel-art and game-asset authoring environment. It is not merely a recoloring utility.

### 5.1 General pixel-art capabilities

The intended editor scope includes:
- Drawing and erasing.
- Fill and mirror tools.
- Selection and transformation.
- Layers and layer reordering.
- Frame-by-frame animation.
- Basic onion skinning.
- Palette editing.
- Undo and redo.
- Project/image management.
- PNG and spritesheet import/export.
- Save and reopen workflows.

The exact order and depth of individual tools should be staged pragmatically. Advanced features such as clipping masks, blend modes, custom brush libraries, RotSprite, layer styles, and tiling/seam helpers are later increments, not prerequisites for the first useful editor.

### 5.2 Specialized asset editing

Specialized editors expose game-specific properties alongside artwork:

- **Ship Editor:** artwork, animation, transformation configurations, hardpoints, power capacity.
- **Gun Editor:** artwork, animation, firing rate/pattern/direction, bullet assignment.
- **Bullet Editor:** artwork, animation, movement, speed, range, damage, power cost.
- **Enemy Editor:** artwork, animation, health, movement behavior, available attacks, rewards.
- **Background Editor:** background artwork and supported scrolling/parallax properties.
- **Decoration Editor:** decorative artwork and supported placement/behavior properties.

An enemy asset describes its properties and available behaviors. It does not decide every stage-specific spawn time or placement.

External artwork import should be supported so creators can bring in art made with other tools. The integrated editor remains a real authoring tool, not a mandatory gate for creating playable content.

### 5.3 Advanced animation authoring

Animation is a core Asset Editor capability, not just a basic frame-by-frame timeline. DANKYANZ must support animation definitions that represent visual states, directional movement, transitions, and authored sequences for ships, enemies, bosses, and other assets.

The intended capabilities include:

- **Frame animation:** editable frame sequences, timing, looping, playback speed, and frame-level preview.
- **Directional animation:** separate directional clips or views for movement directions (for example left, right, diagonals, forward, and backward), with explicit mirroring rules where appropriate.
- **State-based animation:** named states such as idle, moving, turning, attacking, charging, damaged, stunned, and defeated. Assets may define different state sets; these are examples, not mandatory states for every asset.
- **Transitions:** configurable conditions, priorities, interruption behavior, and transition timing between states. The runtime selects states based on supported gameplay parameters and events.
- **Sequenced animation:** ordered multi-part sequences with timing, visual changes, effects, and completion points. Ship transformation between saved ship-level configurations is a key example; boss introductions, phase transitions, and destruction sequences are others.
- **Layered animation:** where useful, independent visual elements such as ship body, engine effects, weapon effects, or overlays can animate together without requiring every combination to be drawn as a separate complete sprite.
- **Events and synchronization markers:** authored markers can identify moments such as a transformation handoff, effect cue, or animation completion. Gameplay consequences remain controlled by validated runtime systems rather than arbitrary animation scripts.

Ship directional behavior must respond to movement direction or supported movement parameters. Ship animation may vary by transformation level. Enemy assets may define unique animation states and transitions appropriate to their design. Bosses may use richer state and sequence structures.

The authoring workflow should provide timeline-based editing and preview, with a state/transition view or equivalent way to organize complex animation logic. Creators should be able to preview directional inputs, state changes, sequence playback, and transitions without launching a full stage.

Animation definitions must be data-driven and validated. They must not require community-provided executable scripts. The exact animation schema and visual authoring interface remain implementation decisions; do not equate this requirement with adopting Godot's editor UI or exposing native Godot scene/resource files as the community format.

### 5.4 Visual effects (VFX)

VFX are reusable visual-effect definitions, distinct from ordinary asset animation. They may be attached to assets, sockets, projectiles, or world positions, and may also be activated by supported events and actions.

The intended VFX authoring capabilities include:

- Sprite/frame-based effects.
- Particle effects with configurable emission, movement, lifetime, and appearance.
- Projectile trails and other trails.
- Beams and sustained effects.
- Impact, muzzle-flash, explosion, shield, charging, engine, and transformation effects.
- Layering and compositing of effect elements.
- Duration, looping, playback, and attachment/position controls.
- Reusable effect definitions that can be referenced by multiple assets and gameplay definitions.
- Preview and tuning without requiring a full stage to run.

VFX should be usable independently of the asset or encounter that first used them. Runtime resource limits and quality/performance controls are required, particularly for Android and Web. Exact particle features, authoring interface, and performance budgets remain open decisions.

### 5.5 Shader and material effects

Shaders modify the rendered appearance of assets and effects. They are distinct from pixel artwork, animation, and particle/VFX simulation.

The intended capability includes built-in shader presets with editable parameters, such as:

- Palette swaps, gradients, and color cycling.
- Glow/emission and color modulation.
- Dissolve and transparency effects.
- Distortion and heat effects.
- Holographic, scanline, and surface effects.
- Environmental effects such as water distortion where supported.

Shader parameters should be exposed through validated definitions and may be animated or changed by supported event actions. Advanced custom shader authoring is a possible creator capability, but its language, restrictions, validation, and platform support are unresolved. Do not assume unrestricted engine shader access or arbitrary executable code.

Shader and material definitions must be checked against the capabilities of Android, Windows, Linux, and Web targets. Unsupported effects need a defined validation failure or fallback behavior; platform support must not be assumed from editor preview alone.

---

## 6. Gameplay Editor

The Gameplay Editor creates reusable playable content. It is separate from the Asset Editor.

Its focused views can include:

- **Attack Pattern Editor:** projectile arrangements, timing, sequences, and behavior using referenced bullet assets.
- **Formation Editor:** enemy placement and movement arrangements.
- **Spawn / Wave Editor:** spawn points, timing, groups, waves, and triggers.
- **Encounter Editor:** enemy groups, bosses, attacks, events, and combat sequences.
- **Stage Editor:** environment, encounters, spawn events, events, and completion conditions.
- **Progression / experience composition:** arrange supported stages, encounters, nodes, or endless progression rules into a custom experience.

These are focused views within one Gameplay Editor, not necessarily separate applications.

Important responsibility boundaries:
- Enemy Editor defines an enemy's properties and available attacks.
- Attack Pattern Editor defines reusable attack behavior.
- Encounter Editor chooses enemies and attacks and defines their combat composition.
- Stage Editor determines where and when encounters and events happen.
- Progression composition determines how playable content is sequenced.

The editor should support quick testing and iteration, including playtesting selected content without requiring a complete run where practical. Exact debugging and preview features should be prioritized from real workflow needs.

### 6.1 Shared event, condition, and action logic

DANKYANZ should provide a restricted, data-driven event logic system that connects supported asset presentation and gameplay behavior. This is the intended form of in-game scripting for creators: authored conditions and triggers that invoke validated actions, not unrestricted GDScript or a general-purpose programming environment.

The shared logic model should support:

- **Events:** named runtime occurrences, such as movement-direction changes, weapon firing, collisions, health changes, enemy defeat, stage/node entry, or animation completion.
- **Conditions:** checks against supported values and states, such as health thresholds, movement direction, target state, counters, or progression state.
- **Actions:** approved operations such as playing an animation, changing an animation state, activating VFX, changing exposed shader parameters, playing audio, spawning supported entities, activating an attack pattern, changing a boss phase, or advancing a stage event.
- **Combinations:** multiple conditions with AND/OR logic, where useful.
- **Timing and sequencing:** delays, ordered actions, waits for supported completion markers, and repeat/one-shot behavior.
- **State transitions:** controlled transitions between supported visual or gameplay states, with explicit priority and interruption behavior where needed.

The same underlying event/condition/action concepts should be usable in two scopes:

- **Asset/presentation logic:** responds to asset events and controls animation, VFX, audio cues, and exposed shader parameters.
- **Gameplay logic:** responds to gameplay events and controls supported encounters, attacks, spawns, phases, stage events, and progression behavior.

Examples include: a ship changing movement direction and playing the matching directional animation; a gun receiving an actual firing event and playing its firing animation and muzzle flash; a boss crossing a health threshold and entering a new phase with a transformation sequence and new attack pattern; or a stage advancing when its encounter is complete.

Presentation logic must not become the authority for gameplay outcomes. For example, a gun animation responds to the runtime's firing event; it does not independently decide firing rate or damage. Animation markers may synchronize presentation and request validated actions, but gameplay consequences remain controlled by the gameplay runtime.

The logic system must be declarative, validated, bounded, and deterministic where it affects simulation. It must not provide arbitrary file, network, operating-system, native-library, or engine-internal access. Avoid infinite or unbounded execution, and define limits for action chains, loops, and per-tick work. The exact authoring interface—event/condition/action lists, visual nodes, or a combination—remains unresolved and should be tested with representative creator workflows before selection.

Players can create complete custom gameplay experiences, but those experiences must remain expressible through supported DANKYANZ runtime systems.

---

## 7. Custom experiences and runtime boundary

Creators can combine supported assets, patterns, formations, waves, encounters, stages, progression rules, visuals, audio, and supported reward/progression behavior into custom experiences.

**Official Runtime Rule**

> Every custom creation configures supported DANKYANZ runtime systems. If a requested feature cannot be expressed within the shared DANKYANZ runtime without custom executable code, either generalize it as a reusable, validated gameplay capability shared by official and community content, or leave it out of scope.

Do not load arbitrary community scripts as a shortcut to expand the creation system. The same structured runtime definitions should power official and community content.

This rule protects the product boundary without unnecessarily limiting creative combinations of supported shmup systems.

---

## 8. Community Library and sharing

The Community Library is the distribution and discovery system for creations. It is not required for the editors or local runtime to function.

It is intended to support sharing of:
- Individual assets.
- Asset packs.
- Attack patterns and formations.
- Waves and encounters.
- Stages.
- Complete custom gameplay experiences.

Expected community capabilities may include publishing, browsing, search, downloading/importing, ratings, bookmarks, creator profiles, attribution, and updates. The exact launch feature set remains open.

### 8.1 Local-first sharing

Build local export/import packages before hosted community infrastructure. Local creation, package import/export, and gameplay must work offline.

### 8.2 Versioning and dependencies

The intended content model includes:
- Versioned packages and schemas.
- References to exact dependency versions.
- Local copies after download/import.
- Explicit updates rather than silent mutation.
- Preserved author/version history.
- Package and dependency validation before content is used.
- Content identity/integrity checks as appropriate.

An illustrative package could contain a manifest, game/experience definition, assets, gameplay definitions, stages, and progression data. This is only a conceptual example; do not treat the folder names or JSON layout as finalized.

### 8.3 Security and moderation

Community content must be treated as untrusted input. The intended security boundary is validated structured data plus sanitized media, not executable code or arbitrary engine resources.

Do not load untrusted community `.tres`, `.res`, `.pck`, scripts, or object-capable serialized data as a content-loading shortcut. The exact archive format, schema validation, media sanitation, resource limits, and migration strategy must be designed and tested before sharing is enabled.

When public user-generated content is introduced, moderation, reporting, blocking, takedown, privacy, and platform-policy obligations must be addressed. These are later online-service requirements, not reasons to build the online library before local sharing works.

---

## 9. Cross-platform product experience

Target platforms:
- Android.
- Windows.
- Linux.
- Web.

Full creation capabilities are a product goal on all four platforms. Do not silently replace phone creation with a limited remix-only tier.

The interfaces should be adapted to platform ergonomics rather than forced into one identical layout:

- **Android:** touch-first interaction, compact/contextual panels, drawers or sheets, large targets, gestures, and focused workflows where appropriate.
- **Windows/Linux:** desktop workspace, persistent or dockable panels, keyboard shortcuts, mouse and pen precision.
- **Web:** browser-aware workspace, browser storage and file import/export workflows, responsive navigation.
- **Future consoles:** a possible later target requiring controller-first navigation and TV-friendly UI; not a launch priority.

Shared systems should include document/model behavior, content definitions, gameplay rules, and editing operations. Platform-specific shells can use different scene compositions, navigation, input adapters, and storage/file workflows.

### 9.1 Shared editing behavior

Use one underlying document/model layer and one implementation per editing operation. Platform-specific UI controls invoke the same operations and work with the same saved data.

Do not build a large generalized command framework before the product needs it. Keep the shared layer lightweight and introduce abstractions only where repeated behavior justifies them.

Two invariants:
1. **Read-only queries:** UI, rendering, inspection, and lookup helpers do not mutate active selection, document state, or fallback state. State changes happen through explicit editing operations; undo/redo handles reversible edits.
2. **Persistent identity:** assets and gameplay entities that require cross-file references have stable persisted IDs. Resolution must not rely only on paths or names.

Undo/redo should be based on shared document changes rather than duplicated platform-specific behavior.

---

## 10. Technical direction

### 10.1 Engine

Godot 4.8 is the leading candidate for implementation. It is a design direction, not a substitute for validating target-platform requirements.

The intended implementation language is GDScript. Use native Godot structures such as `Image` and `ImageTexture` for pixel editing where appropriate.

The project should keep DANKYANZ content definitions distinct from incidental Godot scene/resource structure where practical. Runtime systems load validated definitions into engine objects.

Do not make claims that future engine migration will be automatic. A clean data boundary can reduce coupling, but migration still requires work.

### 10.2 Runtime and simulation

- Build the shmup runtime around reusable data-driven gameplay definitions.
- Official content should use the same structured definitions that future creators edit.
- A fixed simulation tick is the intended foundation for reproducible gameplay behavior.
- Inject seeded pseudo-random number generation into gameplay systems.
- Avoid wall-clock time and uncontrolled global random calls in gameplay logic.
- Keep queries/read paths free of hidden state mutation.
- Profile bullet throughput on target Android and Web hardware before choosing more complex optimization techniques.

A fixed tick and seeded PRNG support reproducible local testing and bug reports. Bit-perfect cross-device determinism is **not** an initial requirement. Revisit floating-point, trigonometric, and platform-consistency audits only if verified replays, leaderboards, or lockstep networking make them necessary.

### 10.3 Serialization and content validation

Use structured, versioned, validated content definitions. The exact schema and archive format remain open.

Do not deserialize untrusted content through mechanisms that instantiate arbitrary objects or execute scripts. Validate references, schema versions, resource limits, and dependencies before content reaches gameplay systems.

### 10.4 Platform risks to validate

The most important early technical risks are:
1. Bullet throughput and rendering performance on Android and Web.
2. Web export lifecycle, startup, audio activation, persistence, backup, and import/export.
3. Android phone editing ergonomics on real devices and screen sizes.
4. Android build/export workflow in the actual development environment.
5. Full creation workflow and data round-trips across all target platforms.

Measure the actual DANKYANZ build. Do not copy unverified engine-size or performance estimates into project requirements.

Godot features marked experimental should remain optional conveniences, not architectural dependencies.

---

## 11. Development roadmap

The roadmap describes implementation priority, not a reduction of the eventual product vision. Stages can overlap where useful, but later stages should not force avoidable rewrites of earlier data contracts.

### Stage 1 — Foundation

**Objective:** Validate the engine and establish the minimum foundations.

Focus:
- Confirm Godot 4.8 suitability.
- Validate Android, Windows, Linux, and Web exports.
- Prototype bullet throughput in the Compatibility renderer on Android and Web.
- Validate Web startup, storage, save/restore, and import/export.
- Prototype Android phone interaction and editing ergonomics.
- Establish initial data/identity/metadata conventions.

**Exit evidence:** A small technical prototype demonstrates the critical platform and performance assumptions, with measured results on representative target hardware. Exact thresholds must be decided from product targets and device testing.

### Stage 2 — Playable Game

**Objective:** Build a compelling playable shmup foundation.

Focus:
- Core player movement, combat, enemies, bullets, and encounters.
- Ship → Gun → Bullet equipment relationship.
- Ship transformation and per-level configurations.
- R&D validation for official configurations.
- Data-driven official enemies, attacks, bosses, and encounters.
- Build the first official Roguelite experience as the primary gameplay slice. Prove the run loop with branching node progression and an initial selection of battles, encounters, rewards, shops, events, and bosses.
- Establish the shared runtime primitives needed by Roguelite and reusable by the other modes.
- Add the secondary Arcade progression direction after the core Roguelite loop is working; do not let Arcade work displace Roguelite priorities.
- Keep Story as the lowest gameplay priority; its broader chapter and narrative implementation can follow the primary modes.
- Establish minimum asset metadata: stable asset ID, metadata version, pivot, coordinate convention, sockets, collision geometry, and basic frame references.

**Exit evidence:** Players can complete and replay the initial official Roguelite experience without opening an editor; its core gameplay uses structured definitions intended for later editing. The runtime foundations are reusable by Arcade and Story.

### Stage 3 — Gameplay Creation

**Objective:** Allow players to create and play custom gameplay content.

Focus:
- Attack patterns.
- Formations.
- Spawn/wave definitions.
- Encounters and bosses.
- Stages and supported progression composition, prioritizing Roguelite maps, nodes, run flow, and the content those nodes reference.
- Gameplay-scope event/condition/action logic for supported triggers, boss phases, encounter events, spawn rules, and stage progression.
- Save, reopen, validate, and replay.
- Use starter and imported artwork with the Stage 2 metadata seam.
- Practical playtesting/iteration workflow.
- Support Arcade progression after the primary Roguelite authoring workflow; Story composition can follow without requiring a separate content runtime.

**Exit evidence:** A creator can assemble, save, reopen, and play a custom encounter/stage using supported content and validated gameplay event logic, without requiring the full Asset Editor.

### Stage 4 — Asset Creation

**Objective:** Build the integrated pixel-art and specialized asset-authoring environment.

Focus:
- Core pixel drawing/editing tools.
- Layers, frames, animation, onion skinning, palettes.
- Advanced animation authoring for directional movement, asset-specific states and transitions, layered visuals, and multi-part sequences such as ship transformations.
- Shared event/condition/action authoring for asset presentation logic, including animation triggers and synchronization.
- Reusable VFX authoring, including sprite effects, particles, trails, beams, and attached effects.
- Shader presets and editable parameters, with a validated path for advanced custom shader authoring if platform constraints permit.
- Preview and validation of animation, VFX, and shader combinations on representative target platforms.
- Undo/redo and project save/reopen.
- PNG/spritesheet import/export.
- Specialized ship, gun, bullet, enemy, background, and decoration editors.
- Visual editing of pivots, sockets, hitboxes, hurtboxes, and other metadata.
- Platform-specific UI shells over shared document/editing behavior.

**Exit evidence:** A creator can author and save the required ship, gun, bullet, enemy, background, and decoration artwork and metadata inside DANKYANZ; create and reuse animation, VFX, and supported shader definitions; and use these assets in playable content on target platforms.

### Stage 5 — Sharing

**Objective:** Make creations portable and discoverable.

Focus:
- Validated local package export/import.
- Version-pinned dependencies and explicit updates.
- Integrity and compatibility checks.
- Then hosted Community Library discovery, publishing, moderation, and related online services.

**Exit evidence:** Local packages round-trip across devices without silently changing pinned dependencies. Online services are enabled only after package safety and moderation requirements are addressed.

### Deferred scope

Do not pull these forward without a clear prerequisite and product reason:
- Online co-op networking.
- Expanding Roguelite content and procedural complexity before the core Roguelite run loop is proven. Roguelite itself is the primary mode and is not deferred behind Arcade or Story.
- A full general-purpose textual scripting language.
- Arbitrary executable community content. (The restricted declarative event/condition/action system is part of the intended creation capability.)
- Hosted Community Library before local package workflows.
- Advanced pixel-art features before essential editing is reliable.
- General plugin/extension frameworks.
- Bit-perfect cross-device determinism before a feature requires it.
- Console support before the primary platforms are established.

---

## 12. Confirmed, recommended, and unresolved decisions

This document deliberately distinguishes certainty levels.

### 12.1 Established product requirements

- DANKYANZ is a shmup with integrated creation tools and community sharing.
- It is not a general-purpose game creator.
- Asset Editor and Gameplay Editor are separate tools.
- Players can create complete custom gameplay experiences inside DANKYANZ.
- Roguelite is the primary gameplay mode, Arcade is second, and Story is the lowest priority.
- Story, Roguelite, and Arcade are all intended gameplay modes.
- Co-op is intended to integrate into Roguelite and Arcade, not to be treated as a separate progression mode.
- Story co-op is unresolved.
- Full creation capability is a goal on Android, Windows, Linux, and Web.
- Platform interfaces should differ to suit their interaction models.
- Official R&D economy belongs to built-in gameplay.
- The five-stage development direction is Foundation, Playable Game, Gameplay Creation, Asset Creation, Sharing.

### 12.2 Recommended technical direction

- Godot 4.8 and GDScript.
- Shared document/model layer with platform-specific UI shells.
- Lightweight shared editing operations, not an over-engineered command framework.
- Read-only query helpers.
- Persistent IDs for cross-file references.
- Early versioned asset metadata and explicit coordinate conventions.
- Data-driven official and community gameplay definitions.
- Fixed simulation tick and injected seeded PRNG.
- Validated, non-executable community content.
- Local packages before online community infrastructure.

These recommendations should be validated against implementation evidence and current engine documentation.

### 12.3 Unresolved questions

Do not silently invent answers to these questions:

- Does Story support co-op?
- What are the exact player-count and local/online co-op requirements?
- What is the precise launch feature scope for each mode?
- What are the concrete device/performance targets?
- What is the final content schema and serialization format?
- What are the ID generation, import/copy, collision, and reference-repair rules?
- What exact coordinate precision and pixel-alignment policy is used?
- What is the final package/archive format?
- What are the detailed dependency migration and compatibility policies?
- What are the exact online Community Library features and moderation workflows?
- What are the detailed first-release boundaries for each editor and advanced animation authoring?
- What exact animation state, transition, directional-view, sequence, event-marker, and layered-animation schema is needed?
- What is the preferred creator-facing event/condition/action authoring interface: structured lists, visual nodes, or both?
- Which runtime events, conditions, and actions are available to asset-level versus gameplay-level logic?
- What execution limits, debugging tools, and validation feedback are required for authored logic?
- What VFX particle, trail, beam, attachment, and compositing capabilities are required initially?
- What VFX performance budgets and quality/fallback rules apply to Android and Web?
- Which built-in shader presets and parameters are required?
- Is custom shader code authoring included in the eventual creator toolset, and if so, what restrictions and cross-platform compatibility rules apply?

Resolve questions when they become necessary for the relevant design or implementation stage. Do not turn every open question into a blocking upfront research task.

---

## 13. Scope and architecture guardrails

1. Do not describe DANKYANZ as a game engine or standalone game creator.
2. Do not merge the Asset Editor and Gameplay Editor into one undifferentiated editor.
3. Do not treat Co-op as a separate progression mode by default; it is intended as a participation capability integrated into Roguelite and Arcade.
4. Do not reduce Android to a limited creation tier without an explicit product decision.
5. Do not duplicate editing logic just because platform interfaces differ.
6. Do not allow query/render helpers to mutate document or selection state.
7. Do not make cross-file references depend only on file paths.
8. Do not postpone the minimum asset metadata contract until the full Asset Editor.
9. Do not build official gameplay as one-off code that the Gameplay Editor cannot represent.
10. Do not load arbitrary executable community content.
11. Do not require online services for local creation or play.
12. Do not over-engineer abstractions before real requirements justify them.
13. Do not confuse eventual product scope with first implementation priority.
14. Do not prioritize Arcade or Story ahead of the primary Roguelite experience.
15. Treat advanced animation (directional, state-based, transition-driven, layered, and sequenced) as a core authoring requirement; do not reduce the Asset Editor to a basic frame timeline.
16. Treat VFX and shader definitions as reusable, validated visual capabilities with platform-aware limits and fallbacks.
17. Keep event/condition/action logic restricted and data-driven; do not turn it into unrestricted general-purpose scripting or allow presentation logic to own gameplay outcomes.
18. Do not claim features, tests, performance, or milestones are complete without evidence.

---

## 14. How to use this document in a fresh development conversation

Treat this file as the authoritative **product and design baseline**, not as proof that anything has already been implemented.

At the start of repository work:
1. Inspect the actual repository and current branch.
2. Read this concept document.
3. Read the current roadmap and known issues if they exist.
4. Read architecture documentation when changing data formats, serialization, or editor/runtime boundaries.
5. Inspect only the relevant repository skills before coding.
6. Compare the actual codebase with the concept; never assume the code already follows it.
7. Make small, targeted changes and validate them.
8. Keep implementation status separate from product intent.
9. Update concise project documentation when verified decisions or implementation state change.

Do not recreate old worker workflows or carry forward assumptions from a previous repository. The new repository starts from its actual contents and this design baseline.

**The core principle is: preserve the product vision while sequencing implementation to reduce risk.**

<div align="center">

<img src="./assets/rust-saint-banner.jpg" alt="The Rust Saint — a choice-driven post-apocalyptic Android RPG" width="100%">

**Every decision opens a door. Not every door leads back.**

</div>

## Overview

The Rust Saint is an original, English-language narrative RPG for Android, inspired by the atmosphere and deliberate pace of classic text adventures. It combines illustrated locations, branching choices, resource management and survival-oriented decision-making in a decaying industrial world.

Players navigate the ruins through an interconnected network of locations, uncover information, manage limited equipment and negotiate the consequences of their actions. The emphasis is on meaningful decisions rather than rapid combat or a linear progression.

**Status:** In active development · **Development snapshot:** v0.1.37 · **Platform:** Android

## Development snapshot

| 88 | 111 | 23,702 |
| :---: | :---: | :---: |
| Ashfall locations represented | Spatial connections | Words in the current Ashfall script |

The figures describe the current city chapter, not the completed game. Locations include initial and return descriptions; some share artwork. Later regions, the full prologue transition and the final endings remain in development.

## World and visual direction

Ashfall is an industrial settlement where survival relies on improvised technology, trade, scarce supplies and uneasy alliances. Its visual identity combines corroded metal, muted colours, oppressive architecture and small pockets of light.

<table>
  <tr>
    <td width="33%"><img src="./assets/industrial-district.jpg" alt="Industrial district artwork" width="100%"></td>
    <td width="33%"><img src="./assets/quarantine-zone.jpg" alt="Quarantine zone artwork" width="100%"></td>
    <td width="33%"><img src="./assets/industrial-interior.jpg" alt="Industrial interior artwork" width="100%"></td>
  </tr>
  <tr>
    <td align="center">Industrial district</td>
    <td align="center">Quarantine zone</td>
    <td align="center">Industrial interior</td>
  </tr>
</table>

*Selected artwork from the game assets. These are environment illustrations, not gameplay screenshots.*

## Gameplay systems

| System | Current implementation |
| --- | --- |
| Exploration | Connected locations, revisits, restricted routes, shortcuts and optional dead ends |
| Choices and consequences | State-dependent actions, alternative quest outcomes and persistent story flags |
| Tactical encounters | Illustrated prologue encounters with risk assessments, scouting, ammunition and injury consequences |
| Inventory and economy | Equipment, tools, supplies, credits, debt and item-dependent interactions |
| Contracts and investigation | Multiple connected objectives, optional evidence gathering, alternative resolutions and reporting |
| Companions | Optional recruitment in the current city chapter |
| Journal | Tracks important objectives, events and outcomes |
| Checkpoints | Local progress persistence, fatal-action recovery and a separate departure checkpoint |
| Interface | Illustrated portrait scenes, metal-styled choice cards, bottom navigation, inventory, journal and settings |

The full implant progression system, expanded companion roster and final multi-ending campaign are design goals, not finished features.

## Narrative design

The story is built around interconnected locations and conditional actions rather than a simple sequence of chapters. Choices change the world state: they can make routes available, consume resources, affect characters, or change how a contract can be resolved.

A first visit and a return visit can present different narrative text. Quest outcomes and important decisions persist across scenes, allowing earlier actions to influence later opportunities.

The following is a simplified, spoiler-free illustration of the implemented design approach; it does not reveal the actual story graph.

```mermaid
flowchart TD
    A[Enter location] --> B[Read scene and inspect options]
    B --> C{Requirements satisfied?}
    C -->|No| D[Explore or find an alternative]
    D --> A
    C -->|Yes| E[Choose an action]
    E --> F[Evaluate rules and update state]
    F --> G{Outcome}
    G -->|Continue| H[Save checkpoint and navigate]
    H --> A
    G -->|Danger or failure| I[Resolve consequence or restore checkpoint]
    I --> A
```

## Technical architecture

| Layer | Implementation |
| --- | --- |
| Platform | Native Android application, Java, Android Studio |
| Build | Android Gradle Plugin 8.9.2; compile SDK 35, min SDK 23, target SDK 34 |
| Presentation | Android views, programmatic UI, image resources, custom-styled dialogs and navigation |
| Game state | Android-independent Java models, resource tracking, flags and conditional action rules |
| World graph | Registered locations, explicit spatial links and quest-dependent traversal gates |
| Narrative content | English scene, return-visit and event text stored in Android raw resources; structured authoring data |
| Persistence | SharedPreferences, encoded campaign state and separate recovery snapshots |
| Verification | Java model checks and Python-based static resource validation |

```mermaid
flowchart LR
    P[Player interaction] --> U[Native Android UI]
    U --> M[Java game state and rules]
    G[World graph and quest modules] --> M
    T[Story text and artwork] --> U
    M --> S[Local checkpoint storage]
    M --> U
    S --> M
```

The state model separates quest rules, traversal and outcomes from Android-specific presentation so that many game logic scenarios can be checked without an emulator.

## Testing and validation

The v0.1.37 source package documents **430 passing Java model assertions** covering mission, city exploration and quest logic. These historical test results are reported by the development package, not a fresh Java run.

For this portfolio snapshot, static and dynamic resource references, event-text coverage, XML, version metadata, room references and archive integrity were revalidated. The city location and connection counts and the script word total were also checked against the source assets.

A fresh Android build, emulator session, device-wide UI check and Java regression run were not performed for this portfolio preparation. No APK is distributed here.

## Roadmap

- [x] Illustrated prologue preview and initial city exploration
- [x] Ashfall city map coverage and conditional navigation
- [x] Inventory, journal, checkpoint persistence and current quest systems
- [x] Departure from Ashfall to the edge of the next region
- [ ] Complete the prologue catastrophe and time transition
- [ ] Expand the world beyond Ashfall and add later regions
- [ ] Extend combat, implants, equipment and companion progression
- [ ] Develop the remaining narrative branches and three planned finales
- [ ] Complete device testing, polish and release preparation

## About this repository

This is a public portfolio showcase of a personal game development project by **Roland Csubak**, created through iterative narrative design, technical implementation, testing and AI-assisted development and artwork.

The complete source code, internal story scripts, detailed quest solutions and unreleased narrative content are intentionally kept private. No playable build or asset licence is included in this showcase.


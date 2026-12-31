# Aviation Operations & Emergency Systems (AOES)

![Version](https://img.shields.io/badge/Version-0.15.9-blue)
![Status](https://img.shields.io/badge/Status-WIP-orange)
![Nuclear Option](https://img.shields.io/badge/Nuclear%20Option-0.35.4-green)
![BepInEx](https://img.shields.io/badge/BepInEx-5.4-blue)

## Overview

Aviation Operations & Emergency Systems (AOES), formerly
Advanced Failure System (AFS), is an aviation immersion
expansion for Nuclear Option.

AOES introduces dynamic aircraft emergencies, mechanical
failures, autonomous airfield emergency services, search
and rescue operations, and additional aircraft systems.

The objective is to expand aviation realism and immersion
while maintaining Nuclear Option's accessible gameplay.

## Features

### Dynamic Aircraft Failures

- Physical bird flocks and dynamic bird strikes.
- Cumulative engine damage from bird ingestion.
- Engine fires and flameouts.
- Engine stuttering and reduced thrust.
- Manual engine shutdown and restart.
- Probabilistic engine recovery.
- Hydraulic malfunctions.
- Radar failures and restart procedures.
- Randomized individual landing gear failures.
- Individual landing gear failure indications.
- Fuel leaks and progressive aircraft damage.
- Emergency warning sounds and visual effects.

### Fuel and Fire Management

- Manual fuel dumping.
- Manual fuel ignition.
- Afterburner-induced fuel ignition.
- Dynamic fuel fire effects.
- Automatic 10% fuel reserve protection.
- Escalating fires when fuel leaks and engine fires coexist.
- Progressive damage from uncontrolled fires.
- Persistent aircraft and crash-site fires.
- Emergency fire suppression.

### Airport Emergency Services

AOES introduces autonomous emergency response vehicles
with dedicated roles and custom liveries.

#### Aircraft Rescue and Firefighting (ARFF)

- Autonomous emergency dispatch.
- Functional firefighting water cannon.
- Aircraft and crash-site fire suppression.
- Air traffic control tower fire suppression.
- Emergency lights and sirens.

#### Emergency Medical Services (EMS)

- Dedicated medical response vehicles.
- Manual emergency medical requests.
- MAYDAY-based emergency dispatch.
- Downed pilot recovery.
- Emergency lights and sirens.

#### Engineering Services (ENG)

- Manual aircraft maintenance requests.
- Partial aircraft damage restoration.
- Mechanical repair sound effects.
- Sequential maintenance assignments.
- Automatic destroyed ATC tower reconstruction.
- Dedicated amber warning lights.

All emergency ground services operate under a neutral,
cross-faction emergency response policy.

### Search and Rescue (SAR)

AOES introduces SAR-01, a dedicated UH-90 Ibis rescue
helicopter equipped with a custom emergency services livery.

- Autonomous search and rescue operations.
- Functional rescue basket.
- Manual rescue requests.
- Map-selected downed pilot recovery.
- Multiple survivor recoveries during a single sortie.
- Rescue request queuing.
- Increased emergency transit speed.
- Dynamic home base selection.
- Neutral, cross-faction survivor recovery.
- Optional NO Infantry integration.

### Aircraft Operations

- Independent weapon safety controls.
- SAFETY ON by default when spawning.
- Automatic safety release following confirmed takeoff.
- Manual safety control throughout flight.
- MAYDAY emergency declarations.
- Dedicated aircraft failure management interface.
- Emergency services request interface.
- Keyboard and HOTAS compatibility.

### Performance

AOES includes optimizations designed to minimize unnecessary
processing during normal flight and large-scale missions.

- Optimized emergency vehicle navigation.
- Efficient idle-state processing.
- Selective aircraft collision exclusion.
- Optimized bird flock processing.
- Reduced redundant audio and lighting updates.
- Cached textures and materials.
- Improved runtime resource cleanup.
- Reduced temporary memory allocations.


## Emergency Fleet Showcase

### Search and Rescue — SAR-01
![SAR Helicopter](Updated%20SAR%20Livery.png)

### Aircraft Rescue and Firefighting — ARFF-01
![Fire and Rescue](Updated%20Fire%20Rescue%20Livery.png)

### Emergency Medical Services — EMS-02
![Medical Response](Updated%20EMS%20Livery.png)

### Engineering Services — ENG-03
![Engineering Services](Updated%20Engineering%20Livery.png)

## Compatibility

| Component | Support |
| --- | --- |
| Nuclear Option 0.35.4 | Supported |
| BepInEx 5.4.23.5 | Required |
| Overwatch Dynamic Radio Network | Integrated |
| NO Infantry | Optional integration |
| Modded aircraft | Supported where compatible |
| Keyboard and HOTAS | Supported |

Multiplayer compatibility has not been fully validated.
AOES is primarily intended for single-player gameplay.

## Installation

1. Install BepInEx 5 for Nuclear Option.
2. Download the latest AOES release from the Releases page.
3. Extract the installation archive into your Nuclear Option
   installation directory.
4. Ensure the AOES plugin is located inside BepInEx/plugins.
5. Launch Nuclear Option.

If upgrading from an older AFS installation, remove the
legacy plugin DLL and follow the included migration instructions.

Do not install multiple copies of AOES or Voice Limits.

## Downloads

[Download AOES from GitHub Releases](https://github.com/kroge117/Aviation-Operations-Emergency-Systems/releases)

## Development Status

AOES is currently in active development.

The current version is a public WIP development preview,
not the final 1.0 release.

Core gameplay systems have undergone gameplay testing.
Further performance, aircraft compatibility and long-term
stability testing is ongoing.

Bugs and unexpected behavior may occur.

## Reporting Issues

When reporting a bug, please include:

- AOES version.
- Nuclear Option version.
- Aircraft involved.
- Description of the issue.
- Steps to reproduce the issue.
- Installed mods.
- BepInEx LogOutput.log, if available.

Screenshots and gameplay recordings are also appreciated.

[Report an Issue](https://github.com/kroge117/Aviation-Operations-Emergency-Systems/issues)

## Future Development

- Continued performance optimization.
- Expanded aircraft compatibility.
- Emergency service reliability improvements.
- Extended stability testing.
- Community feedback and balancing.
- Preparation for the official 1.0 release.

## Credits

Developed by Cryptic Kay (kroge117).

AI Disclosure: Developed with the assistance of OpenAI Codex.

Thanks to the Nuclear Option modding community for their
feedback, assistance and continued support.

AOES is an unofficial community modification and is not
affiliated with Shockfront Studios.

---

**Aviation Operations & Emergency Systems**

*Beyond combat. Beyond flight. Aviation operations.*

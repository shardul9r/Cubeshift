# CubeShift

**A voxel-style player transformation mod for Minecraft Java Edition.**

CubeShift reimagines the player model as a living collection of cubes, using the colours of the player's skin and equipped armour. Its signature transformations turn the player into a boat in deep water, scatter the body into a rebuilding pile after a hard landing, or disguise the player as a held block.

> **Port status:** This repository is the Minecraft **1.20.1 / Fabric** port workspace. The supplied upstream source targets Minecraft 26.3 and uses newer Minecraft rendering, networking and entity APIs. A 1.20.1-compatible build is **not yet verified**. Do not treat this repository as a released 1.20.1 build until the port compiles and is tested in-game.

## Planned compatibility

| Component | Target |
| --- | --- |
| Minecraft Java Edition | 1.20.1 |
| Mod loader | Fabric Loader 0.15.0–0.20.1 |
| Java runtime | Java 17 (target; verify during build) |
| Build system | Gradle + Fabric Loom |

## Features

- **Voxel player rendering** — render player body parts as cubes coloured from the player's skin.
- **Armour-aware appearance** — use equipped armour colours in the voxel body.
- **Water-to-boat transformation** — assemble the cubes into a controllable boat in suitable water.
- **Fall and rebuild effect** — scatter the voxel body after a hard landing and reconstruct it.
- **Block disguise** — crouch while holding a full block to blend into the environment.
- **Configurable effects** — settings for cube rendering, distance, spacing, armour, sounds, falls and disguises.

Feature availability and behaviour in the 1.20.1 port remain subject to implementation and compatibility testing.

## Build

The project will use the Gradle wrapper. Once the 1.20.1 migration is complete:

```bash
./gradlew build
```

The distributable JAR will be generated under `build/libs/`.

## Installation

A release JAR is not available yet. When a verified 1.20.1 release is published:

1. Install Minecraft Java Edition 1.20.1.
2. Install Fabric Loader in the supported version range.
3. Install the matching Fabric API build.
4. Place the CubeShift JAR in your Minecraft `mods` folder.
5. Launch the Fabric profile.

## Compatibility and testing

The 1.20.1 port must be tested against the supported Fabric Loader range, including client startup, single-player, dedicated-server behaviour, player rendering, armour, boat transformation, disguises and fall effects. Compatibility should only be advertised after those tests pass.

## Credits and license

CubeShift is based on the supplied CubeShift 1.0.2 source distribution by **Nikandr Software Limited / BlockMap**. The upstream project identifies its license as **MIT**. Preserve the original copyright and license notices in redistributed source and binaries. This port is an independent compatibility effort and is not an official Minecraft product.

Minecraft is a trademark of Microsoft/Mojang. This project is not approved by or associated with Microsoft or Mojang.

---

**Repository:** [shardul9r/Cubeshift](https://github.com/shardul9r/Cubeshift)

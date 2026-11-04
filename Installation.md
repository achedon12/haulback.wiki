# Installation

Haulback runs **only on the client**. The server does not need anything.

## Requirements

| What | Version | Where |
|---|---|---|
| Minecraft | 1.21.11 | |
| Fabric Loader | 0.18.2 or newer | <https://fabricmc.net/use/> |
| Fabric API | any build for 1.21.11 | <https://modrinth.com/mod/fabric-api> |
| Baritone **API** | 1.17.0, Fabric | <https://github.com/cabaletta/baritone/releases/tag/v1.17.0> |
| Haulback | latest | <https://github.com/achedon12/haulback/releases/latest> |

> Download `baritone-api-fabric-1.17.0.jar`. The `standalone` builds hide the API that Haulback relies on, so they will not work.

## Vanilla launcher, Prism, MultiMC, Modrinth App

Drop `baritone-api-fabric-1.17.0.jar` and `haulback-x.y.z+1.21.11.jar` into the instance's `mods` folder, next to Fabric API.

## Lunar Client

Lunar loads Fabric mods from its profiles:

1. Select a **Fabric 1.21.11** profile in the launcher.
2. Open the profile's mods folder (on Linux: `~/.lunarclient/profiles/<profile>/mods/fabric-1.21.11/`).
3. Copy both jars there and restart Lunar.

## Check it worked

In game, press `H`. The Haulback panel should open. If nothing happens, see the [[FAQ]].

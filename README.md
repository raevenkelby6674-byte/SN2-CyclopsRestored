<h1 align="center">Cyclops Restored</h1>

<p align="center"><strong>The Cyclops submarine for Subnautica 2</strong></p>

<p align="center">Bring the original Cyclops into Subnautica 2 as a mobile base you can pilot, build inside and dock your Tadpole in.</p>

<p align="center"><strong>English</strong> | <a href="./README.zh-CN.md">中文</a></p>

<p align="center">
  <a href="https://github.com/raevenkelby6674-byte/SN2-CyclopsRestored/releases/tag/v0.9.0-beta.7">Download</a> ·
  <a href="#download-and-installation">Installation</a> ·
  <a href="#features">Features</a> ·
  <a href="./COMMANDS.md">F10 commands</a> ·
  <a href="./COMMANDS.md#cyclops-damage">Damage tables</a> ·
  <a href="#whats-new">What's new</a> ·
  <a href="https://github.com/raevenkelby6674-byte/SN2-CyclopsRestored/releases/download/v0.9.0-beta.7/CyclopsRestored-Source.zip">Source</a> ·
  <a href="https://github.com/raevenkelby6674-byte/SN2-CyclopsRestored/issues">Feedback</a>
</p>

**[F10 command guide](./COMMANDS.md)** covers the test rifle, spawns, time and three combat settings. [Cyclops damage and shield costs](./COMMANDS.md#cyclops-damage) compares hits survived by a 3,000 HP hull with challenge combat off and on.

## Features

- **Autonomous cruise** lets you choose a base beacon and find a berth in nearby open water. You can leave the helm, open a locker, use the chassis terminal or swim outside while the ship follows its route.
- **Shared storage** makes five built-in lockers and ordinary lockers placed on board available to crafting, building and remote material pickup under the game's usual rules. Battery slots, upgrade slots and vehicle cargo remain separate.
- **Equipment** includes a Stasis Rifle with a 6–30 second field based on charge and no immunity by default. Claim the four-mode test rifle in Survival or Creative with `cyclops_testgun` in the F10 console. Its modes are stasis, damage, summoning and teleportation.
- **Piloting and exploration:** speed settings, engine efficiency upgrades, interior and exterior lights, external cameras, sonar, shields and decoys.
- **Interior building:** place native game facilities inside the ship and connect them to its power network. Supports onboard generators and Tadpole docking, charging and repairs.
- **Storage and upgrades:** keeps the original locker layout. The three storage compression tiers allow stacks of **32 / 64 / 128** matching items. Middle-click to choose how many items to take. Tools and batteries with individual data remain separate.
- **Deep diving:** starts at a crush depth of **1,000 m**. The three depth upgrades raise it to **3,000 / 6,000 / 10,000 m**.
- **Names and colors:** locker names appear on their original nameplates, while the ship name appears on its beacon. The color editor includes a rotatable 3D preview.
- **Wreck recovery:** when hull health reaches zero, the ship leaves a wreck with recoverable supplies and modules. Each occupied locker slot is packed into one cargo sphere, preserving the item count and data.
- **Co-op:** every player can pilot, use storage, install modules and build inside the ship. The helm still follows normal seat occupancy rules.

A cargo sphere makes one unpack attempt when placed in an intact Cyclops locker. Capacity follows that ship's current storage upgrade. If there is not enough room, the sphere stays intact; free up space and reinsert it to try again.

## Download and installation

**For Subnautica 2 on Windows Steam, game build `0.2.0.2-142521` (Tar Trek Hotfix 2, Steam 27219222).** The matching loader is UE4SS `v3.0.1 Beta #0` (`1ba38db4`, package `3.0.1-1176-g1ba38db4`). This mod is for the sequel, not the first Subnautica or Below Zero.

To play, download **`CyclopsRestored-Win64.zip`**. `CyclopsRestored-Source.zip` contains development source, not an installable mod. These filenames will stay the same across updates; the actual build is recorded in `VERSION.txt` inside the archive.

1. Exit the game and back up your save. Use the matching backup if you roll back.
2. Install the matching UE4SS build. Place its `dwmapi.dll` and `ue4ss` folder in `Subnautica2/Binaries/Win64/`, beside `Subnautica2-Win64-Shipping.exe`. Skip this step if that version is already installed. [UE4SS downloads](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental/UE4SS_v3.0.1-1176-g1ba38db4.zip) · [Installation guide](https://docs.ue4ss.com/dev/installation-guide.html)
3. Extract the Win64 archive and **merge its `Subnautica2` folder into the game root**. In Steam, choose **Manage → Browse local files** to find that folder.
4. Start the game. For co-op, the host and every joining player need the same complete mod package.

The installation should contain these two folders:

```text
Game root/
└─ Subnautica2/
   ├─ Mods/CyclopsRestored/
   │  ├─ CyclopsRestored.uplugin
   │  └─ Content/Paks/Windows/   (.pak, .utoc, .ucas)
   └─ Binaries/Win64/ue4ss/Mods/CyclopsRestored/
      ├─ enabled.txt
      ├─ Scripts/
      └─ native/  (CyclopsFinitePower.dll, CyclopsConsolePaste.dll)
```

**Updating an older version:** exit the game, move the two `CyclopsRestored` folders shown above outside the game directory, then install the new files. This keeps old scripts from being mixed with the update. Keep your saves, UE4SS and other mods.

## Building the Cyclops in game

Use the Habitat Builder to place the Mobile Vehicle Bay. In sufficiently deep, open water, use the bay's control screen to build the Cyclops. Once aboard, use the native Habitat Builder to place interior facilities and the ship's upgrade station to install modules.

The interface follows the game language, with 11 languages including Chinese, English, Japanese and Korean.

## What's new

**v0.9.0-beta.7** is a prerelease of internal build `0.9.0-beta.132-tar-trek-test`. The host and all guests need the same build.

Stasis resistance is off by default. The standard rifle and blue test mode hold targets for the remaining field lifetime. You can freeze them again immediately after release. In F10, the host can enter `cyclops_stasis_nerf on` to enable tiered limits and immunity or `cyclops_stasis_nerf off` to turn them off. Use `cyclops_stasis_nerf status` to check. The setting resets when the world reloads.

1. Use the Habitat Builder to place a Cruise Beacon on the indoor floor of a fixed base. It costs one titanium and one quartz. Put away the builder and left-click the beacon to name it.
2. Start the engine and press Cruise below the fastest gear. The top camera shows only eligible beacon icons. Left-click an icon to depart, scroll through overlapping icons or right-click to cancel selection.
3. Press Cruise again at the helm or deliberately steer to take over. Opening panels, swimming and changing pilots leave the route intact. The ship waits and retries if it lacks power, the bay is busy or the path is unavailable. Arrival, loss of the beacon or ship, and world unload end the voyage. Loading a save does not restart cruise.

Co-op material requests, reconnects and wreck recovery have additional checks for repeated deliveries. If a transfer is unconfirmed, check both inventories before retrying. Recovery can hold items from older saves until their delivery status is clear.

Offline regression tests passed. Long-distance unattended travel, frame rates and full co-op sessions still need in-game testing. Locker names and custom paint previews can occasionally display incorrectly.

## Source and feedback

The source archive includes the project's Lua code, native bridge, editor tools, translations and tests under the MIT license. See `BUILDING.md` inside the archive for development instructions. Licenses and asset notices are included there as well.

To report a bug, open an Issue with your game and mod versions, whether you were hosting or joining, and the steps that triggered it. A screenshot or relevant log excerpt helps.

<div align="center">

<img src="assets/btc-studio-logo.png" alt="BornToCraft Studio logo: a silver and copper B-machine wrapped in ivy" width="180" />

# BornToCraft Studio

**Minecraft plugins and builds** · Typewriter extensions · Paper and Velocity forks

<a href="https://borntocraftstudio.net"><img src="https://img.shields.io/badge/Website-borntocraftstudio.net-3b57c9?style=flat-square" alt="Website" /></a>
<a href="https://docs.borntocraftstudio.net"><img src="https://img.shields.io/badge/Docs-docs.borntocraftstudio.net-b4673f?style=flat-square" alt="Docs" /></a>
<a href="https://discord.gg/PwTPW3Jcmd"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://www.youtube.com/@BornToCraftStudio"><img src="https://img.shields.io/badge/YouTube-@BornToCraftStudio-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube" /></a>

</div>

---

## What you will find here

| | |
|---|---|
| **Free extensions** | 22 open-source extensions (17 maintained) for the [Typewriter plugin](https://github.com/gabber235/Typewriter) (by [@gabber235](https://github.com/gabber235)), all GPLv3 and documented on [docs.borntocraftstudio.net](https://docs.borntocraftstudio.net). Browse them by the [`typewriter-extension`](https://github.com/search?q=user%3ARenaudRl+topic%3Atypewriter-extension&type=repositories) topic. |
| **Premium extensions** | On [BuiltByBit](https://builtbybit.com/creators/borntocraftstudio.782183/) and [Voxel Shop](https://voxel.shop/user/57304/borntocraftstudio). |
| **Server fork** | [BTC Core](https://github.com/RenaudRl/BTC-CORE-Fork): Paper fork built on AdvancedSlimePaper. |
| **Proxy fork** | [BTC Velocity](https://github.com/RenaudRl/BTCVelocity): Velocity fork for the BTC network. |
| **Builds** | Coming soon. |

Java 25 · Kotlin · Paper · Folia · Velocity · AdvancedSlimePaper

---

## Typewriter extensions

<details open>
<summary><b>Quests and data</b></summary>

| Extension | What it does |
|---|---|
| [QuestCodex](https://github.com/RenaudRl/Typewriter-QuestCodexExtension-Public) | Quest journal, progression tracking and waypoints |
| [Tracking](https://github.com/RenaudRl/Typewriter-TrackingExtension) | Player tracking, markers and event hooks |
| [NumericalStorage](https://github.com/RenaudRl/TypeWriter-NumericalStorage) | Persistent numeric facts and counters |

</details>

<details>
<summary><b>Gameplay</b></summary>

| Extension | What it does |
|---|---|
| [EnchantmentCreator](https://github.com/RenaudRl/Typewriter-EnchantementCreatorExtension) | Custom enchantments, effects and triggers |
| [AdvancedShops](https://github.com/RenaudRl/AdvancedShopsExtension) | Shop and economy system |
| [Puzzle](https://github.com/RenaudRl/TypeWriter-PuzzleExtension) | Client-side puzzle objectives: lever orders, laser grids, memory sequences |
| [Vanilla](https://github.com/RenaudRl/TypeWriter-VanillaExtension) | Hooks into vanilla mechanics and events |
| [CustomBiome](https://github.com/RenaudRl/TypeWriter-CustomBiomeExtension) | Per-player biome overrides and biome-driven triggers |
| [Corpse](https://github.com/RenaudRl/TypeWriter-CorpseExtension) | Player corpses on death, multi-backend models, loot menu |

</details>

<details>
<summary><b>Immersion and interfaces</b></summary>

| Extension | What it does |
|---|---|
| [Companion](https://github.com/RenaudRl/TypeWriter-Companion-Public) | NPC companion system |
| [OmniGUI](https://github.com/RenaudRl/Typewriter-OmniGUIExtension) | Menu framework: views, pagination, dynamic layouts |
| [InputTrigger](https://github.com/RenaudRl/TypeWriter-InputTrigger) | Turn player input into Typewriter triggers |
| [DialogMenu](https://github.com/RenaudRl/Typewriter-DialogMenuExtension) | Custom dialog menus |

</details>

<details>
<summary><b>Community</b></summary>

| Extension | What it does |
|---|---|
| [VoteSystem](https://github.com/RenaudRl/TypeWriter-VoteSystem-Public) | Player voting and rewards |
| [Community](https://github.com/RenaudRl/CommunityExtension) | Discord integration |

</details>

<details>
<summary><b>Integrations</b></summary>

| Extension | Bridges |
|---|---|
| [MythicMobs](https://github.com/RenaudRl/Typewriter-MythicMobs) | MythicMobs engine |
| [MMOInventory](https://github.com/RenaudRl/Typewriter-Mmoinventory) | MMOInventory |

</details>

<details>
<summary><b>Legacy</b> (still GPLv3, no longer maintained)</summary>

| Extension | What it does |
|---|---|
| [RegionProtection](https://github.com/RenaudRl/Typewriter-RegionProtectionExtension) | Zone and region protection, replaced by the official Region extension |
| [ArcheryMinigame](https://github.com/RenaudRl/TypeWriter-ArcheryMinigameExtension-Public) | Archery minigame |
| [AdvancedEnchantments](https://github.com/RenaudRl/TypeWriter-AdvancedEnchantmentsExtension) | AdvancedEnchantments bridge |
| [DualDisplay](https://github.com/RenaudRl/TypeWriter-DualDisplayExtension) | Multi-point text display |
| [PocketGUI](https://github.com/RenaudRl/TypeWriter-PocketGUI-Public) | Portable GUI menus |

</details>

---

## Server infrastructure

<table>
<tr>
<td width="50%" valign="top">

### [BTC Core](https://github.com/RenaudRl/BTC-CORE-Fork)
<sub>Paper 26.3 fork, built on AdvancedSlimePaper</sub>

- 220 → 33.8 ms MSPT, measured with 50 players on 50 SlimeWorld islands
- Redstone compiler about 4.8× faster than Alternate Current, with no neighbour updates
- 57 NMS performance hooks, shipped as Paperweight feature patches
- Zero Features: strip vanilla recipes, advancements and stats without breaking the systems
- Public API: `dev.btc.core:api`

</td>
<td width="50%" valign="top">

### [BTC Velocity](https://github.com/RenaudRl/BTCVelocity)
<sub>Velocity fork for the BTC network</sub>

- Minecraft 26.3 (protocol 777)
- Native permission resolver, no LuckPerms dependency
- Versioned `btc:bridge` protocol between proxy and backends
- Pixel-accurate MOTD alignment, Redis/Valkey/Dragonfly, PostgreSQL
- Public API: `dev.btc.velocity:api`

</td>
</tr>
</table>

Artifacts are published to the Maven repository at [borntocraftstudio.net/repo](https://borntocraftstudio.net/repo/).

---

## Licence

Everything above is **GPL-3.0-or-later**: run it, fork it, build on it, commercially too.
Extensions ship a linking exception so they can be combined with the Typewriter engine. Each repository carries a `NOTICE.md` with the attribution and the statement of changes the GPL requires.

The **BornToCraft** and **BTC Studio** names and logos are not covered by the licence: fork the code freely, but rebrand your fork.

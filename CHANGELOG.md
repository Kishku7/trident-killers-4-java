# Changelog

All notable changes to Trident Killers 4 Java are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.5.1] - 2026-12-11

For the Minecraft 26.4 builds only. The change below is in the NeoForge build; the Fabric build is unchanged in behaviour and carries the same number so both loaders match. Every other build is unchanged.

- Changed: rebuilt and tested against NeoForge 26.4.0.19-beta (was 26.4.0.0-beta). There is no change in behaviour, and the jar still loads on every NeoForge 26.4 build.

## [1.5.0] - 2026-12-08 (26.4 cells)

### Added
- **Minecraft 26.4 (release) support on Fabric and NeoForge.** The jars accept the whole 26.4 line.
  NeoForge is built against 26.4.0.0-beta.

## [1.4.0] - 2026-11-24 (Fabric 26.4 cell only)

### Added
- **Minecraft 26.4 (pre-release 1) support on Fabric.** New 26.4 cell, pinned to 26.4-pre-1 (pack_format 104). The jar
  accepts 26.4-pre.1 only, like every pre-release build of a new line; the other lines are not rebuilt.

## [1.3.0] - 2026-09-18

### Added
- **NeoForge support on MC 26.3.** The 26 NeoForge matrix stopped at 26.2 under a "no NeoForge
  upstream yet" note that is no longer true -- and was never the real obstacle. NeoForge ships 26.3
  betas (now `26.3.0.6-beta`); what failed was ModDevGradle. On 2.0.141 the NFRT
  `:createMinecraftArtifacts` recompile dies inside Minecraft's own source (NeoForge's access
  transformer widens `HolderSet.Named.contents()` to public and the widening is not propagated to the
  anonymous subclass `HolderSet.emptyNamed` returns), before a line of mod source is compiled.
  MDG 2.0.147 builds the identical cell clean.

### Changed
- **26.3 cell moved from MC 26.3-snapshot-7 to MC 26.3 (stable, 2026-09-15).** The snapshot-exclusive
  single-build pin is replaced by the ordinary closed prerelease-inclusive range `>=26.3- <26.4`
  (Fabric) / `[26.3,26.4)` (NeoForge). Resource `pack_format` `95` -> `97`, read from 26.3's own
  `resources/version.json` -- the ladder ran 89..95 across the snapshots then jumped TWO to 97 at
  pre-1, so it is read and never extrapolated.
- fabric-api `0.156.2+26.3` -> `0.161.0+26.3`, fabric-loader `0.19.3` -> `0.19.5`,
  NeoForge `26.3.0.6-beta`, ModDevGradle `2.0.147`.

### Notes
- **No source change required.** The 26.3 gates that land after snapshot-7 were checked against this
  mod and none are touched: the pre-1 worldgen / `ChunkStatus` merge, `RegionFileStorage`,
  `getStructureManager` -> `getStructureTemplateManager`, the renamed explorer-map ids, the pre-2
  `tickChunks` change, and the rc-1 `blockUsingItem` / `blockedByItem` and `LevelExtractor` changes.
  TK4J is server-only and its only `CommandSourceStack` use is as a type parameter, never a
  construction, so the pre-1 constructor argument drop does not reach it.
- Only the 26.3 cells were rebuilt; every other cell keeps the version it already shipped.

## [1.2.14] - 2026-08-05

### Changed
- **Fabric 26.3 cell moved to MC 26.3-snapshot-7** (from snapshot-6): fabric-api
  `0.156.1+26.3` -> `0.156.2+26.3`, resource `pack_format` `94` -> `95`, exclusive window
  `[26.3-alpha.6, 26.3-alpha.7)` -> `[26.3-alpha.7, 26.3-alpha.8)`. Every 26.3 snapshot bumps
  pack_format by one, so each jar stays snapshot-exclusive. No other cell changed.

### Notes
- **No source change required.** snapshot-7's breaking surfaces were checked against this mod and
  none are touched: the trailing `Prediction` argument on `LivingEntity.drop(ItemStack, boolean)` /
  `Inventory.placeItemBackInInventory`, the client-side `LocalPlayer.drop(boolean)` return type
  going `boolean` -> `void`, the `InteractionResult.SwingSource` `CLIENT`/`SERVER` ->
  `PREDICTED`/`SERVER_ONLY` rename together with the deletion of `ServerboundSwingPacket`, and the
  32 new concrete slab/stair blocks plus the filled-map colour component removals.
## [1.2.13] - 2026-08-01

### Changed
- **Every jar is now 1.2.13**, replacing the mixed 1.2.9 / 1.2.11 / 1.2.12 state across the matrix.

### Fixed
- **Claim ranges now match the loader gates.** Every pre-26 Forge and NeoForge jar declared an MC
  range whose oldest versions its own loader floor refused, so those versions could never load.
  Each range now starts at the first version the jar's loader actually admits, and the open-ended
  NeoForge dependency ranges are closed to the cell's own series.
- **pack.mcmeta on MC 1.21.9-1.21.11.** The Fabric and NeoForge jars for that span no longer ship a
  pack.mcmeta at all (both loaders generate correct metadata themselves); the Forge jars declare the
  exact data-pack format (1.21.10 -> 88, 1.21.11 -> 94). Removes the "couldn't load pack metadata"
  warning and the dropped resource pack.
- **AbstractArrow constructor era boundary** in the code generator was off by one version: the
  ItemStack parameter arrives at MC 1.20.3, not 1.20.2.
- **Forge and NeoForge jars reported their version as `0.0NONE`.** Those manifests ask the loader to
  read the version from the jar (`${file.jarVersion}`), but the jar never carried an
  `Implementation-Version` attribute, so the mod list and every log line showed `0.0NONE`. All 24
  loader jars now carry the real version.

### Added
- **Ten new build targets**: Forge 1.20.2 and 1.20.4; NeoForge 1.21, 1.21.2, 1.21.3, 1.21.4, 1.21.6,
  1.21.7, 1.21.9 and 1.21.10. Every one boots on a dedicated server.

## [1.2.12] - 2026-07-28

### Changed
- **Fabric 26.3 cell moved to MC 26.3-snapshot-6** (from snapshot-5): fabric-api
  `0.155.3+26.3` -> `0.156.1+26.3`, `pack_format` `93` -> `94`, exclusive window
  `[26.3-alpha.5, 26.3-alpha.6)` -> `[26.3-alpha.6, 26.3-alpha.7)`.

### Notes
- **No source change required.** The whole tree was scanned against every snapshot-6 breaking
  surface (worldgen noise overhaul, Entity invulnerability split, `startSleeping` void ->
  boolean, `SharedSuggestionProvider` filter parameter, `InputWithModifiers.getDigit()`
  removal, options-screen reshuffle, terrain multidraw path, block-entity loot helpers) with
  zero hits.

## [1.2.11] - 2026-07-27
### Changed
- NeoForge 26 cells rebuilt against the now-PUBLISHED NeoForge builds: 26.1 -> 26.1.2.87, 26.2 -> 26.2.0.35-beta (previously 26.1.0.15-beta / 26.2.0.1-beta - the 26.1 pin was the stalest in the matrix). Dependency ranges and pack_format unchanged.
- mavenLocal() removed from the NeoForge/26 cell. No source or behaviour change; server-boot smoketested on both cells.

## [1.2.10] - 2026-07-21
### Changed
- MC 26.3 Fabric build advanced from 26.3-snapshot-4 to 26.3-snapshot-5 (Fabric API 0.155.3+26.3, pack_format 93, dep 26.3-alpha.5). Loads and renders in-world on the snapshot's reworked GPU/shader pipeline with no source changes; verified on the headless client harness.

## [1.2.9] - 2026-07-08
Consolidation release. Unifies the entire 1.20 through 26.3 matrix onto one single-source
(Cog) tree and brings every loader and line to a single version. Adds Forge 1.21.10 and
Forge 1.21.11 (server-boot smoketested). Builds are `-Xlint:all` clean with correct
per-version pack.mcmeta. No gameplay change from the 1.2.x line - a maintenance and
consolidation revision bump.

## [1.2.8] - 2026-07-08
Minecraft 26.3-snapshot-3 Fabric port. No gameplay change.

## [1.2.6] - 2026-06-17
Minecraft 26.2 stable support (Fabric and NeoForge), server-only. Confirmed in-game on
NeoForge 26.2.

## [1.2] - 2026-06-04
Multi-loader release: Forge, NeoForge, and Quilt support added across every Minecraft family
alongside the existing Fabric builds. Server-side, no loader API dependency.

## [1.1] - 2026-06-03
Extended Minecraft coverage: the 1.21 family split into version-matched builds
(1.21.1 / 1.21.5 / 1.21.8 / 1.21.11), plus 1.20.x support (1.20-1.20.4 and 1.20.5-1.20.6).

## [1.0] - 2026-06-03
Initial release. Core Bedrock-style trident-killer mechanic on Minecraft 26.1.2 (Fabric):
piston-locked tridents damage mobs in their hitbox with full player kill credit, Looting and
player-only drops, offline loot with XP suppression, and anti-despawn / anti-sink behavior.
Clean-room implementation from the functional spec.

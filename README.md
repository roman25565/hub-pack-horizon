# Progress: Server Pack

A modpack for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust): the client mods of the
Progress server in one install. Pack id: `hub_pack`, version 2.3.1, for Horizon 26.4.1 (Nightly 2026-12-24, `ee172b7`,
or later) and launcher 0.2.125 or newer. The same set comes as the mod [`progress`](https://playhorizon.dev/mods/progress).

Every mod is its own project in the Horizon registry, with its own page, source and licence; the pack only pins
their versions and checksums. Nothing else is downloaded.

| Mod | Version | What it does | Source |
| --- | --- | --- | --- |
| [Progress: Login](https://playhorizon.dev/mods/hub_authme) `hub_authme` | 0.6.1 | the server's access check | [roman25565/authme-horizon](https://github.com/roman25565/authme-horizon) |
| [Progress: Keys](https://playhorizon.dev/mods/serverkeys) `serverkeys` | 0.14.7 | keys and screens for the server's mods | [roman25565/serverkeys-horizon](https://github.com/roman25565/serverkeys-horizon) |
| [Progress: Stack Sizes](https://playhorizon.dev/mods/stackoptimized) `stackoptimized` | 2.3.0 | every item to 64 (tools stay 1), as the server | [roman25565/stackoptimized-horizon](https://github.com/roman25565/stackoptimized-horizon) |
| [Progress: Building](https://playhorizon.dev/mods/hub_effortless) `hub_effortless` | 0.4.3 | build modes, opened by the server | [roman25565/hub-effortless-horizon](https://github.com/roman25565/hub-effortless-horizon) |
| [Horizonmatica+](https://playhorizon.dev/mods/horizonmatica_plus) `horizonmatica_plus` (from keksi2k's Horizonmatica) | 0.6.3 | schematics and the printer | [roman25565/horizonmatica-plus](https://github.com/roman25565/horizonmatica-plus) |
| [Progress: Printer Gate](https://playhorizon.dev/mods/perkgate_horizonmatica) `perkgate_horizonmatica` | 0.3.1 | Horizonmatica+ opens with a server perk | [roman25565/perkgate-horizonmatica-horizon](https://github.com/roman25565/perkgate-horizonmatica-horizon) |
| [Progress: Atlas](https://playhorizon.dev/mods/hub_atlas) `hub_atlas` | 0.4.1-hub.5 | minimap and world map (surface only; other players only on the world map) | [roman25565/hub-atlas-horizon](https://github.com/roman25565/hub-atlas-horizon) |
| [FPS Profiler](https://playhorizon.dev/mods/fpsprof) `fpsprof` | 0.3.0 | `/fps`; once a minute tells the server the FPS, long frames, ping and blocks it put back (off: `/fps report off`) | see its registry page |
| [Create](https://playhorizon.dev/mods/create_rs) `create_rs` (leanwrldd) | 0.1.10 | Create | see its registry page |

**Overrides:** only `horizon-mods/.horizon-mod-data/horizonmatica_plus/tool` = `false` (Horizonmatica+'s selection
stick is off, as on the server).

Version 1.0.0 ("Hub Server Pack") is the 26.3 set for Nightly 2026-12-06 (`11cd443`).

Native mods run unsandboxed, with your account's permissions; each one's source is linked above.

## Layout

- `pack/horizon-modpack.toml` and `pack/overrides/`: the pack's contents. Zipped as they are, they make
  `hub_pack-<version>.hpack`, the file in the release.

## Licence

MIT (the pack's own files). Each mod keeps its own licence.

# Hub Server Pack

A modpack for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.3 in Rust): the client mods for the Hub
server in one install. Pack id: `hub_pack`, version 1.0.0, for Horizon Nightly 2026-12-06 (`11cd443`).

Every mod is its own project in the Horizon registry, with its own page, source and licence; the pack only pins
their versions and checksums. Nothing else is downloaded.

| Mod | Version | What it does | Source |
| --- | --- | --- | --- |
| [AuthMe (device + key)](https://playhorizon.dev/mods/hub_authme) `hub_authme` | 0.6.0 | the server's access check | [roman25565/authme-horizon](https://github.com/roman25565/authme-horizon) |
| [Server Keys](https://playhorizon.dev/mods/serverkeys) `serverkeys` | 0.14.5 | keys and screens for the server's mods | [roman25565/serverkeys-horizon](https://github.com/roman25565/serverkeys-horizon) |
| [Stack Optimized](https://playhorizon.dev/mods/stackoptimized) `stackoptimized` | 2.2.0 | the server's stack sizes | [roman25565/stackoptimized-horizon](https://github.com/roman25565/stackoptimized-horizon) |
| [Effortless Building (Hub)](https://playhorizon.dev/mods/hub_effortless) `hub_effortless` | 0.4.1 | build modes, opened by the server | [roman25565/hub-effortless-horizon](https://github.com/roman25565/hub-effortless-horizon) |
| [Horizonmatica](https://playhorizon.dev/mods/horizonmatica) `horizonmatica` (keksi2k) | 0.5.5 | schematics | [keksi2k/horizonmatica](https://github.com/keksi2k/horizonmatica) |
| [Perk Gate: Horizonmatica printer](https://playhorizon.dev/mods/perkgate_horizonmatica) `perkgate_horizonmatica` | 0.2.1 | the printer opens with a server perk | [roman25565/perkgate-horizonmatica-horizon](https://github.com/roman25565/perkgate-horizonmatica-horizon) |
| [Hub Atlas](https://playhorizon.dev/mods/hub_atlas) `hub_atlas` | 0.4.1-hub.3 | minimap and world map (surface only) | [roman25565/hub-atlas-horizon](https://github.com/roman25565/hub-atlas-horizon) |
| [Create](https://playhorizon.dev/mods/create_rs) `create_rs` (leanwrldd) | 0.1.7 | Create | see its registry page |

**Overrides:** only `horizon-mods/.horizon-mod-data/horizonmatica/tool` = `false` (Horizonmatica's selection stick
is off, as on the server).

Native mods run unsandboxed, with your account's permissions; each one's source is linked above.

## Layout

- `pack/horizon-modpack.toml` and `pack/overrides/`: the pack's contents. Zipped as they are, they make
  `hub_pack-<version>.hpack`, the file in the release.

## Licence

MIT (the pack's own files). Each mod keeps its own licence.

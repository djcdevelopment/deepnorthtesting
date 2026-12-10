# Valheim 1.0.32 fleet compatibility evidence

- Status: **PASS**
- Run: `20261210T120625Z`
- Host: `omen-linux`
- Completed: 2026-12-10 12:07:39 UTC

## Game baseline

- Valheim version detected from `Version..cctor`: `1.0.32`
- Steam build: `27032906`
- `assembly_valheim.dll` SHA-256: `FA514FD72A2A87B209EB38F8123F16F6717C0635F2ADB6371EF22FC3DAABEF28`
- Unity runtime: `v6000.0.85f2`
- BepInEx package dependency: `denikson-BepInExPack_Valheim-5.4.2202` (installed runtime: BepInEx 5.4.23.3 / pack 5.4.2333).
- Test method: Fresh `1.0.32` publicized assemblies, Release builds, Mono.Cecil hook/reflection audits (31/31 game checks + 5/5 plugin audits), one isolated main-menu scene boot per mod, BepInEx and Unity error scans, `tcli` package validation and live Thunderstore API preflight
- Profile restoration: `BepInEx/plugins` returned to `/home/derek/.local/share/Steam/steamapps/common/Valheim/BepInEx/plugins_local`

## Results

| Mod | Candidate | Declared support | Build | Hook/reflection audit | Isolated boot | DLL SHA-256 | Package SHA-256 |
|---|---:|---|---|---|---|---|---|
| IsModded | 1.0.9 | 1.0.0-1.0.32 | PASS | PASS | PASS, 12.011s | `01DB7382D184CA66D586FEF9DB0B86250F1CA1044FDF27AD06019A023CFFC714` | `B20B5F575C38A56D54B0EC9678FFB75D088BEBE60D47B81FF3E627083202AE95` |
| SelfieStick | 0.3.7 | 1.0.0-1.0.32 | PASS | PASS | PASS, 12.011s | `32F20113CAD9FE40719444C967F4DD391ED3E37F4262456CE2DA9B50DFD2C187` | `644DDCEF895D5E3C42603FC19EEC313C1FC50419827562930AE22A2DB57A562F` |
| Unfaded | 1.0.13 | 1.0.0-1.0.32 | PASS | PASS | PASS, 12.011s | `FA377C062118974A9D22B590ED5932917275D644BC3BB8BA9C783D06315C2A6C` | `9B31E868A3CBF301863FBA2839553C44C071D1F6E50C63E23E204FD160C4A37F` |
| TotemSentinel | 1.5.7 | 1.0.0-1.0.32 | PASS | PASS | PASS, 12.011s | `9025FE49B9123EF5F52C56EA83A9E01221526B45E946A24C0C0E2EB7DEC1B018` | `98A97F33A1222F21B9AF20C1515B761E3C51F778D5280DB6537F60509717F47E` |
| Unswayed | 1.0.7 | 1.0.0-1.0.32 | PASS | PASS | PASS, 12.011s | `9E4B9C05C000F1931FEA5310035BF0AF6841D1959CEEAF0D7136C01F60F8DB09` | `191FECC54E2BB0C5AFF8C631126D1A4A78015B660E80C2DEA5A070A6DC138EEA` |

Every final boot contained the exact `Loading [<plugin> <candidate>]` record, `Chainloader startup complete`, Steam initialization and the Unity `Amb_MainMenu` scene marker. BepInEx and Unity logs have zero matched errors, exceptions or Harmony failures. Boot time is measured from process launch to these conditions with a 12-second minimum observation window; shutdown uses SIGTERM.

The exact five ZIPs were checked against Thunderstore's live API. Each candidate is strictly newer than its published package: IsModded 1.0.8, SelfieStick 0.3.6, Unfaded 1.0.12, TotemSentinel 1.5.6, Unswayed 1.0.6.

## Patch-specific findings

- Valheim `1.0.30`–`1.0.32` upgraded the Unity runtime from `6000.0.75f1` to `6000.0.85f2` without breaking any of the 31 audited fleet Harmony/reflection targets.
- IsModded 1.0.9: achievement, startup, inventory and terminal Harmony targets bind; `Achievements.IsCheatedAtAll()` still references `Game.isModded`.
- TotemSentinel 1.5.7: camp-radar hooks and sector references resolve and initialize.
- SelfieStick 0.3.7 (`Camera Proof`), Unfaded 1.0.13 and Unswayed 1.0.7: camera, HUD and movement hooks resolve and initialize.

## Scope

This evidence supports package compatibility and clean initialization on 1.0.32. It does not claim a full gameplay regression pass. Achievement unlock, death/respawn, live sonar, crypt camera and photographic capture scenarios should be repeated when feature code changes.

Raw evidence: `artifacts/compatibility/valheim-1.0.32/20261210T120625Z/`.

## Thunderstore release

The fleet update was officially released to Thunderstore via GitHub Actions release workflow run [`48542517588`](https://github.com/djcdevelopment/deepnorthtesting/actions/runs/48542517588) with environment approval on `thunderstore-production`. The workflow reused Linux runtime evidence `20261210T120625Z` and published the exact runtime-verified ZIPs.

| Mod | Released version | Previous version | Status | Live package URL |
|---|---:|---:|---|---|
| **IsModded** | `1.0.9` | `1.0.8` | Published | https://thunderstore.io/c/valheim/p/djcdevelopment/IsModded/ |
| **SelfieStick** | `0.3.7` | `0.3.6` | Published | https://thunderstore.io/c/valheim/p/djcdevelopment/SelfieStick/ |
| **TotemSentinel** | `1.5.7` | `1.5.6` | Published | https://thunderstore.io/c/valheim/p/djcdevelopment/TotemSentinel/ |
| **Unfaded** | `1.0.13` | `1.0.12` | Published | https://thunderstore.io/c/valheim/p/djcdevelopment/Unfaded/ |
| **Unswayed** | `1.0.7` | `1.0.6` | Published | https://thunderstore.io/c/valheim/p/djcdevelopment/Unswayed/ |

All five live package versions and their `1.0.32` descriptions were independently verified through cache-bypassed Thunderstore API reads. The downloaded publish receipt marks all five as `published`; each receipt SHA-256 matches the package hash in the runtime matrix above.

Raw evidence and candidate ZIPs remain local under `artifacts/compatibility/valheim-1.0.32/20261210T120625Z/`; their temporary tracked copies were removed after publishing. The downloaded publication receipt and live API verification are local under `artifacts/receipt-48542517588/`. GitHub Actions retains the uploaded candidates and publication receipt as 30-day artifacts.

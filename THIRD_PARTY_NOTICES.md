# Third-Party Notices

This repository is an **unofficial Marrow port** of **Mouse Tweaks**, written in
clean-room Blood for standalone vanilla Minecraft `26.4.1`. It is not made by,
endorsed by, or affiliated with the upstream authors or Mojang Studios.

## Upstream Project

- **Name:** Mouse Tweaks
- **Repository:** https://github.com/YaLTeR/MouseTweaks
- **Branch:** `master`
- **Upstream version:** `2.32` (targeting Minecraft `26.4`)
- **Pinned commit SHA:** `55cdcbac550aaf1894698a4709205739cc870c94` (2026-12-10)
- **License:** `BSD-3-Clause` (verbatim copy in `LICENSE-UPSTREAM`)
- **License blob SHA:** `a5eadb903ea2df9fd5f10ba198d65f8e9bc49e23`
- **Author:** Ivan Molodetskikh (YaLTeR)
- **Upstream contributors (from `fabric.mod.json` and `gradle.properties`):**
  mezz, juliand665, panoskj, FabiClawZ, ErrorMikey, livInFear, Abelpro678

## License & Asset Audit

A full recursive scan of the pinned upstream tree found:

- One root `LICENSE` file (`BSD-3-Clause`, `Copyright (c) 2023, Ivan Molodetskikh`).
- Matching `BSD-3-Clause` declarations in `src/main/resources/fabric.mod.json`,
  `src/main/resources/META-INF/neoforge.mods.toml`, and
  `src/main/resources/META-INF/mods.toml`.
- Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*` files.
- Zero `assets/` files, zero sound files, zero fonts, and zero translation JSON
  files in upstream (upstream `ConfigScreen.java` uses literal English strings;
  `assets/mousetweaks/lang/en_us.json` in this repository is newly authored
  under `BSD-3-Clause` using those labels).
- No upstream build scripts, Gradle wrapper binaries, or Java sources were
  executed or copied into this repository.

## Exclusions

- `src/main/resources/mousetweaks_logo.png` (blob SHA
  `f44215f045b2937a4bc05b10e071011c7a37f78e`, 42,971 bytes): **excluded**.
  Visual inspection showed it is a cropped screenshot of a vanilla Minecraft
  inventory slot, cobblestone block, and pointer cursor. This repository does
  not bundle Mojang-derived GUI or block art; all UI is drawn with Marrow's
  native `kit_vanilla` 9-slice bevels, and `assets/mousetweaks/icon.png` is
  original clean-room 64x64 pixel art authored under `BSD-3-Clause`.
- `gradle/wrapper/gradle-wrapper.jar`, `gradlew`, `gradlew.bat`, and all
  loader-specific build/integration files (`fabric/`, `neoforge/`, `forge/`,
  `fabric-compat-test/`, `mousetweaks.mixins.json`): **excluded** (Marrow is
  standalone and compiles Blood directly).

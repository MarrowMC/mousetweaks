# Changelog

All notable changes to this unofficial Marrow port of Mouse Tweaks are recorded here.

## Unreleased

### Highlights

- Initial clean-room Blood port of Mouse Tweaks `2.32` for standalone Minecraft `26.4.1` (untagged pending Marrow core container-screen SDK primitives `GAP-1..GAP-6` in `PARITY.md`).

### Engine and Configuration

#### Improvements

- Added the zero-allocation, step-driven `TweakEngine` covering `RMBTweak`, `LMBTweakWithItem`, `LMBTweakWithoutItem`, `WheelTweak`, all 4 scroll directions, both search orders, both scaling modes, fractional scroll accumulation, crafting output batches, bundles, furnace smelting preservation, and special/creative/ignored slots.
- Added all 8 upstream configuration options persisted to `config/mousetweaks.bcfg`, plus a fail-closed upstream `MouseTweaks.cfg` properties parser and formatter.
- Added the native Minecraft-styled `Mouse Tweaks Options` screen (`kit_vanilla`), `assets/mousetweaks/lang/en_us.json` (28 keys), and the client-side `/mousetweaks` command.

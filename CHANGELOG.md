# Changelog

All notable changes to this unofficial Marrow port of Mouse Tweaks are recorded here.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Integration**: Open the Mouse Tweaks options screen straight from Mod Menu's Configure button on both the Title Screen and the Pause Menu, and return cleanly to Mod Menu when you click Done or press Escape. ([#2](https://github.com/MarrowMC/mousetweaks/pull/2))
- **Mod Catalog Metadata and Icon**: Mouse Tweaks now displays a clean-room 64x64 pixel-art icon, description, author and contributor credits, and project links in Mod Menu. ([#2](https://github.com/MarrowMC/mousetweaks/pull/2))
- **Command Tab-Completion**: Added declarative client command registration for `/mousetweaks` and its `config`, `options`, `reload`, `reset`, `status`, and `help` subcommands. ([#2](https://github.com/MarrowMC/mousetweaks/pull/2))

### Config & UI

#### Improvements

- Added `on_screen_lifecycle` (`.ScreenLifecycle`) handling `SCREEN_EVENT_OPEN_CONFIG` via `Ui.open_local_screen_ex` with `SCREEN_FLAG_ALLOW_OVER_MENU` and `SCREEN_FLAG_MENU_BG` (plus `SCREEN_FLAG_PAUSE` when in a world), and `SCREEN_EVENT_CLOSE` cleanup. ([#2](https://github.com/MarrowMC/mousetweaks/pull/2))
- Added `MCAT` manifest metadata (`has_config_screen: true`, `description`, `icon`, `repo`, `homepage`, `issues`, `authors`, `contributors`, `links`, `namespaces`), a clean-room 64x64 `assets/mousetweaks/icon.png`, and bumped `sdk` to `^0.3.8`. ([#2](https://github.com/MarrowMC/mousetweaks/pull/2))
- Declared the client-side `mousetweaks` command tree in `marrow.blood` (`commands:`) for `config`, `options`, `reload`, `reset`, `status`, and `help`. ([#2](https://github.com/MarrowMC/mousetweaks/pull/2))

**Full Changelog**: https://github.com/MarrowMC/mousetweaks/compare/v0.0.1...v0.0.2
## 2026-12-25 v0.0.1

### Highlights

- **Multi-Pass RMB Drag**: Hold right-click and drag across container or crafting slots to place one item per pass, including a second or third item when you drag back over a slot you already visited. Single right-clicks stay handled by vanilla. ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))
- **LMB Gather and Shift+LMB Sweep**: Pick up a stack and drag with left-click to gather matching items (or hold Shift to move them), while keeping named, enchanted, and other component-distinct stacks separate. Hold Shift and drag with an empty cursor to sweep entire rows into or out of chests, double chests, and `MarrowScreen` mod GUIs. ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))
- **Scroll-Wheel Push and Pull**: Scroll over any slot to move items between inventories with all four scroll direction modes, `First to Last` / `Last to First` search order, `Proportional` / `Always One` scaling, fractional scroll accumulation, crafting batch output, furnace smelting preservation, and Minecraft `26.4.1` bundle safety. ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))
- **Native Options Screen and `/mousetweaks` Command**: Run `/mousetweaks` in chat to toggle all eight upstream options live in a pixel-snapped Minecraft-styled options screen, persisted automatically to `config/mousetweaks.bcfg`. ([`1bb0f48`](https://github.com/MarrowMC/mousetweaks/commit/1bb0f4854da709edaca6a3f44bc9887bb214b15d))

### Container Gestures & Interop

#### Improvements

- Added the clean-room, zero-allocation `TweakEngine` for upstream Mouse Tweaks `2.32` parity across `RMBTweak`, `LMBTweakWithItem`, `LMBTweakWithoutItem`, and `WheelTweak`, with guards for `count == 1` cursor exhaustion, `max_stack`, slot caps, `mayPlace`, `mayPickup`, non-finite/extreme scroll deltas, and `Escape` mid-drag. ([`1bb0f48`](https://github.com/MarrowMC/mousetweaks/commit/1bb0f4854da709edaca6a3f44bc9887bb214b15d))
- Wired live `on_screen_mouse` (`.ScreenMouse`) to `Input.screen_mouse_event`, `Ui.menu_screen_info`, `Ui.menu_slot_meta`, collision-free component `eq_id`, `MenuWrite.menu_click`, `MenuWrite.menu_cancel_quick_craft`, and `MenuWrite.menu_request_continue` (requires Marrow `v0.3.7+` / `8dd052c4`+, `SDK_SCHEMA_HASH = 0x5FFF3E4893EE68DA`). ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))
- Added post-vanilla scroll handling (`SCREEN_MOUSE_SCROLL_POST`) so Creative item-grid scrolling and vanilla `BundleMouseActions` keep priority, plus `26.4.1` bundle-safe pickup, swap, and deposit clicks. ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))
- Added support for crafting, furnace, merchant, and workstation result slots (`Slot.Section.RESULT`), crafter preview slots, armor/offhand slots, and Creative inventory tabs, search, and the Destroy Item slot. ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))
- Added `MarrowScreen` (`Ui.slot_ex`) interoperability with frame-stepped `on_hud_2d` continuation, press-time RMB handling (no double-place on the starting slot), and `MENU_SCREEN_FLAG_DISABLE_TWEAKS` / `MENU_SCREEN_FLAG_DISABLE_WHEEL` / `SLOT_FLAG_IGNORED` opt-outs. ([#1](https://github.com/MarrowMC/mousetweaks/pull/1))

### Config & UI

#### Improvements

- Added all eight upstream options (`RMBTweak`, `LMBTweakWithItem`, `LMBTweakWithoutItem`, `WheelTweak`, `WheelSearchOrder`, `WheelScrollDirection`, `ScrollItemScaling`, `Debug`) persisted to `config/mousetweaks.bcfg`, plus a fail-closed `MouseTweaks.cfg` properties codec and automatic reload on screen open and `ConfigReload`. ([`1bb0f48`](https://github.com/MarrowMC/mousetweaks/commit/1bb0f4854da709edaca6a3f44bc9887bb214b15d))
- Added the native `kit_vanilla` `Mouse Tweaks Options` screen with wrapped two-line hover tooltips, HUD exclusion bounds, `assets/mousetweaks/lang/en_us.json` (28 keys), and client-side `/mousetweaks [config|options|reload|reset|status|help]`. ([`1bb0f48`](https://github.com/MarrowMC/mousetweaks/commit/1bb0f4854da709edaca6a3f44bc9887bb214b15d))

**Note:** Unofficial Marrow port of [YaLTeR/MouseTweaks](https://github.com/YaLTeR/MouseTweaks) `2.32` (`BSD-3-Clause`), not made by, endorsed by, or affiliated with the upstream authors. Original mod by Ivan Molodetskikh (YaLTeR) and upstream contributors (see `THIRD_PARTY_NOTICES.md`).

**Full Changelog**: https://github.com/MarrowMC/mousetweaks/commits/v0.0.1

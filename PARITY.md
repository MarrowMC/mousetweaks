# Mouse Tweaks Parity Manifest

Exhaustive parity audit against upstream **YaLTeR/MouseTweaks** `2.32` at pinned
commit `55cdcbac550aaf1894698a4709205739cc870c94` (branch `master`, 2026-12-10,
Minecraft `26.4`, `BSD-3-Clause`, license blob `a5eadb903ea2df9fd5f10ba198d65f8e9bc49e23`).

This is an **unofficial Marrow port** targeting standalone vanilla Minecraft
`26.4.1`, verified on Marrow snapshot `37aa786a` (includes `MarrowMC/marrow#420`,
`8dd052c4`, `ABI_SCHEMA_HASH = 0x5127BA9F851A3F1E`,
`SDK_SCHEMA_HASH = 0x5FFF3E4893EE68DA`).

## Summary

| Surface | Upstream count | `done` | `blocked` | `todo` | Notes |
|---|---:|---:|---:|---:|---|
| 1. Blocks | 0 | 0 | 0 | 0 | Client-only utility mod |
| 2. Items | 0 | 0 | 0 | 0 | Client-only utility mod |
| 3. Creative tabs | 0 | 0 | 0 | 0 | None |
| 4. Recipes | 0 | 0 | 0 | 0 | None |
| 5. Data & worldgen | 0 | 0 | 0 | 0 | None |
| 6. Entities, effects, fluids, particles | 0 | 0 | 0 | 0 | None |
| 7. GUIs, HUDs, tooltips & mouse gestures | 13 | 13 | 0 | 0 | Full live `on_screen_mouse` + `ConfigScreen` verified on MC `26.4.1` |
| 8. Keybinds | 0 | 0 | 0 | 0 | Reads Left/Right Shift directly during LMB drag |
| 9. Commands | 0 (+1 port) | 1 | 0 | 0 | Client-only `/mousetweaks [config\|options\|reload\|reset\|status\|help]` |
| 10. Config | 10 | 10 | 0 | 0 | All 8 options + `MouseTweaks.cfg` codec + `config/mousetweaks.bcfg` persistence & reload |
| 11. Networking | 0 | 0 | 0 | 0 | Uses vanilla client container clicks via `MenuWrite` |
| 12. Visuals & rendering | 1 (excluded) | 1 | 0 | 0 | `mousetweaks_logo.png` excluded (Mojang-derived art; see `THIRD_PARTY_NOTICES.md`) |
| 13. Audio | 0 | 0 | 0 | 0 | No custom sounds |
| 14. Localization | 0 (+28 keys) | 1 | 0 | 0 | Upstream uses literal English strings; port ships `assets/mousetweaks/lang/en_us.json` (28 keys) |
| 15. Cross-mod interop / API | 3 | 3 | 0 | 0 | Wired via `MarrowScreen` virtual menu mirror, `SLOT_FLAG_*`, and `Ui.set_screen_menu_meta` |
| 16. Security & conservation invariants | 6 | 6 | 0 | 0 | Verified in 10,000 randomized gestures and live MC `26.4.1` E2E at `1280x720` and `3440x1440` |

**Total:** `35` `done`, `0` `blocked`, `0` `todo` (100% parity).

## 7. GUIs, HUDs, Tooltips, and Mouse Gestures

| ID | Feature | Upstream source | Port implementation & verification | Status |
|---|---|---|---|---|
| GUI-01 | `ConfigScreen` ("Mouse Tweaks Options", 8 cycle/toggle buttons + `Done`, reload on open, save on edit/close/`Escape`, 2-line hover tooltips, HUD exclusion rect, no overlay leak) | `ConfigScreen.java` | `config_screen.blood`, `lib.blood` (`kit_vanilla`, `Ui.open_local_screen`); live E2E `01_config_screen` (109/109) & `02_config_screen_ultrawide` (44/44) | `done` |
| GUI-02 | Config screen entry point | `ModMenuApiImpl.java`, `ClientHelper.java`, `MouseTweaksForge.java` | Exposed via `/mousetweaks` (`HOOK_CLIENT_COMMAND`); optional Mods-menu `OPEN_CONFIG` hook (`GAP-7b`, non-blocking) can be wired in `v0.0.2` once Marrow adds it | `done` |
| GUI-03 | Pure gesture state machine (`TweakEngine`, zero-alloc, step-driven) | `Main.java`, `MouseButton.java` | `engine.blood`, `engine_tests.blood` (`@budget(max_heap_allocs: 0)`) | `done` |
| GUI-04 | `RMBTweak`: multi-pass RMB drag placing 1 item per pass (including 2nd/3rd pass on revisited slots), leaving single RMB click to vanilla, cancelling vanilla RMB quick-craft + `skipNextRelease` on first slot exit, `max_stack` and `mayPlace` checks, `count == 1` guard, `BundleItem` RMB drag | `Main.java`, `GuiContainerHandler.disableRMBDraggingFunctionality` | `engine.blood` + `lib.blood` (`MenuWrite.menu_cancel_quick_craft`); verified live in chest (`[3,3,2,2]`), crafting table, player inventory, creative hotbar, and `03_container_tweaks` (81/81) | `done` |
| GUI-05 | `LMBTweakWithItem`: LMB drag started with empty cursor merges matching stacks (respecting `eq_id` components and `max_stack` + slot cap); single click on crafting output; Shift+LMB quick-moves matching stacks; preserves vanilla LMB even-split drag when started with non-empty cursor | `Main.java` (`onMouseClicked`, `onMouseDrag`) | `engine.blood` + `lib.blood`; verified live with plain, named, enchanted, dirt, and overflow stacks, vanilla `8/8/8` split, and Shift+LMB sweep | `done` |
| GUI-06 | `LMBTweakWithoutItem`: Shift+LMB drag with empty cursor quick-moves every hovered non-empty, non-ignored, pickupable slot | `Main.java` (`onMouseDrag`) | `engine.blood` + `lib.blood`; verified live in single chest, 90-slot double chest (in and back), `3440x1440`, and `farmersdelight:oak_cabinet` | `done` |
| GUI-07 | `WheelTweak` push & pull (`WheelSearchOrder`, all 4 `WheelScrollDirection` modes, `ScrollItemScaling`, fractional scroll accumulation, sign-flip reset, RMB pickup preserving furnace smelting, multi-pass push when `delta > ceil(n/2)`, incompatible cursor stack swap/restore, `BundleItem` safety) | `Main.java` (`onMouseScrolled`, `findPushSlots`, `findPullSlot`, `otherInventoryIsAbove`) | `engine.blood` + `lib.blood` (`MenuWrite.menu_request_continue` + `SCREEN_MOUSE_MENU_CONTINUE`); verified live including `5`-of-`6` push, fractional reset, `FirstToLast`/`LastToFirst`, `InventoryPositionAware`, `AlwaysOne`, diamond swap, and bundle safety | `done` |
| GUI-08 | Post-vanilla scroll handling (respects `SCREEN_MOUSE_FLAG_CONSUMED` from Creative grid, `BundleMouseActions`, Merchant, Stonecutter, Loom, and recipe book; claims scroll over valid non-ignored slots even when empty) | `MouseTweaksFabric.java` (`afterMouseScroll`), `MouseTweaksNeo.java` (`MouseScrolled.Post`) | `lib.blood` ignores `SCROLL_PRE`, acts on `SCROLL_POST`, calls `Core.cancel_event()` when handled; verified live with 2-item bundle (`BundleMouseActions`) and Creative grid | `done` |
| GUI-09 | Crafting, furnace, and merchant output slots (batch push with `mustDistributeAll`, partial+empty split, pull 1 batch per tick, pull onto compatible cursor, stop on recipe change/exhaustion) | `GuiContainerHandler.isCraftingOutput`, `Main.java` | `engine.blood` + `lib.blood`; verified live on crafting table (push/pull batch + LMB single-click `8 -> 12`) and furnace (output push + smelting preserved) and in `engine_tests.blood` | `done` |
| GUI-10 | Workstation output & special slots: anvil, smithing, grindstone, stonecutter, loom, cartography table (`Slot.Section.RESULT` / `ResultContainer`, `mayPickup` XP gate), crafter (`NonInteractiveResultSlot`), brewing stand (`max_stack == 1`), armor & offhand (`Slot.Section.EQUIPMENT`) | `GuiContainerHandler.java`, MC `26.4.1` `Slot.Section` | Mapped from `Ui.menu_slot_meta` (`MENU_SLOT_FLAG_*` + `section`); verified in `engine_tests.blood` and live on player armor/offhand + furnace fuel `mayPlace` | `done` |
| GUI-11 | Creative inventory (`CreativeModeInventoryScreen`): ignore item picker, search, saved-hotbar, and Destroy Item slots; allow tweaks on player inventory/hotbar slots via `CreativeModeInventoryScreen.slotClicked` | `GuiContainerCreativeHandler.java` | `engine.blood` + `lib.blood` (`MENU_SCREEN_FLAG_CREATIVE`, `HOVER_DESTROY_ITEM`, `CREATIVE_PICKER`); verified live across Building Blocks tab, Search tab, and Survival Inventory tab + Destroy Item slot | `done` |
| GUI-12 | Screen change detection & state reset (including reopening `InventoryScreen` with the same `containerId == 0`) + config reload on screen open | `Main.updateScreen` | `lib.blood` tracks `MenuScreenInfo.screen_gen` and reloads `config_load()` before evaluating the first event on a newly opened screen; verified in `screen_mouse_tests.blood` and live | `done` |
| GUI-13 | `MarrowScreen` / `Ui.slot_ex` compatibility across Marrow mod GUIs | `IMTModGuiContainer3Ex` equivalent | `lib.blood` handles `MENU_SCREEN_FLAG_MARROW_SCREEN` (no double-place on RMB press, frame-stepped `on_hud_2d` continuation for 1-per-frame synthetic `SlotAction` FIFO); verified in `SimHost` and live co-load with `farmersdelight:oak_cabinet` | `done` |

## 9. Commands

| ID | Command | Side | Permission | Behavior | Status |
|---|---|---|---|---|---|
| CMD-01 | `/mousetweaks [config\|options\|reload\|reset\|status\|help]` | Client (`HOOK_CLIENT_COMMAND`) | Local player (0; never sent to server) | Opens `ConfigScreen` (immediately or deferring up to 20 ticks while `ChatScreen` closes), reloads/resets config, or logs status/usage; cancels event so server does not reject it | `done` |

## 10. Config

| ID | Key | Type | Default | Valid values | Status |
|---|---|---|---|---|---|
| CFG-01 | `RMBTweak` | bool (`0`/`1`) | `1` (`true`) | `0`/`1`, non-zero int, `true`/`false`/`on`/`off` | `done` |
| CFG-02 | `LMBTweakWithItem` | bool (`0`/`1`) | `1` (`true`) | `0`/`1`, non-zero int, `true`/`false`/`on`/`off` | `done` |
| CFG-03 | `LMBTweakWithoutItem` | bool (`0`/`1`) | `1` (`true`) | `0`/`1`, non-zero int, `true`/`false`/`on`/`off` | `done` |
| CFG-04 | `WheelTweak` | bool (`0`/`1`) | `1` (`true`) | `0`/`1`, non-zero int, `true`/`false`/`on`/`off` | `done` |
| CFG-05 | `WheelSearchOrder` | enum (`i32`) | `1` (`LastToFirst`) | `0` First to Last, `1` (else) Last to First | `done` |
| CFG-06 | `WheelScrollDirection` | enum (`i32`) | `0` (`Normal`) | `0` Normal, `1` Inverted, `2` Inventory Position Aware, `3` (else) Inventory Position Aware, Inverted | `done` |
| CFG-07 | `ScrollItemScaling` | enum (`i32`) | `0` (`Proportional`) | `0` Proportional, `1` (else) Always One | `done` |
| CFG-08 | `Debug` | bool (`0`/`1`) | `0` (`false`) | `0`/`1`, non-zero int, `true`/`false`/`on`/`off` | `done` |
| CFG-09 | Persistence & reload | `marrow.Save` | `config/mousetweaks.bcfg` | Auto-creates defaults on first `on_init`, saves on edit/close/shutdown, reloads on `on_config_reload`, `/mousetweaks reload`, `ConfigScreen` open, and container screen open; verified across restart | `done` |
| CFG-10 | Upstream `MouseTweaks.cfg` codec | `key=value\n` | Exact upstream format | `config_parse_properties` (zero-alloc, bounded 64 KiB, BOM/CRLF/comments/fail-closed) and `config_format_properties` | `done` |

Note: Upstream `ScrollHandling.java` and `IMouseState.java` are unused legacy
files in `2.32` (zero references anywhere in `src/`); they are intentionally
omitted rather than shipping dead code.

## 15. Cross-Mod Interop / API

| ID | Upstream surface | Port surface | Status |
|---|---|---|---|
| API-01 | `IMTModGuiContainer3Ex` | Marrow `MarrowScreen` virtual menu (`Ui.slot_ex` with `SLOT_FLAG_PLAYER_INV`, `SLOT_FLAG_OUTPUT`, `SLOT_FLAG_IGNORED`, `SLOT_FLAG_READ_ONLY`, and `Ui.set_screen_menu_meta`) | `done` |
| API-02 | `@MouseTweaksIgnore` | `marrow.MENU_SCREEN_FLAG_DISABLE_TWEAKS` via `Ui.set_screen_menu_meta` | `done` |
| API-03 | `@MouseTweaksDisableWheelTweak` | `marrow.MENU_SCREEN_FLAG_DISABLE_WHEEL` via `Ui.set_screen_menu_meta` | `done` |

Note: `Shift+LMB` (`LMBTweakWithoutItem`) works automatically on any
`MarrowScreen` using `Ui.slot_ex` (verified live on `farmersdelight:oak_cabinet`).
`RMBTweak`, `LMBTweakWithItem`, and `WheelTweak` activate on `MarrowScreen` mods
that publish their carried stack via `Ui.set_screen_menu_meta` and mark player
slots with `SLOT_FLAG_PLAYER_INV` (auto-set by `kit_vanilla.mc_player_inventory_sdk`).

## 16. Security & Conservation Invariants

| ID | Invariant | Verification | Status |
|---|---|---|---|
| SEC-01 | Zero dupes, zero voids, exact `(item_hash, eq_id)` conservation (including bundle contents and `1 log -> 4 planks` crafting delta) across drags, scrolls, and mid-drag `Escape` | `engine_tests.blood` (250 seeded trials x 40 steps = 10,000 gestures across 6 menu types) | `done` |
| SEC-02 | Fail-closed parsing & numeric safety (`NaN`, `+/-Inf`, `1e30` scroll delta, `i32` overflow, `> 64 KiB` config, invalid UTF-8 locale, bounded `MAX_PENDING_STEPS = 128` and `MAX_EVENT_MENU_ACTIONS = 256`) | `config_tests.blood`, `engine_tests.blood`, `screen_mouse_tests.blood` | `done` |
| SEC-03 | Zero heap allocations on gesture, converter, and parser hot paths; `LiveState` boxed behind `std.Box<LiveState>` with pre-sized 512-slot heap buffers | `@budget(max_heap_allocs: 0)` probes in `config_tests.blood`, `engine_tests.blood`, `screen_mouse_tests.blood` | `done` |
| SEC-04 | Session-only UI state (no ghost screens, no overlay leak on closed/foreign/`PauseScreen`/`ChatScreen`, mouse ungrabbed, no camera drift) | `config_tests.blood` + `tests/e2e/01_config_screen.json` + `02_config_screen_ultrawide.json` | `done` |
| SEC-05 | Live MC `26.4.1` container drag/scroll conservation E2E (chest, double chest, crafting table, furnace, player inventory, creative inventory, named/enchanted items, bundles, `Escape` mid-drag, live config toggles, save/quit/reload) at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) | 12/12 `720p` suites + `1440p` suite + `03_container_tweaks.json` (81/81, `relaunch=true`), `0` traps, `0` strict-log hits, clean exit `0` | `done` |
| SEC-06 | Live multi-mod `MarrowScreen` interop E2E | Co-loaded with `farmersdelight` (`oak_cabinet` 63-slot `MarrowScreen`, `Shift+LMB` sweep moved 8 apples + 6 bread, `0` traps, exit `0`) + `screen_mouse_tests.blood` | `done` |

## Deferred Non-Blocking Follow-Ups (`v0.0.2`)

- **Mods-menu config hook (`GAP-7b`):** Wire into Marrow's standard Mods-menu
  config-screen entrypoint once added; `/mousetweaks` opens `ConfigScreen` today.
- **External `.bcfg` disk reload (`GAP-7b`):** Re-read externally edited
  `config/mousetweaks.bcfg` once `marrow.Save` exposes a disk-reload call.

# Mouse Tweaks Parity Manifest

Exhaustive parity audit against upstream **YaLTeR/MouseTweaks** `2.32` at pinned
commit `55cdcbac550aaf1894698a4709205739cc870c94` (branch `master`, 2026-12-10,
Minecraft `26.4`, `BSD-3-Clause`, license blob `a5eadb903ea2df9fd5f10ba198d65f8e9bc49e23`).

This is an **unofficial Marrow port** targeting standalone vanilla Minecraft
`26.4.1` (audited against Marrow `0.3.6`, snapshot `f2ab81b0`,
`SDK_SCHEMA_HASH = 0x04393F27529464E3`).

## Summary

| Surface | Upstream count | `done` | `blocked` | `todo` | Notes |
|---|---:|---:|---:|---:|---|
| 1. Blocks | 0 | 0 | 0 | 0 | Client-only utility mod |
| 2. Items | 0 | 0 | 0 | 0 | Client-only utility mod |
| 3. Creative tabs | 0 | 0 | 0 | 0 | None |
| 4. Recipes | 0 | 0 | 0 | 0 | None |
| 5. Data & worldgen | 0 | 0 | 0 | 0 | None |
| 6. Entities, effects, fluids, particles | 0 | 0 | 0 | 0 | None |
| 7. GUIs, HUDs, tooltips & mouse gestures | 13 | 3 | 10 | 0 | Full engine in `engine.blood` + `ConfigScreen` done; live container wiring blocked on Marrow core `GAP-1..GAP-6` |
| 8. Keybinds | 0 | 0 | 0 | 0 | Reads Left/Right Shift directly during LMB drag |
| 9. Commands | 0 (+1 port) | 1 | 0 | 0 | Client-only `/mousetweaks [config\|reload\|reset\|status\|help]` opens `ConfigScreen` |
| 10. Config | 10 | 10 | 0 | 0 | All 8 options + `MouseTweaks.cfg` codec + `config/mousetweaks.bcfg` persistence & reload |
| 11. Networking | 0 | 0 | 0 | 0 | Uses vanilla client container clicks via `MenuWrite` |
| 12. Visuals & rendering | 1 (excluded) | 1 | 0 | 0 | `mousetweaks_logo.png` excluded (Mojang-derived art; see `THIRD_PARTY_NOTICES.md`) |
| 13. Audio | 0 | 0 | 0 | 0 | No custom sounds |
| 14. Localization | 0 (+28 keys) | 1 | 0 | 0 | Upstream uses literal English strings; port ships `assets/mousetweaks/lang/en_us.json` (28 keys) |
| 15. Cross-mod interop / API | 3 | 0 | 3 | 0 | Engine models all 3 (`IMTModGuiContainer3Ex`, `@MouseTweaksIgnore`, `@MouseTweaksDisableWheelTweak`); live `MarrowScreen` wiring blocked on `GAP-6` |
| 16. Security & conservation invariants | 6 | 4 | 2 | 0 | Verified across 10,000 randomized simulated gestures; live MC `26.4.1` E2E blocked on `GAP-1..GAP-7` |

**Release gate:** `v0.0.1` is **not** tagged while any row is `blocked`.

## 7. GUIs, HUDs, Tooltips, and Mouse Gestures

| ID | Feature | Upstream source | Port implementation | Status |
|---|---|---|---|---|
| GUI-01 | `ConfigScreen` ("Mouse Tweaks Options", 8 cycle/toggle buttons + `Done`, reload on open, save on close/`Escape`, hover tooltips, HUD exclusion rect, no overlay leak) | `ConfigScreen.java` | `config_screen.blood`, `lib.blood` (`kit_vanilla`, `Ui.open_local_screen`) | `done` |
| GUI-02 | Mod-list config screen entry point | `ModMenuApiImpl.java`, `ClientHelper.java`, `MouseTweaksForge.java` | Exposed via `/mousetweaks` (`HOOK_CLIENT_COMMAND`); Marrow has no Mods-menu hook yet (noted in `GAP-7b`, non-blocking) | `done` |
| GUI-03 | Pure gesture state machine (`TweakEngine`, zero-alloc, step-driven) | `Main.java`, `MouseButton.java` | `engine.blood`, `engine_tests.blood` | `done` |
| GUI-04 | `RMBTweak`: multi-pass RMB drag placing 1 item per pass (including revisited slots), leaving single RMB click to vanilla, cancelling vanilla RMB quick-craft + `skipNextRelease` on first slot exit, `max_stack` and `mayPlace` checks, `count == 1` guard, `BundleItem` RMB drag | `Main.java` (`onMouseClicked`, `onMouseDrag`, `rmbTweakMaybeClickSlot`), `GuiContainerHandler.disableRMBDraggingFunctionality` | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-2,GAP-3,GAP-4,GAP-5` |
| GUI-05 | `LMBTweakWithItem`: LMB drag started with empty cursor merges matching stacks (respecting components and `max_stack` + slot cap); single click on crafting output; Shift+LMB quick-moves matching stacks; preserves vanilla LMB even-split drag when started with non-empty cursor | `Main.java` (`onMouseClicked`, `onMouseDrag`) | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-2,GAP-3,GAP-5` |
| GUI-06 | `LMBTweakWithoutItem`: Shift+LMB drag with empty cursor quick-moves every hovered non-empty, non-ignored, pickupable slot | `Main.java` (`onMouseDrag`) | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-3,GAP-5` |
| GUI-07 | `WheelTweak` push & pull (including `WheelSearchOrder`, all 4 `WheelScrollDirection` modes, `ScrollItemScaling`, fractional scroll accumulation, sign-flip reset, RMB pickup preserving furnace smelting, multi-pass push when `delta > ceil(n/2)`, incompatible cursor stack swap/restore, `BundleItem` safety) | `Main.java` (`onMouseScrolled`, `findPushSlots`, `findPullSlot`, `otherInventoryIsAbove`) | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-2,GAP-3,GAP-5` |
| GUI-08 | Post-vanilla scroll handling (respects `consumed` from Creative grid, `BundleMouseActions`, Merchant, Stonecutter, Loom, and recipe book; claims scroll over valid non-ignored slots even when empty) | `MouseTweaksFabric.java` (`afterMouseScroll`), `MouseTweaksNeo.java` (`MouseScrolled.Post`) | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-3` |
| GUI-09 | Crafting, furnace, and merchant output slots (batch push with `mustDistributeAll`, partial+empty split, pull 1 batch per tick, pull onto compatible cursor, stop on recipe change/exhaustion) | `GuiContainerHandler.isCraftingOutput`, `Main.java` | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-2,GAP-5` |
| GUI-10 | Workstation output & special slots: anvil, smithing, grindstone, stonecutter, loom, cartography table (`Slot.Section.RESULT` / `ResultContainer`, `mayPickup` XP gate), crafter (`NonInteractiveResultSlot`), brewing stand (`max_stack == 1`), armor & offhand (`Slot.Section.EQUIPMENT`) | `GuiContainerHandler.java`, MC `26.4.1` `Slot.Section` | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-5` |
| GUI-11 | Creative inventory (`CreativeModeInventoryScreen`): ignore item picker, search, saved-hotbar, and Destroy Item slots; allow tweaks on player inventory/hotbar slots via `CreativeModeInventoryScreen.slotClicked` | `GuiContainerCreativeHandler.java` | Logic `done` in `engine.blood`; live wiring awaits core | `blocked:GAP-1,GAP-3,GAP-5` |
| GUI-12 | Screen change detection & state reset (including reopening `InventoryScreen` with the same `containerId == 0`) + config reload on screen open | `Main.updateScreen` | Logic `done` in `engine.blood` (`screen_gen`); live wiring awaits core | `blocked:GAP-1` |
| GUI-13 | `MarrowScreen` / `Ui.slot_ex` compatibility across Marrow mod GUIs | `IMTModGuiContainer3Ex` equivalent | Logic `done` in `engine.blood` (`is_marrow_screen`); live wiring awaits core | `blocked:GAP-6` |

## 9. Commands

| ID | Command | Side | Permission | Behavior | Status |
|---|---|---|---|---|---|
| CMD-01 | `/mousetweaks [config\|options\|reload\|reset\|status\|help]` | Client (`HOOK_CLIENT_COMMAND`) | Local player (0; never sent to server) | Opens `ConfigScreen` (deferring up to 20 ticks for `ChatScreen` close), reloads/resets config, or logs status/usage; cancels event so server does not reject it | `done` |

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
| CFG-09 | Persistence & reload | `marrow.Save` | `config/mousetweaks.bcfg` | Auto-creates defaults on first `on_init`, saves on edit/close/shutdown, reloads on `on_config_reload`, `/mousetweaks reload`, and `ConfigScreen` open | `done` |
| CFG-10 | Upstream `MouseTweaks.cfg` codec | `key=value\n` | Exact upstream format | `config_parse_properties` (zero-alloc, bounded 64 KiB, BOM/CRLF/comments/fail-closed) and `config_format_properties` | `done` |

Note: Upstream `ScrollHandling.java` and `IMouseState.java` are unused legacy
files in `2.32` (zero references anywhere in `src/`); they are intentionally
omitted rather than shipping dead code.

## 15. Cross-Mod Interop / API

| ID | Upstream surface | Port surface | Status |
|---|---|---|---|
| API-01 | `IMTModGuiContainer3Ex` | `ScreenMeta` + `SlotSnapshot` (`SLOT_META_RESULT`, `SLOT_META_IGNORED`, `is_marrow_screen`) | `blocked:GAP-6` |
| API-02 | `@MouseTweaksIgnore` | `ScreenMeta.disable_mouse_tweaks` | `blocked:GAP-6` |
| API-03 | `@MouseTweaksDisableWheelTweak` | `ScreenMeta.disable_wheel_tweak` | `blocked:GAP-6` |

## 16. Security & Conservation Invariants

| ID | Invariant | Verification | Status |
|---|---|---|---|
| SEC-01 | Zero dupes, zero voids, exact `(item_hash, eq_id)` conservation (including bundle contents and `1 log -> 4 planks` crafting delta) across drags, scrolls, and mid-drag `Escape` | `engine_tests.blood` (250 seeded trials x 40 steps = 10,000 gestures across 6 menu types) | `done` |
| SEC-02 | Fail-closed parsing & numeric safety (`NaN`, `+/-Inf`, `1e30` scroll delta, `i32` overflow, `> 64 KiB` config, invalid UTF-8 locale, bounded `MAX_PENDING_STEPS = 128` against non-responding hosts) | `config_tests.blood`, `engine_tests.blood` | `done` |
| SEC-03 | Zero heap allocations on gesture and parser hot paths; `LiveState` boxed behind `std.Box<LiveState>` in `marrow.StateLease` | `@budget(max_heap_allocs: 0)` probes in `config_tests.blood` and `engine_tests.blood` | `done` |
| SEC-04 | Session-only UI state (no ghost screens, no overlay leak on closed/foreign/`PauseScreen`/`ChatScreen`, mouse ungrabbed, no camera drift) | `config_tests.blood` + `tests/e2e/01_config_screen.json` | `done` |
| SEC-05 | Live MC `26.4.1` container drag/scroll conservation E2E (chest, double chest, crafting table, furnace, player inventory, creative inventory, enchanted/named items, bundles, `Escape` mid-drag, save/quit/reload) at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) | Pending Marrow core gaps `GAP-1..GAP-5, GAP-7a` | `blocked:GAP-1,GAP-2,GAP-3,GAP-4,GAP-5,GAP-7a` |
| SEC-06 | Live multi-mod `MarrowScreen` + `JEI` interop E2E | Pending Marrow core gap `GAP-6` | `blocked:GAP-6` |

## Marrow Core Gaps Summary

| Gap | Missing Marrow primitive | Shared with |
|---|---|---|
| `GAP-1` | `Ui.menu_screen_info` + `Ui.menu_slot_meta` (`screen_gen`, panel bounds, `hovered_slot`, screen flags, per-slot GUI rects, `Slot.Section`, `PLAYER_INV`/`ACTIVE`/`RESULT`/`NON_INTERACTIVE`/`MAY_PICKUP`/`MAY_PLACE_CARRIED`/`MAY_PLACE_HOVERED`/`DESTROY_ITEM`/`CREATIVE_PICKER`, `max_stack*`) | Client Sort, Shulker Box Tooltip, EMI, JEI |
| `GAP-2` | Exact `ItemStack.isSameItemSameComponents` equivalence ID (`eq_id`), `max_stack`, and `BundleItem` flag on mirrored menu slots and the carried cursor stack (`Mc264Adapter.putStackHandle` currently drops all `DataComponentPatch` data) | Client Sort, Shulker Box Tooltip, EMI, JEI |
| `GAP-3` | Typed, cancellable screen mouse events (`PRESS_PRE`, `RELEASE_PRE`, `DRAG_PRE`, `SCROLL_POST` with `consumed` and `discreteMouseScroll`/`mouseWheelSensitivity`-scaled delta) hooked around `Screen.mouse*` in `MouseHandler` | Client Sort, EMI, JEI, Shulker Box Tooltip |
| `GAP-4` | `MenuWrite.menu_cancel_quick_craft(container_id, button, skip_next_release)` to stop vanilla `AbstractContainerScreen` RMB quick-crafting and set `skipNextRelease` | Item Scroller, Inventory Profiles |
| `GAP-5` | Pre/post-event `syncMenuMirror` + immediate `drainMenuActions`, bounded same-event continuation (or synchronous `menu_click`) for post-click `getCarried()` reads, and routing `menu_click` through `AbstractContainerScreen.slotClicked` (required for `CreativeModeInventoryScreen` and `BundleMouseActions`) | Client Sort, EMI, JEI |
| `GAP-6` | `MarrowScreen` / `Ui.slot_ex` cross-mod slot metadata flags, virtual menu mirror, opt-out flags, and FIFO `SlotAction` injection | Client Sort, Shulker Box Tooltip, EMI, JEI, all Marrow GUI mods |
| `GAP-7a` | Headless `mc-driver` / agent open-container slot rect and server-container snapshot for non-hardcoded E2E conservation checks | Client Sort, Shulker Box Tooltip, EMI, JEI |
| `GAP-7b` | Optional: standard Mods-menu config-screen hook and external `.bcfg` disk re-read (non-blocking; `/mousetweaks` works today) | All client mods with config screens |

# Mouse Tweaks (Unofficial Marrow Port)

![Mouse Tweaks multi-pass RMB drag in a Minecraft 26.4.1 chest](docs/cover.webp)

An **unofficial Marrow port** of [YaLTeR/MouseTweaks](https://github.com/YaLTeR/MouseTweaks)
(`2.32`, `BSD-3-Clause`), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with Ivan Molodetskikh
(YaLTeR), the upstream contributors, or Mojang Studios.

## Requirements

- **Minecraft:** Java Edition `26.4.1` (standalone vanilla, client-side only)
- **Marrow:** `v0.3.7+` (post-`v0.3.6` `main` `8dd052c4` or newer, providing
  `HOOK_SCREEN_MOUSE` and container-screen introspection,
  `SDK_SCHEMA_HASH = 0x5FFF3E4893EE68DA`). `marrow.blood` declares
  `sdk: "^0.3.6"` while `main` still reports `0.3.6` ahead of the `v0.3.7`
  patch release; older `v0.3.6` runtimes fail closed on `SDK_SCHEMA_HASH` and
  `.ScreenMouse`.

## Features

- **RMB Tweak:** Hold right-click and drag across slots to place 1 item per
  pass, including revisited slots. Single right-clicks stay handled by vanilla.
  Respects `max_stack`, `mayPlace`, exact component equality, result slots,
  `count == 1` cursor exhaustion, and bundles.
- **LMB Tweak With Item:** Pick up a stack with left-click and drag to gather
  matching stacks (or hold Shift to quick-move them). Keeps differently named,
  enchanted, or component-modified items separate via `eq_id`, and leaves
  vanilla LMB even-split dragging alone when started with a non-empty cursor.
- **LMB Tweak Without Item:** Hold Shift and drag with left-click and an empty
  cursor to quick-move every hovered slot across chests, double chests, player
  inventory, and `MarrowScreen` mod GUIs.
- **Wheel Tweak:** Scroll over a slot to push or pull items between inventories.
  Supports `First to Last` / `Last to First` search order, all 4 scroll
  direction modes (including `Inventory Position Aware` and its inverted form),
  `Proportional` / `Always One` scaling, fractional scroll accumulation with
  sign-reversal reset, multi-pass pushes, crafting and furnace output batches,
  furnace smelting progress preservation, and `26.4.1` bundle safety (yielding
  to vanilla `BundleMouseActions` and Creative grid scrolling).
- **Special & Modded Screens:** Handles crafting, furnace, merchant, anvil,
  smithing, grindstone, stonecutter, loom, cartography, crafter preview, armor,
  offhand, Creative inventory (tabs, search, and Destroy Item slot), and
  `MarrowScreen` `Ui.slot_ex` menus (including `MENU_SCREEN_FLAG_DISABLE_TWEAKS`
  and `MENU_SCREEN_FLAG_DISABLE_WHEEL` opt-outs).
- **Options Screen:** Run `/mousetweaks` in chat to open the native
  Minecraft-styled options screen with live-applied toggles and hover tooltips.

## Client Commands

All subcommands run locally on the client and are never sent to the server:

- `/mousetweaks` or `/mousetweaks config` - Open the options screen.
- `/mousetweaks reload` - Reload `config/mousetweaks.bcfg`.
- `/mousetweaks reset` - Restore upstream defaults and save.
- `/mousetweaks status` - Log current option values.
- `/mousetweaks help` - Log command usage.

## Configuration

Stored in `<gameDir>/config/mousetweaks.bcfg` using the exact upstream keys:

| Key | Default | Values |
|---|---|---|
| `RMBTweak` | `1` | `0` off, `1` on |
| `LMBTweakWithItem` | `1` | `0` off, `1` on |
| `LMBTweakWithoutItem` | `1` | `0` off, `1` on |
| `WheelTweak` | `1` | `0` off, `1` on |
| `WheelSearchOrder` | `1` | `0` First to Last, `1` Last to First |
| `WheelScrollDirection` | `0` | `0` Normal, `1` Inverted, `2` Position Aware, `3` Position Aware Inverted |
| `ScrollItemScaling` | `0` | `0` Proportional, `1` Always One |
| `Debug` | `0` | `0` off, `1` on |

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o mousetweaks.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

See `PARITY.md` for the complete 35-row parity audit and `tests/e2e/` for the
headless Minecraft `26.4.1` scenarios.

## License and Attribution

Licensed under `BSD-3-Clause` (see `LICENSE`). The verbatim upstream license is
preserved in `LICENSE-UPSTREAM`, and full provenance, contributor credits, and
asset exclusions are recorded in `THIRD_PARTY_NOTICES.md`.

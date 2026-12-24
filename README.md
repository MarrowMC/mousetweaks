# Mouse Tweaks (Unofficial Marrow Port)

An **unofficial Marrow port** of [YaLTeR/MouseTweaks](https://github.com/YaLTeR/MouseTweaks)
(`2.32`, `BSD-3-Clause`), written in clean-room Blood for standalone vanilla
Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with Ivan Molodetskikh
(YaLTeR), the upstream contributors, or Mojang Studios.

## Status

**Pre-release (blocked on Marrow core SDK primitives; `v0.0.1` not yet tagged).**

- **Complete and tested:** Full zero-allocation gesture state machine
  (`engine.blood`), all 8 upstream config options and `MouseTweaks.cfg` codec
  (`config.blood`), `config/mousetweaks.bcfg` persistence, `/mousetweaks`
  client command, `assets/mousetweaks/lang/en_us.json`, and the native
  Minecraft-styled `Mouse Tweaks Options` screen (`config_screen.blood`).
- **Awaiting Marrow core (`GAP-1..GAP-6` in `PARITY.md`):** Live container
  screen dispatch stays inactive on Marrow `0.3.6` until Marrow exposes
  hovered-slot and per-slot metadata, exact component equality on menu and
  carried stacks, typed screen mouse drag and post-scroll events, vanilla
  quick-craft cancellation, synchronous `AbstractContainerScreen.slotClicked`
  routing, and `MarrowScreen` slot interop. No hardcoded slot pixel tables or
  uncancelled drag workarounds are used.

## Features

- **RMB Tweak:** Hold right-click and drag across slots to place 1 item per
  pass, including revisited slots. Respects `max_stack`, `mayPlace`, component
  equality, output slots, and bundles.
- **LMB Tweak With Item:** Pick up a stack with left-click and drag to gather
  matching stacks (or hold Shift to quick-move them). Leaves vanilla LMB
  even-split dragging alone when started with a non-empty cursor.
- **LMB Tweak Without Item:** Hold Shift and drag with left-click and an empty
  cursor to quick-move every hovered slot.
- **Wheel Tweak:** Scroll over a slot to push or pull items between inventories.
  Supports `First to Last` / `Last to First` search order, all 4 scroll
  direction modes (including `Inventory Position Aware` and its inverted form),
  `Proportional` / `Always One` scaling, fractional scroll accumulation,
  crafting output batches, bundles, and furnace smelting progress preservation.
- **Options Screen:** Run `/mousetweaks` in chat to open the native options
  screen.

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
marrow fuse --compile . -o mousetweaks.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License and Attribution

Licensed under `BSD-3-Clause` (see `LICENSE`). The verbatim upstream license is
preserved in `LICENSE-UPSTREAM`, and full provenance, contributor credits, and
asset exclusions are recorded in `THIRD_PARTY_NOTICES.md`.

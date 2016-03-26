## Changes

- `bspc` now provides more information when it fails (ebad909).
- Monitors and desktops have IDs (9ae96eb).
- `query -{M,D}` returns IDs, so `for id in $(bspc query -D ...); do bspc desktop $id COMMANDS...; done` is now robust.
- If the output of `query -{M,D,N} ...` is empty, then the exit code of `bspc` is now `EXIT_FAILURE`.
- The following settings: `window_gap`, `border_width`, `*_padding` now behaves as expected (ebad909). As a consequence, is it no longer required for the `bspc monitor -d ...` line to appear at a particular position in the configuration file, and `monitor -d` no longer resets the settings of the existing desktops.

## Additions

### Commands

- `monitor -r|--remove`
- `node -i|--insert-receptacle`

### Modifiers

- `window`

## Removals

- `wm -r|--remove-monitor`
- `monitor -r|--remove-desktops`

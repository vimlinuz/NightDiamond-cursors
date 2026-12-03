# NightDiamond-OpalWhite

Linux/Xcursor conversion of the **Night Diamond v3.0 - Opal White** cursor set by
TheBlueGuy07. Converted from the original Windows `.ani`/`.cur` files in
`Night Diamond v3.0/Night Diamond v3.0 - Opal White` with `win2xcur` from
nixpkgs.

## Contents

This theme includes all 45 cursors from the v3.0 set:

- 17 animated base cursors
- 11 extra animated bonus cursors
- 17 static cursor variants from the `[OW] Statics` folder

### Standard roles

| Linux cursor | Original v3.0 cursor |
| --- | --- |
| `left_ptr` | `[OW] Normal Select v3.0` |
| `up_arrow` | `[OW] Alternate Select v3.0` |
| `watch` | `[OW] Busy v3.0` |
| `nwse-resize` | `[OW] Diagonal Resize 1 v3.0` |
| `nesw-resize` | `[OW] Diagonal Resize 2 v3.0` |
| `pencil` | `[OW] Handwriting v3.0` |
| `help` | `[OW] Help Select v3.0` |
| `ew-resize` | `[OW] Horizontal Resize v3.0` |
| `hand1` | `[OW] Link Select v3.0` |
| `move` | `[OW] Move v3.0` |
| `crosshair` | `[OW] Precision Select v3.0` |
| `xterm` | `[OW] Text Select v3.0` |
| `not-allowed` | `[OW] Unavailable v3.0` |
| `ns-resize` | `[OW] Vertical Resize v3.0` |
| `left_ptr_watch` | `[OW] Working In Background v3.0` |

`location-select` and `person-select` are included as additional roles.

### Bonus animated variants

- `busy-classic`
- `left-ptr-side-beam`
- `left-ptr-smooth-glow`
- `left-ptr-watch-classic`
- `link-arrow`
- `link-scan`
- `text-morph`
- `text-transparent`
- `unavailable-morph`
- `unavailable-morph-red`
- `unavailable-shake`
### Static variants

- `left-ptr-static`
- `up-arrow-static`
- `watch-static`
- `nwse-resize-static`
- `nesw-resize-static`
- `pencil-static`
- `help-static`
- `ew-resize-static`
- `hand1-static`
- `move-static`
- `crosshair-static`
- `xterm-static`
- `not-allowed-static`
- `ns-resize-static`
- `left_ptr_watch-static`
- `location-select-static`
- `person-select-static`

The original `[OW] ...` and `[Stat] [OW] ...` filenames are kept as
symlinks for traceability.

## Usage

```nix
home.pointerCursor = {
  gtk.enable = true;
  x11.enable = true;
  package = nightdiamondCursors;
  name = "NightDiamond-OpalWhite";
  size = 20;
};
```

## License

No separate license file was included with the v3.0 source. See the
repository `LICENSE`.

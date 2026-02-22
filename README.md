# gnome-locale-patch

Enhanced locale management for GNOME Settings (gnome-control-center).

## Problem

The current Region & Language panel in GNOME Settings is very basic — it only shows Language and Formats. Users who need to manage locale settings (encoding, collation, measurement system, paper size, etc.) must resort to terminal commands.

## What This Patch Adds

The patch enhances the Region & Language panel with:

### Locale Details Group
- **Encoding** — Current character encoding (e.g., UTF-8)
- **Collation** — Sorting locale (LC_COLLATE)
- **Measurement** — Measurement system (metric/imperial)
- **Paper Size** — Paper format (A4/Letter)

### Locale Environment Group
- Shows all `LC_*` environment variables in a read-only expandable section
- Helps users and support staff quickly see the locale configuration

### Installed Locales Group
- Count of installed locales
- Button to generate/install new locales (calls `locale-gen` via polkit)

## Files Modified

- `panels/system/region/cc-region-page.c` — Added new groups with locale introspection
- `panels/system/region/cc-region-page.blp` — Added UI definitions for new groups

## How to Apply

```bash
cd gnome-control-center
git apply /path/to/enhanced-region-panel.patch
meson compile -C build
```

## Target

GNOME 48+ / gnome-control-center main branch

## Author

Daniel Nylander <daniel@danielnylander.se>

## License

GPL-2.0-or-later (matching gnome-control-center)

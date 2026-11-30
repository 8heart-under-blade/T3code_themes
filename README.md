# T3 Code Themes

A collection of custom themes for [T3 Code](https://github.com/pingdotgg/t3code).

## Theme catalog

| Theme | Appearance | Download |
| --- | --- | --- |
| [Event Horizon · Stipple](themes/retro-bh-stipple/) | Dark | [Theme JSON](themes/retro-bh-stipple/retro-bh-stipple.json) |

### Event Horizon · Stipple preview

![Sample T3 Code workspace with olive controls and a stippled black-hole backdrop](themes/retro-bh-stipple/screenshots/preview.png)

*Illustrative workspace rendered with the theme’s palette and custom CSS.*

![Mock T3 Code orchestration with two completed subagents and the viewport review open alongside the parent thread](themes/retro-bh-stipple/screenshots/orchestration.png)

*Split-pane preview of a mock orchestration run.*

## Install a theme

1. Download the theme JSON from the catalog.
2. In T3 Code on desktop or web, open **Settings → Appearance → Create theme**.
3. Choose **Import**, select the downloaded JSON, and apply the theme.

See the [T3 Code appearance docs](https://github.com/pingdotgg/t3code/blob/main/docs/user/appearance.md#custom-themes) for more details.

## Repository layout

```text
.
├── README.md             # Catalog and installation instructions
├── CONTRIBUTING.md       # How to add a theme
└── themes/
    └── retro-bh-stipple/
        ├── README.md
        ├── retro-bh-stipple.json
        └── screenshots/
            ├── orchestration.png
            └── preview.png
```

Each theme lives in its own folder. Keep optional screenshots in a `screenshots/` subfolder. See [CONTRIBUTING.md](CONTRIBUTING.md) to add a theme.

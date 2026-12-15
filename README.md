# Material Theme for OpenIDEA

An unofficial, data-only port of color themes and editor schemes from [Material Theme UI Lite](https://github.com/AtomMaterialUI/material-theme-ui-lite) for OpenIDEA.

## Included themes

The package contains the ten core Material palettes and Night Owl.

- Material Oceanic
- Material Darker
- Material Lighter
- Material Palenight
- Material Deep Ocean
- Material Forest
- Material Sky Blue
- Material Sandy Beach
- Material Volcano
- Material Space
- Night Owl

Each theme includes an OpenIDEA UI palette and an editor color scheme. The port preserves the source gutter colors and uses readable annotation colors. Some low-contrast text values were adjusted to suit OpenIDEA.

## Requirements

OpenIDEA with plugin API `^1.2` and the `openidea-plugin` command line tool for validation and packaging. The package is data-only and declares theme contributions.

## Install

Once the registry pull request is merged, find **Material Theme for OpenIDEA** under **Settings › Plugins › Available**.

For local testing, choose **Settings › Plugins › Install Plugin from Disk…** and select this folder, or build the `.oiplugin` package as described in [PUBLISHING.md](PUBLISHING.md).

## Validate and package

Run these commands from the repository root.

```powershell
New-Item -ItemType Directory -Force dist | Out-Null
openidea-plugin check .
openidea-plugin pack . --out dist/deussixik.material-theme-0.1.0.oiplugin
openidea-plugin check dist/deussixik.material-theme-0.1.0.oiplugin
```

See [PUBLISHING.md](PUBLISHING.md) for signing a release and submitting it to the community registry.

## Scope

This port focuses on OpenIDEA theme palettes and editor color schemes mapped to supported tokens. The complete JetBrains plugin feature set also covers custom interface settings, layout changes, project decorations, and wallpapers. Material Icons are distributed as a separate plugin.

## Credits and license

The original themes and schemes are from Material Theme UI Lite by Elior “Mallowigi” Boukhobza. Source files were taken from commit `1774038` dated 26 March 2026. The original MIT license is included in [LICENSE](LICENSE).

This repository is an independent community port maintained by DeusSixik.

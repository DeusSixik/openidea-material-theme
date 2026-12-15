# Material Theme for OpenIDEA

An unofficial, data-only port of the color themes and editor schemes from Material Theme UI Lite for OpenIDEA.

## Included themes

The plugin ships ten core Material Theme variants plus the Night Owl theme from Material Theme UI Lite:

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

Each theme includes both a UI palette and an editor color scheme. The plugin requires no WebAssembly code, capabilities, or permissions.

## Installation

Install the `material-theme` folder via **Settings › Plugins › Install Plugin from Disk…**, or the `material-theme-0.1.0.oiplugin` package via **Install Plugin from Package File…**.

For local development, place the folder in your project's `.openidea/plugins/` directory and reload the plugin after each change.

## Scope of the port

Palettes have been mapped to the tokens supported by OpenIDEA. Low-contrast text values were adjusted slightly for readability. Unmapped values are inherited from OpenIDEA's base light or dark theme.

Not included: the visual features of the full JetBrains plugin, custom UI settings, wallpapers, and Material Icons. Material icons are distributed separately from this pack.

## Credits and license

The original themes and schemes come from [Material Theme UI Lite](https://github.com/AtomMaterialUI/material-theme-ui-lite) by Elior “Mallowigi” Boukhobza. Sources were taken at commit `1774038` (26 March 2026). The original MIT License is preserved in the `LICENSE` file.

This port is not an official AtomMaterial or OpenIDEA product.
# Catalog App

This responsive Flutter catalog uses `LayoutBuilder` to inspect available width and switch layouts at Material 3 width breakpoints: a `ListView.builder` of `ProductTile` items below `600` logical pixels for compact screens, a two-column `GridView.builder` of `ProductCard` items from `600` to `839` pixels, and a three-column `GridView.builder` at `840` pixels and wider so cards keep balanced proportions without cramped text or stretched imagery. Tapping any item opens `ProductDetailPage` via `Navigator.push`, and the app bar toggles between light and dark `ColorScheme.fromSeed` themes while preserving `48x48` tap targets, semantic image labels, and flexible text wrapping.

## Screenshots

### List Layout (< 600px)
![List Layout](screenshots/list_layout.png)

### Two-Column Grid (600px–839px)
![Two-Column Grid](screenshots/grid_2col.png)

### Three-Column Grid (>= 840px)
![Three-Column Grid](screenshots/grid_3col.png)

### Detail Screen
![Detail Screen](screenshots/detail_screen.png)

### Dark Mode
![Dark Mode](screenshots/dark_mode.png)

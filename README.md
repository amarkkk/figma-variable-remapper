# Variable Remapper

> Bulk reassign variables using find-and-replace on token paths.

![Status: Stable](https://img.shields.io/badge/status-stable-green)

**Privacy:** This plugin runs entirely locally. No data is sent to external servers (`networkAccess: { allowedDomains: ["none"] }`).

## Features

- **Auto-Scan on Selection** - Automatically scans selected components for bound variables
- **Two-Column Preview** - See current variables and their remapped targets side-by-side
- **Property Grouping** - Variables grouped by type (fill, stroke, spacing, corner radius, typography)
- **Find & Replace Options** - Whole segment matching (only replace complete path segments between `/`) and case sensitivity toggle
- **Cross-Collection Remapping** - Remap variables to a different collection using the "Target" dropdown
- **Validation Indicators** - Shows check for found targets, warning for missing targets, unchanged for no match
- **Orphaned Variable Detection** - Detects broken variable references and allows remapping to valid variables
- **Node Selection** - Click to select and zoom to nodes using a specific variable
- **Undo/Redo with History** - All changes are tracked in a history panel; undo reverts all changes from a single apply
- **Nested Instance Handling** - Flags nested instances that should be edited at their source component
- **Element Navigator** - Step through the individual layers that use a variable, one by one
- **Scan Lock** - Lock the current scan so changing the canvas selection doesn't replace your working set
- **Find Match Stepping** - Step through find/replace matches with previous/next controls
- **Dark/Light Theme** - Toggle with the sun/moon button; preference is saved between sessions
- **Resizable Window** - Drag the corner to resize
- **Unified Suite UI** - Shares the visual baseline (design tokens, light/dark themes, dialogs, tooltips) used across the Figma Variable Tools suite

## Installation

1. Clone or download this repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Build the plugin:
   ```bash
   npm run build
   ```
4. In Figma Desktop: **Plugins → Development → Import plugin from manifest**
5. Select the `manifest.json` file from this folder

## Usage

1. Select one or more components in Figma
2. Run the plugin from **Plugins → Development → Variable Remapper**
3. The plugin scans and displays all bound variables grouped by property type
4. Enter find/replace terms (e.g., find: `brand`, replace: `neutral`)
5. Toggle options: **Whole segment** (match complete path segments) or **Case sensitive**
6. **(Optional)** Select a target collection from the "Target" dropdown to remap to a different collection
7. Click **Preview** to see what will change
8. Review the "Remapped To" column for validation status
9. Click **Apply** to commit changes
10. Use **Undo/Redo** buttons if needed

### Cross-Collection Remapping

To remap variables from one collection to another:

1. Select your components
2. In the "Target" dropdown, choose the destination collection (instead of "Same collection")
3. Enter your find/replace terms as usual
4. Preview and apply

This is useful when migrating from primitive tokens to semantic tokens, or when restructuring your design system across multiple collections.

## Screenshots

<!-- Screenshots will be added in Chapter 11 -->

## Known Limitations

- Target variables must already exist (the plugin does not create new variables)
- Nested component instances are flagged but not modified - edit at the source component
- Effect variable binding is not yet implemented

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for version history and release notes.

## License

[MIT](./LICENSE)

## Author

Created by [Mark Andrassy](https://github.com/amarkkk)

---

**Part of the [Figma Variable Tools](https://github.com/amarkkk) suite:**

| Plugin | Description |
|--------|-------------|
| [Variable to CSS](https://github.com/amarkkk/figma-variable-to-css) | Export variables to fluid CSS with clamp() scaling |
| [Variable Mover](https://github.com/amarkkk/figma-variable-mover) | Move variables between collections preserving aliases |
| **Variable Remapper** | Bulk find-and-replace variable bindings |
| [Variable Import/Export](https://github.com/amarkkk/figma-variable-import-export) | CSV/JSON export for spreadsheet editing + re-import |
| [Variable Description Manager](https://github.com/amarkkk/figma-variable-description-manager) | Bulk clear/update variable descriptions |
| [Variable Network](https://github.com/amarkkk/figma-variable-network) | Visualize token alias chains and component usage |

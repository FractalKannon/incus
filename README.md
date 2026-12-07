# Incus

Cross-platform Obsidian plugin (`id: "incus"`, `isDesktopOnly: false`) for Desktop (Windows, macOS, Linux) and Mobile (iOS, Android) that audits vault link structure, separates clean note hierarchies from hidden circular reference loops, and surfaces missing bridge links across research clusters.

## Key Capabilities

1. **Link Flow Breakdown (`Incus Inspector`)**
   - Breaks your vault's directed link structure into three clear proportions:
     - **Tree Flow %**: clean top-down hierarchical note structures.
     - **Local Loops %**: tight 3-note circular clusters.
     - **Deep Cycles %**: broad circular reference loops spanning four or more notes.
   - Displays vault **Groups**, **Cycle Count**, **Unresolved Loop Score**, **Tree Roots**, and **Cluster Density** in an interactive sidebar.
   - Explicit status reporting: when a selection has no net directional link flow or no cluster paths to measure, Incus displays `NOT_APPLICABLE` instead of fabricating placeholder percentages.

2. **Circular Reference & Hierarchy Separator**
   - Detects self-links, 2-way mutual links, 3-note loops, and deep multi-note circular chains (`A → B → C → D → A`).
   - Separates strictly acyclic note trees (with root notes and depth counts) from notes trapped inside loops or upstream notes whose outgoing links lead into a cycle.
   - Every note chip in the sidebar is clickable to jump directly to the note.

3. **Cluster Link Gaps & Suggested Bridge Links**
   - Groups notes into research clusters automatically (by primary tag, parent folder, or connected group).
   - Computes global and per-cluster **Cluster Density** and ranks **Suggested Bridge Links** by shared neighbor count so you can close open link gaps (`A - B - C` missing `A - C`).

4. **Non-Destructive Markdown Audit Reports**
   - Writes structured Markdown audits bearing `incus_generated_report: true` in YAML frontmatter.
   - **Never silently overwrites user-authored notes**: if a regular note already exists at the configured report path, Incus automatically creates a UTC-timestamped sibling file instead.

## Commands

- **Open Incus Inspector** (`open-incus-inspector`): Opens the interactive right-sidebar inspector for the full vault.
- **Audit Vault Link Loops & Cluster Gaps** (`audit-wikilink-loops`): Runs a full vault analysis and opens the generated Markdown audit report.
- **Inspect Active Note Neighborhood** (`inspect-active-neighborhood`): Focuses the Incus Inspector on the configurable multi-hop neighborhood around the currently open note.

## Mobile & Privacy Safety

- Zero Node.js or Electron runtime imports (`isDesktopOnly: false`).
- Runs 100% locally inside Obsidian with built-in component safety caps so large vaults remain fast on phones and tablets.
- Zero `innerHTML` rendering; all sidebar controls use safe native Obsidian DOM APIs.

## Build & Test

```bash
npm install && npm run build && npm test
```

Release artifacts in the repository root:
- `main.js`
- `manifest.json`
- `styles.css`

## License

Copyright (c) 2026 Sean Patrick Casey (FractalKannon). All rights reserved. See `LICENSE` for terms.

# Sub-Surface project index

A small public catalogue of Sub-Surface projects. The page presents the projects as a quiet, text-led carousel and keeps each project's context, stack, links and custom canvas sigil in the lower panel.

## Design direction

- Paper and e-ink: monochrome, soft grain and mist, restrained glass, and a clean dark theme.
- The header keeps **All** at the left; Garden and the light/dark control sit at the right.
- The large project title sits near the top. The selected name is prominent, with the adjacent names visible at about half opacity. Hover only highlights; click and arrow keys select.
- Project details arrive gently after selection. Background movement is brief and low contrast: constellation points, signal trails, hex cells and other forms are keyed to the selected project's visual family.
- Keep the interface patient, legible and minimal. Avoid extra labels, borders and decorative UI that do not help someone browse the work.

## Handoff

The site is a single static `index.html` deployed on GitHub Pages at <https://sub-surface.github.io/>. Project records, menu contents, descriptions, links and art keys live in the `projects` array in that file. The menu is generated from the same list. The `drawSigil` and `burstProject` functions define the per-project visual language; extend those when adding distinct project art or motion. Honor `prefers-reduced-motion` and keep hover separate from selection.

When adding or revising projects, check their own README/CLAUDE/AGENTS notes and verify the public repository and live URL before listing them. Keep descriptions short and concrete. Review the page at desktop and mobile widths, check keyboard navigation and the menu, and preserve the minimal monochrome direction. Update this handoff when the interaction or visual system changes.

## Preview

Serve this folder with any static web server and open the root page. No build step or runtime dependencies are required.

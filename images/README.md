# Images

| File | Purpose |
| --- | --- |
| `screenshot.png` | **512x288.** The community directory listing image. Regenerate it with `scripts/screenshot.ps1` after changing the theme. |
| `gallery-reading.png` | Full-size capture: headings, blockquote, prose, links. |
| `gallery-callouts.png` | Full-size capture: callout kinds and a table. |
| `gallery-code.png` | Full-size capture: checklists, a code block, heading levels. |
| `gallery-graph.png` | Full-size capture: graph view, gold threads over the star chart. |
| `gallery-light-graph.png` | Full-size capture: graph view in light mode. |

The gallery images are linked from the README. Only `screenshot.png` has a size
requirement.

## Retaking them

1. Open `docs/showcase.md` in Obsidian (a copy lives in the vault as
   *Hogwarts Library — Showcase*). It exercises every styled element.
2. Switch to Reading view with `Ctrl+E` — callouts and the decorative quote
   mark only render there.
3. Capture the window with `Win+Shift+S`, and save over the gallery files.
4. Rebuild the listing image:

   ```powershell
   .\scripts\screenshot.ps1
   ```

   That crops `gallery-reading.png` to 16:9 and scales it to 512x288.

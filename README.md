# Hogwarts Library

A dark, old-world look for [Obsidian](https://obsidian.md) — dark oak, aged parchment, antique gold and candlelight. It is built to feel like the private notebook of a Hogwarts professor rather than a fan poster: the magic is in the materials, not in the mascots.

Hogwarts Library is free and always will be. If it has made your vault a nicer place to think, you can [buy me a coffee](https://buymeacoffee.com/kaveeshaonobsidian). It helps me keep this theme working as Obsidian changes, and make the next one.

<a href="https://www.buymeacoffee.com/kaveeshaonobsidian"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

![Hogwarts Library](./images/gallery-reading.png)

![Hogwarts Library in light mode](./images/gallery-light-reading.png)

<details>
<summary>More screenshots</summary>

**Dark — callouts and tables**

![Callouts and tables](./images/gallery-callouts.png)

**Dark — code, checklists and headings**

![Code and checklists](./images/gallery-code.png)

**Light — callouts and tables**

![Callouts and tables in light mode](./images/gallery-light-callouts.png)

**Light — tables, checklists and code**

![Code and checklists in light mode](./images/gallery-light-code.png)

**Graph view: gold threads over the star chart**

![Graph view: gold threads over the star chart](./images/gallery-graph.png)

**Light — graph view**

![Graph view in light mode](./images/gallery-light-graph.png)

</details>

## What it looks like

- **Parchment on oak.** Warm, low-contrast text on deep brown, tuned for long reading sessions at night.
- **Antique gold accents.** Links, headings, the active file and the active tab all carry a gilt edge, so your place in the vault is always findable.
- **Book typography.** A Garamond-class serif for reading and the interface, with old-style figures and small caps where a printed book would use them.
- **Callouts as textbook excerpts.** Each callout kind gets a hue drawn from the palette — moss, bronze, burgundy, iron-gall blue — instead of a set of bright defaults.
- **House colours, used sparingly.** Burgundy, sage, bronze and blue appear as accents on callouts, canvas cards and the graph, never as wallpaper.
- Styled throughout: file explorer, tabs, the command palette, tables, code blocks, checkboxes, tags, search, properties, graph view and canvas.
- **House callouts** for notes kept by house: `> [!gryffindor]`, `> [!slytherin]`, `> [!ravenclaw]`, `> [!hufflepuff]`.
- Styling for **Dataview, Tasks, Kanban, Calendar and Excalidraw**, so a vault built on plugins doesn't look half-finished.
- A **mobile** pass — wider measure, larger tap targets, scrollable tables — and a **print** stylesheet that drops the interface and puts black ink on white paper.

Supports both **dark** and **light** modes. Dark reads as candlelight on dark
oak; light as daylight on aged paper, with the same antique gold and the same
house accents deepened to hold against the page. Both schemes meet WCAG AA for
body text.

## Install

### From Obsidian (once published)

Settings → **Appearance** → **Themes: Browse** → search for *Hogwarts Library* → **Install and use**.

### Manually

1. Download `theme.css` and `manifest.json` from the [latest release](../../releases/latest).
2. Put them in a folder named exactly `Hogwarts Library` inside your vault:

   ```
   YourVault/.obsidian/themes/Hogwarts Library/
   ├── manifest.json
   └── theme.css
   ```

   The folder name must match the `name` in `manifest.json` exactly.
3. Restart Obsidian, then choose the theme under Settings → **Appearance** → **Themes**.
4. Set **Base color scheme** to *Dark* or *Light*; both are supported.

## Fonts

The theme asks for a Garamond-class serif and falls back through faces that ship with Windows and macOS, so it looks right with nothing installed. It loads nothing from the network.

For the intended look, install [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) (free, open licence) and, if you like a tidier monospace, [Iosevka](https://typeof.net/Iosevka/). The theme picks them up automatically once they are installed on your system.

## Customising it

### With Style Settings (no CSS)

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings)
plugin and the theme appears in its panel, where you can:

- pick a **house accent** — Gryffindor, Slytherin, Ravenclaw or Hufflepuff —
  which tints the metal while keeping the parchment and oak;
- change the **reading, interface and monospace fonts**, the **line height**
  and the **line width**;
- turn on the **flourishes**, which ship off: drop capitals, ornamental
  heading rules, wax-seal bullets, paper grain, candlelight on the active
  line, and gilded scrollbars;
- turn on **Illumination**, a heavier layer of ornament — manuscript headings
  in small capitals between rules, hairline brackets at callout corners, a
  lozenge closing each blockquote, a ruled margin, aged page edges and gilt
  table corners. One **Illuminated** switch turns on every ornament in the
  theme at once, or choose them individually;
- retune the **five core colours** the rest of the theme derives from, with
  separate values for dark and light.

### With a snippet

Every colour is derived from one palette block at the top of `theme.css`. To
retune the whole thing, override those few variables in a
[CSS snippet](https://help.obsidian.md/snippets) rather than editing the theme:

```css
/* Cooler, more Slytherin */
.theme-dark {
  --hl-gold: #9aa88a;
  --hl-gold-bright: #b8c4a6;
  --hl-oak: #1f2a24;
}
```

The theme avoids `!important`, so your snippets will always win.

Useful handles:

| Variable | Controls |
| --- | --- |
| `--hl-gold`, `--hl-gold-bright` | the accent, used for links, headings, active states |
| `--hl-ink`, `--hl-oak`, `--hl-midnight` | the reading surface, panelling and shadow |
| `--hl-parchment` | body text |
| `--hl-burgundy`, `--hl-sage`, `--hl-bronze` | the house accents on callouts and canvas |
| `--file-line-width` | how wide a line of text runs |
| `--hl-font-book`, `--hl-font-ui`, `--hl-font-mono` | the three font stacks |

## Roadmap

- [x] Light mode — aged parchment, iron-gall ink, the same gold
- [x] A screenshot and a short gallery in the README
- [x] Mobile pass
- [x] Compatibility pass over Dataview, Tasks, Kanban, Excalidraw and Calendar
- [x] Settings via Style Settings
- [x] Print stylesheet
- [ ] Optional bundled fonts, embedded as data URLs
- [ ] A few more community plugins: Periodic Notes, Outliner, Dataloom

## Contributing

Issues and pull requests are welcome — especially screenshots of the theme misbehaving with a plugin, which is the most useful bug report there is. Please say which Obsidian version and platform you are on.

## Maintaining it

If you are working on this theme, [docs/maintenance.md](./docs/maintenance.md)
covers the whole workflow: git setup, making changes, cutting a release,
publishing to the community directory, and what to do when something breaks.

## Licence

[MIT](./LICENSE). Not affiliated with, endorsed by, or connected to Warner Bros., J. K. Rowling, or the Harry Potter rights holders. The name describes the mood; no trademarked assets, logos, crests or artwork are included.

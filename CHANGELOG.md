# Changelog

All notable changes to this theme are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- Optional bundled fonts
- More community plugins

## [1.5.0] - 2026-12-23

### Added

- A **gold graph**: links drawn as gold threads, with a Style Settings
  slider for how strongly they show; hovering a note gilds it, its links and
  its neighbours, and the focused note is ringed in gold. The ground is lit
  by candlelight from the centre.
- A **Buy Me a Coffee** link, in the README and as the manifest's
  `fundingUrl`.

### Changed

- **Star chart graph** now lies beneath the graph instead of over it, so the
  nodes stay crisp, and adds two faint orrery rings. The graph canvas is
  transparent, so an overlay was never needed.

## [1.4.0] - 2026-12-23

### Added

- A dressed **graph view**: the controls panel now reads as a brass
  instrument, with its headings in spaced capitals, hairlines between its
  groups, and colour-group swatches ringed in brass and set into a sunk row.
- **Star chart graph**, an optional ornament that lays a faint night sky and
  a scatter of specks over the graph, so the nodes read as a constellation.
  Off by default, and included in **Illuminated**. Drawn in the stylesheet,
  so nothing is downloaded; it takes no pointer events, so panning, zooming
  and hovering are unaffected. Dropped on a phone and when printing.

## [1.3.1] - 2026-12-22

### Fixed

- Used only the legacy `page-break-*` properties when printing. The newer
  `break-after` / `break-inside` were reported by the directory's linter as
  only partially supported; the pair beside them already did the same job,
  so print behaviour is unchanged.

## [1.3.0] - 2026-12-22

### Added

- **Illumination**, a heavier layer of ornament, all of it off by default:
  manuscript headings set in small capitals between two rules, hairline
  brackets at the corners of a callout, a lozenge closing a blockquote, a
  ruled margin down the page, aged page edges, and gilt table corners.
- An **Illuminated** switch that turns on every ornament in the theme at once.
- A **Larger interface text** switch.

### Changed

- Interface text keeps Obsidian's own sizes and carries more weight instead.
  A serif turns thin at the sizes an interface uses, but enlarging the file
  tree makes it sprawl down the sidebar.
- Ornament is dropped on a phone, where the column is too narrow to carry it,
  and when printing.

## [1.2.0] - 2026-12-22

### Added

- **Style Settings support.** The theme now declares a settings panel: house
  accent, the three fonts, line height and width, the five core colours with
  separate dark and light values, and a switch for each flourish.
- **House accents.** Gryffindor, Slytherin, Ravenclaw and Hufflepuff retune the
  metal while keeping the parchment and oak. Off by default.
- **House callouts**: `gryffindor`, `slytherin`, `ravenclaw` and `hufflepuff`.
- **Flourishes**, all off by default: drop capitals, an ornamental diamond on
  the H1 rule, wax-seal bullets, paper grain drawn as an inline SVG, warmer
  candlelight on the active line, and gilded scrollbars.
- **Plugin styling** for Dataview, Tasks, Kanban, Calendar, Excalidraw,
  Admonition and Templater prompts.
- **Mobile pass**: full-width measure, larger tap targets, smaller headings,
  horizontally scrollable tables, and the paper grain disabled, since it is
  expensive to composite while scrolling.
- **Print stylesheet**: the interface is dropped, ink turns black on white,
  callouts become ruled boxes, headings avoid page breaks, and external links
  carry their address.

## [1.1.1] - 2026-12-14

### Fixed

- Light mode code blocks. The plate was barely distinguishable from the page,
  and comments and punctuation sat at 2.61:1 against it, below the readable
  threshold. The plate now takes the panelling colour, and the syntax hues on
  it are deepened: every one meets AA.

### Added

- Light mode screenshots in the README gallery.

## [1.1.0] - 2026-12-13

### Added

- **Light mode.** Aged paper, iron-gall ink, the same antique gold darkened to
  hold against a light ground, and the house accents deepened to match.

### Changed

- The colour mapping is now shared between the two schemes rather than written
  twice: both are expressed against the same palette names, so a rule that does
  not depend on the ground serves both.
- Raised burgundy and iron-gall blue in dark mode. Both were too dark to read
  against the page as callout titles, at 2.21:1 and 2.51:1; they now pass AA.
- Shadows are built from a dedicated `--hl-shadow` rather than the darkest
  palette entry, which on paper is the page itself and cast no shadow at all.

## [1.0.0] - 2026-12-13

First release. Dark mode only.

### Added

- Hogwarts Library palette: dark oak, parchment, antique gold, with burgundy,
  sage, bronze and iron-gall blue as accents.
- Book typography with a Garamond-class serif stack, old-style figures in prose
  and lining figures in tables and code.
- Headings graded from gold to brass, with ruled H1 and H2 in both reading and
  editing views.
- Callouts restyled as textbook excerpts, with a distinct hue per kind.
- Styling for the file explorer, tabs, window frame, status bar, ribbon,
  command palette, modals, inputs and settings.
- Styling for tables, code blocks, lists, checkboxes, tags, blockquotes,
  embeds, footnotes and properties.
- Graph view and canvas palettes drawn from the theme colours.
- Search and in-document find highlighting in gold.
- Screenshots, and a script to rebuild the 512x288 listing image.

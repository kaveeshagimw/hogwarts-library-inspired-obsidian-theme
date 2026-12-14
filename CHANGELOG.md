# Changelog

All notable changes to this theme are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Mobile pass
- Plugin compatibility pass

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

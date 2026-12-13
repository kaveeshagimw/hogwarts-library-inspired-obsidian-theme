# Hogwarts Library

A dark-academia theme for Obsidian. Dark oak, aged parchment, antique gold.

## Working agreements

- **Never run `git commit`.** Stage changes if useful, then give me the commit
  message to run myself. The same goes for `git push`, tags and releases.
- Don't install the theme into a vault or alter vault contents without asking.

## Layout

| Path | What it is |
| --- | --- |
| `theme.css` | The whole theme. One file, as Obsidian requires. |
| `manifest.json` | Theme metadata. The `name` must match the folder name in `.obsidian/themes/` exactly. |
| `scripts/install.ps1` | Junctions the repo into a vault for live editing. |
| `scripts/check.ps1` | Checks against the theme guidelines. Run before releasing. |
| `scripts/release.ps1` | Bumps the version, tags, pushes. |
| `scripts/screenshot.ps1` | Rebuilds the 512x288 listing image from a capture. |
| `docs/showcase.md` | A note exercising every styled element, for screenshots. |

## How the CSS is organised

`theme.css` is numbered in sections, 01 to 20, listed at the top of the file.

Every colour derives from one palette block at the top (section 01, the
`--hl-*` variables). Retuning the theme means editing that block and nothing
else. Don't hard-code a colour further down — add it to the palette and
reference it.

## Rules Obsidian enforces

These come from the theme guidelines, and the directory's automated review
checks some of them. `scripts/check.ps1` and CI catch them early.

- **No network calls.** Fonts and images must be bundled as data URLs. A theme
  that fetches anything is rejected.
- **No `!important`.** It stops users overriding the theme with snippets.
- **Low-specificity selectors.** Prefer setting a CSS variable over a deep class
  selector; broken selectors are the main maintenance cost as Obsidian changes.
- Colours go under `.theme-dark` / `.theme-light`; everything else under `body`.
  Use `:root` sparingly.
- A theme's `manifest.json` takes `name`, `version`, `minAppVersion`, `author`,
  and optionally `authorUrl` and `fundingUrl`. **`description` is plugin-only.**
- Theme names may not contain the word "Theme", nor "Obsidian" or variants, and
  **cannot be changed once submitted**.

## Releasing

The git tag must equal the `version` in `manifest.json` exactly — Obsidian looks
the release up by that tag and downloads `theme.css` and `manifest.json` from
it. `scripts/release.ps1` keeps the two in step.

Submission is through <https://community.obsidian.md> (sign in, link GitHub,
"Add your theme"), **not** a pull request to `obsidianmd/obsidian-releases`.
Older guides on the web still describe the PR process; they are out of date.

## State

Dark mode only. Light mode is unbuilt — `check.ps1` warns about it, which is
expected until it exists.

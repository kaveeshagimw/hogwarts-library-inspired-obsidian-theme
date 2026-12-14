# Maintaining this theme

Everything you need to run the project yourself: git setup, making changes,
cutting releases, and fixing things when they go wrong.

**Run every command from the repository root**, `D:\Personal Projects\harry-potter-inspired-obsidian-theme`.

---

## 0. Which terminal

Use **PowerShell**, not Command Prompt. The scripts here are PowerShell and
`cmd.exe` cannot run them — it opens them in Notepad instead.

You can tell them apart by the prompt:

| Prompt looks like | What it is | Can run `.\scripts\*.ps1` |
| --- | --- | --- |
| `PS D:\...>` | PowerShell | yes |
| `D:\...>` | Command Prompt | **no** |

To open PowerShell in the right folder: open the project in VS Code, then
`` Ctrl+` ``. Or press `Win+X` and choose Terminal, then `cd` to the project.

**Always type the leading `.\`** — `.\scripts\check.ps1`, never `scripts\check.ps1`.
PowerShell refuses to run a script from the current folder without it. Type
`.\sc` and press `Tab` to autocomplete and avoid typos.

---

## 1. Git identity for this project

Commits are stamped with a name and email. You have **two GitHub accounts**, so
this project pins the right one locally; otherwise commits attribute to the
wrong profile.

| Account | Numeric id | Use for this repo |
| --- | --- | --- |
| `kaveeshagimw` | 187099181 | **yes** — owns this repo |
| `kaveeshagim` | 85221745 | no |

GitHub attributes commits by the **numeric id**, not the username, so the id
must be right or the commit shows the wrong avatar.

### Check what this repo will use

```powershell
git config user.name
git config user.email
```

Expected:

```
Kaveesha
187099181+kaveeshagimw@users.noreply.github.com
```

### Set it (already done, but this is how)

```powershell
git config user.name "Kaveesha"
git config user.email "187099181+kaveeshagimw@users.noreply.github.com"
```

No `--global`. That writes to `.git\config` and applies to this repo only,
overriding whatever your global setting is.

### Finding the right address for another account

```powershell
curl.exe -s https://api.github.com/users/YOUR-USERNAME
```

Read `"id"` from the output, then build:
`<id>+<username>@users.noreply.github.com`

Or copy it from GitHub → **Settings** → **Emails**, under "Keep my email
addresses private". Don't guess the id.

### Why a noreply address

It attributes commits to your GitHub profile without publishing a real inbox in
a public repo. Using a real address means spam scrapers harvest it from the
commit history forever.

---

## 2. Making a change

Edit `theme.css`. If the vault is linked (see §7), saving updates Obsidian
immediately.

Then check what you changed:

```powershell
git status
git diff
```

Stage and commit:

```powershell
git add theme.css
git commit -m "Lighten the gold so links read better on oak"
```

Stage everything instead with `git add -A`.

For a longer message, run `git commit` with no `-m` — it opens an editor. Write
a short summary line, a blank line, then the detail.

Push:

```powershell
git push origin main
```

**Committing does not publish anything.** Commits are local until you push, and
pushing does not release the theme — that is §4.

---

## 3. Before releasing: check

```powershell
.\scripts\check.ps1
```

Verifies the required files, validates `manifest.json`, and looks for remote
assets, `!important` and unbalanced braces.

- `All checks passed` or `No blocking problems` — good to release.
- A `WARN` about no `.theme-light` block is expected until light mode exists.
- Any `FAIL` must be fixed first.

Then test by hand in Obsidian: reading **and** editing view, callouts, tables,
code blocks, nested lists, checkboxes, the command palette, graph view, canvas,
search, and the settings panes.

---

## 4. Cutting a release

Obsidian does **not** install from your repository. It finds the GitHub release
whose tag matches the `version` in `manifest.json`, and downloads `theme.css`
and `manifest.json` from that release. So a release must exist, its tag must
match the manifest exactly, and both files must be attached.

### The normal path

```powershell
.\scripts\release.ps1 -Version 1.0.2 -Push
```

That script:

1. runs `check.ps1` and stops if anything fails
2. refuses to run if the working tree is dirty, or the tag already exists
3. rewrites the `version` in `manifest.json`
4. commits that as `Release 1.0.2`
5. creates the tag and pushes both

GitHub Actions then builds the release and attaches the two files.

### Picking a version number

Semantic versioning, `x.y.z`, no `v` prefix:

| Change | Bump | Example |
| --- | --- | --- |
| A fix, a tweaked colour | patch | 1.0.1 → 1.0.2 |
| A new feature, e.g. light mode | minor | 1.0.2 → 1.1.0 |
| A rework that breaks users' snippets | major | 1.1.0 → 2.0.0 |

**A version can never be reused.** If a release fails, go up, don't retry.

### Confirm it worked

1. Repo → **Actions**. The `Release` run should be green.
2. Repo → **Releases**. The new version should list **`manifest.json` and
   `theme.css`** under Assets.

If those two files are missing, nobody can install the theme.

---

## 5. Publishing to the community directory

Only needed **once**. After that, updates are picked up from new releases.

1. Repo must be **public**: Settings → Danger Zone → Change visibility.
2. Go to <https://community.obsidian.md>, sign in with an Obsidian account
   (separate from GitHub).
3. Link your GitHub account — this proves you own the repo.
4. **Add your theme**. Screenshot path is **relative**: `images/screenshot.png`,
   not a full URL.
5. The entry starts as a **draft**. An automated review runs against your
   latest release.
6. When the review passes, click **Publish**.

If the review reports errors: fix them, cut a **higher** version, then click
**Check for new releases** on the entry.

### Updating later

Just cut a release (§4). The directory picks it up. You never resubmit.

---

## 6. Screenshots

The listing image must be **512x288**.

```powershell
.\scripts\screenshot.ps1
```

That regenerates `images/screenshot.png` from `images/gallery-reading.png`.

To retake the source captures: open `docs/showcase.md` in Obsidian (it
exercises every styled element), switch to Reading view with `Ctrl+E`, capture
with `Win+Shift+S`, save over the `images/gallery-*.png` files, then re-run the
script.

---

## 7. Working on the CSS

Link the repo into a vault so edits apply live:

```powershell
.\scripts\install.ps1
```

It lists your vaults, you pick one, and it creates a junction. Obsidian then
reads straight from the repo — nothing is duplicated.

A brand-new theme only appears after restarting Obsidian (`Ctrl+R`). After
that, edits apply on save.

`Ctrl+Shift+I` opens developer tools to inspect which variable drives an
element.

### Rules Obsidian enforces

- **No network calls.** Fonts and images must be bundled. A theme that fetches
  anything is rejected.
- **No `!important`.** It stops users overriding your theme with snippets.
- **Prefer setting a CSS variable** over a deep class selector. Broken
  selectors are the main maintenance cost as Obsidian changes internally.
- Colours go under `.theme-dark` / `.theme-light`; everything else under `body`.
- Every colour comes from the palette block at the top of `theme.css`. Add new
  colours there rather than hard-coding them further down.

---

## 8. When things go wrong

### "It opened in Notepad"

You are in Command Prompt, or you left off the `.\`. See §0.

### `failed to push ... non-fast-forward`

GitHub has commits you don't. Normally:

```powershell
git pull --rebase origin main
git push origin main
```

If you deliberately rewrote history and mean to replace what's on GitHub:

```powershell
git push --force-with-lease origin main
```

### `! [rejected] ... (stale info)`

`--force-with-lease` can't tell what's on the remote. Refresh and retry:

```powershell
git fetch origin
git push --force-with-lease origin main
```

### The release workflow failed

Open Actions → the failed run → read the step that's red.

`Unexpected UTF-8 BOM` means something rewrote `manifest.json` with a byte-order
mark. Check and strip it:

```powershell
$bytes = [System.IO.File]::ReadAllBytes('manifest.json')
"first 3 bytes: $($bytes[0..2] -join ',')"   # 239,187,191 means a BOM
```

```powershell
$text = [System.IO.File]::ReadAllText('manifest.json')
$utf8NoBom = New-Object System.Text.UTF8Encoding $false
[System.IO.File]::WriteAllText('manifest.json', $text.TrimStart([char]0xFEFF), $utf8NoBom)
```

Then commit the fix and cut a **higher** version.

> Never save `manifest.json` with `Set-Content -Encoding utf8` in Windows
> PowerShell 5.1 — it always adds a BOM. Use `[System.IO.File]::WriteAllText`
> with `UTF8Encoding($false)`, as `release.ps1` now does.

### A release has no assets attached

Means the workflow failed, so Obsidian cannot install that version. Check
Actions for the error, fix it, and cut a **higher** version. Leave the broken
release alone or delete it on GitHub; either way it is superseded.

This happened to `1.0.1`, whose workflow failed on a BOM in `manifest.json`.
`1.0.2` is the first good release.

### Tag points at the wrong commit

```powershell
git tag -d 1.0.2
git push --delete origin 1.0.2
```

Then cut the release again. Deleting a release tag that people may already have
installed is a last resort — prefer going up a version.

### Commits show the wrong GitHub avatar

The email's numeric id belongs to the other account. Fix the config (§1), then
rewrite the existing commits:

```powershell
git filter-branch -f --env-filter @'
export GIT_AUTHOR_NAME="Kaveesha"
export GIT_AUTHOR_EMAIL="187099181+kaveeshagimw@users.noreply.github.com"
export GIT_COMMITTER_NAME="Kaveesha"
export GIT_COMMITTER_EMAIL="187099181+kaveeshagimw@users.noreply.github.com"
'@ --tag-name-filter cat -- --all
```

Then clear the backups it leaves behind, and force-push:

```powershell
git for-each-ref --format='%(refname)' refs/original | ForEach-Object { git update-ref -d $_ }
git reflog expire --expire=now --all
git gc --prune=now
git push --force-with-lease origin main
git push --force origin --tags
```

**This rewrites history.** Only do it on a repo nobody else has cloned.

### Undoing a commit

Not yet pushed — keep the changes, drop the commit:

```powershell
git reset --soft HEAD~1
```

Already pushed — the safe way is a new commit that reverses it:

```powershell
git revert HEAD
git push origin main
```

Before erasing any commit, check whether it is already on GitHub:

```powershell
git status -sb      # look for "ahead"/"behind"
```

Erasing a pushed commit leaves you diverged and blocks the next push.

---

## Quick reference

```powershell
# daily
git status                              # what changed
git add -A                              # stage everything
git commit -m "message"                 # commit
git push origin main                    # send to GitHub

# before a release
.\scripts\check.ps1                     # guideline checks
.\scripts\release.ps1 -Version 1.0.2 -Push

# other
.\scripts\install.ps1                   # link into a vault
.\scripts\screenshot.ps1                # rebuild the 512x288 image
git log --oneline                       # recent commits
git log --format='%h %an <%ae> %s'      # who authored what
git tag -l                              # tags
```

| Where | What |
| --- | --- |
| Repo → Actions | Did the release build? |
| Repo → Releases | Are `theme.css` and `manifest.json` attached? |
| <https://community.obsidian.md> | Review status, Publish button |

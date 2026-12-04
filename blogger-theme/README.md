# illuminismo.net — Blogger theme, versioned

`theme.xml` is the theme of www.illuminismo.net (Blogger → Theme → Edit HTML).
Each change to the main page is one commit here, so every version can be compared and restored.

## How a change is made
1. Copy the live theme (Theme → Edit HTML, or Theme → ⋯ → Backup) and compare it with `theme.xml`.
   If they differ, commit the live copy first ("live snapshot YYYY-MM-DD"), so nothing made in Blogger is lost.
2. Edit `theme.xml`, commit with a one-line description and the new version in `CHANGELOG.md`.
3. Paste it into Blogger (Edit HTML → Save) and check the page.

## Restore an older version
`git log -- blogger-theme/theme.xml`, then `git show <commit>:blogger-theme/theme.xml` → paste into Blogger → Save.

Note: this folder is public (it is part of illuminismo.github.io). The theme holds nothing private; the AdSense ID it contains is public on every page anyway.

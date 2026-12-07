# Tasks

## 1. Nesting check (first, in throwaway vaults)

- [ ] 1.1 Create two scratch client vaults from the template, each with a proposed decision of the same file name, and a scratch outer vault with both as submodules under `clients/`. Verify Obsidian opens the outer vault and shows both client folders
- [ ] 1.2 Add a draft decisions view with `file.inFolder(this.file.folder)` to each client's `index.md`. Verify that, inside the outer vault, each home page lists only its own decision
- [ ] 1.3 Open one client vault on its own. Verify its home page lists its decision (the root-folder case). If it lists nothing or errors, record the fallback decision (`client` property) and stop to raise a follow-up change
- [ ] 1.4 Create a link from a handoff to a decision while nested, then open the client vault alone. Verify the link opens the same decision; then repeat in the opposite direction
- [ ] 1.5 Record the results (Obsidian version, pass/fail per check) in the template repo's README under "Tested with"

## 2. Views

- [ ] 2.1 Write `views/handoffs.base` (type `handoff`, scoped, newest first, columns note/author/repo/created). Verify with two dated handoffs that the newer one is listed first
- [ ] 2.2 Write `views/decisions.base` (type `decision`, `status == "proposed"`, scoped, columns number/note/related/status). Verify that setting a decision to `accepted` or `rejected` removes it from the view
- [ ] 2.3 Write `views/specs.base` (type `spec`, `stage != "archived"`, scoped, columns note/repo/change/stage). Verify that an archived spec disappears

## 3. Home page

- [ ] 3.1 Embed the three views in `index.md` of the template repo. Verify all three render in a vault opened on its own
- [ ] 3.2 Re-run check 1.2 with the final view files. Verify each nested client's home page shows only its own notes in all three views

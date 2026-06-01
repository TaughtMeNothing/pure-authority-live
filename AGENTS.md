# AGENTS.md

## Cursor Cloud specific instructions

This repository (`pure-authority-live`) is the **production static output** of [Pure Authority](https://pureauthority.com/) (Astro v6.3.1 build). It contains prebuilt HTML/CSS/assets only—there is no `package.json`, source tree, lint config, or test suite in this workspace.

### Running the site locally

Serve from the repository root so absolute paths (`/_astro/...`, `/build-guides/`, etc.) resolve correctly. Do not open `index.html` via `file://`.

```bash
cd /workspace
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080/`. Alternative: `npx --yes serve -l 8080` (Node is available on the VM).

For a long-lived dev session, run the server in a tmux session (e.g. `pure-authority-static`) so it survives background agent shells.

### Routes to smoke-test

| Path | Purpose |
|------|---------|
| `/` | Home + section previews |
| `/build-guides/` | Build guide index |
| `/pk-loadouts/` | PK / loadout index |
| `/tools/` | Tools placeholders |

Also verify `/_astro/ContentCard.B1ZFDfPm.css` returns 200 when checking assets.

### Lint, test, and build

Not applicable in this repo. Those workflows live in the separate Astro **source** repository that produces this deploy artifact.

### External dependencies

Pages optionally load **Google Fonts** (Cinzel, DM Sans). The site remains usable offline with system font fallbacks. No database, API, or auth services are required.

### Editing content

To change site structure or components, work in the Astro source project, run `astro build`, and publish the `dist/` output here—not by editing generated HTML in place unless doing an emergency hotfix.

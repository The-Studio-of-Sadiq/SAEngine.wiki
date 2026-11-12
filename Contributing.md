# Contributing

SAEngine is free software under the GNU AGPL-3.0-only. Contributions are welcome.

## What is where

| Folder | What it is |
| --- | --- |
| `workbench/` | The application: a VS Code (Code - OSS) build. SAEngine's own code is in `src/vs/workbench/contrib/saengine*`, `services/saengine*` and `src/vs/platform/saengine` |
| `python/` | The engine: the `saengine` Python package (analysis with OpenSeesPy, design, drawings, BOQ, report, code packs), its tests and the verification pack |
| `packages/` | The 3D viewers and the CAD editor used in the app |
| `scripts/` | Building the setup, signing, release and CI helpers |
| `docs/` | The manual, the command line, collaboration, code packs, engineering decisions |

## Branches

- `main` — releases.
- `beta` — the work towards the next release. Pull requests go here.
- `gh-pages` — the website.

## Making a change

1. Branch from `beta`; one change per branch.
2. Keep to the house rules:
   - **No code in the engine knows which building code is in use**: values, methods and clause
     texts come from [[Code Packs|code packs]].
   - **One feature, one place**: other parts link to it instead of copying it.
   - **Reuse proven open-source tools** instead of building editors, terminals or viewers.
   - The repository is public: no client data, secrets or code texts copied from standards.
3. Run the checks for what you changed: `ruff` and `pytest` in `python/`, `eslint` and the type
   check in `workbench/`.
4. Open a pull request into `beta`, with screenshots for anything you see. CI runs the workbench
   checks, six Python test groups and the verification pack.

## Building the app

On Windows, from PowerShell in the repository:

```powershell
.\scripts\build-installer.ps1 -SkipPython -SkipSetup   # the app only, about 15 minutes
.\scripts\build-installer.ps1                         # the full setup
```

Third-party programs (EnergyPlus, LibreCAD, LibreDWG) are downloaded by
`scripts/ci/fetch_pinned.py`, which checks each file's SHA-256 against its pin.

Decisions and their reasons are recorded in
[docs/engineering-decisions.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/engineering-decisions.md).

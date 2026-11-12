# Installing

SAEngine runs on **Windows 10 and 11, 64-bit**. The setup is per user: no administrator rights,
and nothing else to install (it brings its own Python, analysis engine and viewers).

## Steps

1. Download `SAEngine-x64-user-setup-<version>.exe` from
   [Releases](https://github.com/The-Studio-of-Sadiq/SAEngine/releases), with its `.sha256` file.
2. Check the download: in PowerShell, `Get-FileHash .\SAEngine-x64-user-setup-<version>.exe`
   must match the `.sha256` file.
3. Run the setup. The pre-alpha setup is **not code-signed** yet, so Windows SmartScreen says
   *"Windows protected your PC"*: choose **More info › Run anyway**. On a PC with **Smart App
   Control** turned on, Windows blocks unsigned setups altogether; signing is planned.
4. Accept the licence (GNU AGPL-3.0) and keep the default folder
   (`%LOCALAPPDATA%\Programs\SAEngine`).

To upgrade, run the new setup over the old one; your projects and settings stay.

## Components

| Type | Installs |
| --- | --- |
| **Full** (default) | everything below |
| **Compact** | SAEngine only |
| **Custom** | SAEngine and the components you tick |

| Component | What it adds | Without it |
| --- | --- | --- |
| SAEngine (always) | the program, the analysis engine (OpenSees), IFC, all MEP disciplines, BNBC 2020 | — |
| Energy simulation | EnergyPlus 26.2.0 for HVAC cooling loads | SAEngine's own estimate of the loads |
| CAD editor | LibreCAD 2.2.1.6 to edit the DXF drawings | drawings open in your usual DXF program |
| DWG import | LibreDWG 0.14 to read DWG files | DWG underlays must be saved as DXF first |

LibreCAD and LibreDWG are separate GPL programs shipped beside SAEngine, never linked into it.

## For IT: unattended install

```bat
SAEngine-x64-user-setup-<version>.exe /VERYSILENT /NORESTART /MERGETASKS="!runcode"
```

Add `/TYPE=compact`, `/COMPONENTS="energyplus,librecad"` or `/DIR="<folder>"` as needed, and
`/MERGETASKS="addtopath"` to put the `saengine` command on the PATH (see
[[Command Line and SDK]]).

More detail: [docs/install](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/install/README.md).

# Status and Roadmap

The latest release is **Alpha 3** (0.0.52, 25 Nov 2026). Work towards the next one is on the
`beta` branch, and every task is on the [SAEngine project board](https://github.com/orgs/The-Studio-of-Sadiq/projects/8).
What changed in each release is in the
[changelog](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/CHANGELOG.md).

"Built" means the feature exists in the program. "Verified" means it is checked against hand
calculations or published examples. Most of SAEngine is built; much of it is not yet verified.
The verification pack passed 101 of its 102 cases on 0.0.52.

| Area | Status | Notes |
| --- | --- | --- |
| Reinforced concrete buildings, end to end | Built, in testing | Soil, model, loads, linear, modal and response spectrum analysis, design, drawings, BOQ, report |
| Slabs and foundations | Built, in testing | Punching, cracked long-term deflection and crack widths of shell slabs (in `beta`); footings, rafts, piles and pile caps. No post-tensioned slab design yet |
| Modelling | Built, in testing | Rotated, radial and angled grid systems, user-defined load patterns, member end releases and point springs (all in `beta`, after Alpha 3) |
| Advanced analysis | Built, untested | Pushover, time history, P-delta, construction stages, isolators and dampers, moving loads |
| Steel design | Partial | Member checks; no automatic sizing or full section databases yet |
| MEP | Coordination grade | Plumbing with RC tanks, HVAC loads with EnergyPlus, fire; electrical boards, cable sizing, voltage drop and short circuit |
| Architecture layer | Started | Walls, doors, windows, rooms and IFC; DWG import, room loads and drawings next |
| Floor plan CAD | Built | AutoCAD-style 2D drafting on every storey |
| Working together | Built | Office copy, sync, locks, presence, live co-editing |
| AI assistant | Built | Builds, runs and changes a project from the title-bar chat, with your consent and every change shown first |
| User manual | Updated for Alpha 3 | [docs/manual](https://github.com/The-Studio-of-Sadiq/SAEngine/tree/beta/docs/manual) and its PDF |

## Next, in order

1. **Close the gaps of the [feature parity matrix](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/parity-matrix.md)**
   — 348 features compared with ETABS, SAP2000, STAAD.Pro, SAFE, Robot, Revit, AutoCAD and MEP
   tools: 154 verified, 160 built but untested, 20 partial, 8 missing, 6 out of scope by
   decision. First: verifying what is built, starting with the new grid systems, load patterns,
   end releases and slab deflection.
2. **Depth tests** — verification examples for every advanced analysis, large models, installer
   tests, three engineers co-editing.
3. **The next alpha** from `beta`, with the setup built and smoke-tested on GitHub Actions.

Languages (Bangla and others) come after the features are complete.

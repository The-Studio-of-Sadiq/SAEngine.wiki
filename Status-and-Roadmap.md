# Status and Roadmap

The latest release is **Pre-Alpha 9** (0.0.48). Work towards the next one is on the `beta` branch,
and every task is on the [SAEngine project board](https://github.com/orgs/The-Studio-of-Sadiq/projects/8).

"Built" means the feature exists in the program. "Verified" means it is checked against hand
calculations or published examples. Most of SAEngine is built; much of it is not yet verified.

| Area | Status | Notes |
| --- | --- | --- |
| Reinforced concrete buildings, end to end | Built, in testing | Soil, model, loads, linear, modal and response spectrum analysis, design, drawings, BOQ, report |
| Slabs and foundations | Built, in testing | Punching, deflection, cracking; footings, rafts, piles and pile caps. No post-tensioned slab design yet |
| Advanced analysis | Built, untested | Pushover, time history, P-delta, construction stages, isolators and dampers, moving loads |
| Steel design | Partial | Member checks; no automatic sizing or full section databases yet |
| MEP | Coordination grade | Plumbing with RC tanks, HVAC loads with EnergyPlus, fire; electrical is load-based only |
| Architecture layer | Started | Walls, doors, windows, rooms and IFC; DWG import, room loads and drawings next |
| Working together | Built | Office copy, sync, locks, presence, live co-editing |
| AI assistant | Planned | A whole project from one prompt, with your consent |

## Next, in order

1. **Shared editing actions and terminal commands** (in progress) — every editing action as a
   command, so a project can be driven from the terminal, a script or the AI.
2. **AI assistant** — in the title-bar chat, on the same actions; Copilot sign-in or your own key.
3. **Close the gaps of the [feature parity matrix](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/parity-matrix.md)**
   — 341 features compared with ETABS, SAP2000, STAAD.Pro, SAFE, Robot, Revit, AutoCAD and MEP
   tools: 119 verified, 152 built but untested, 41 partial, 22 missing. First: skewed grids,
   user-defined load cases, long-term slab deflection, and verifying what is built.
4. **Depth tests** — verification examples for every advanced analysis, large models, installer
   tests, three engineers co-editing.

Languages (Bangla and others) come after the features are complete.

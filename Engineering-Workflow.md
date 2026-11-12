# Engineering Workflow

A project goes through six stages. The stage bar shows where each one stands, and **Run All**
brings every stage up to date in order. The project's eleven parts (the numbered list in the
sidebar) belong to these stages.

| Stage | Parts | What you do there | Manual |
| --- | --- | --- | --- |
| **Site & Soil** | 1 Soil Report, 2 Project Settings | Boreholes with SPT and lab tests, the site class and bearing capacity, the site on a map; the code pack, site conditions, load cases and combinations | [Soil](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/01-soil-report.md), [Settings](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/02-project-settings.md) |
| **Model** | 3 Materials, 4 Objects, 5 Floor Plan, 6 BIM | Concrete and steel grades, section types and reinforcement, grids and storeys, columns, beams, walls and slabs on the plan, typical floors, the 3D building | [Floor Plan](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/05-floor-plan.md) |
| **Loads** | 2, 5, 7 MEP | Dead, live, wind and seismic loads from the code pack; line, point and area loads; MEP equipment and tank loads | [Settings](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/02-project-settings.md), [MEP](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/07-mep.md) |
| **Analysis** | 8 FEM | The finite element model (OpenSees): static, modal and response spectrum analysis, results on the model and in tables | [FEM](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/08-fem.md) |
| **Design** | 8 FEM, 9 Substructure | Member design with every value traced to its clause, the design proposal and **Design Reinforcement**; footings, rafts, piles and pile caps | [FEM](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/08-fem.md), [Substructure](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/09-substructure.md) |
| **Drawings · BOQ · Report** | 10 BOQ, 11 Exports | Detailed drawings (DXF/DWG), the bill of quantities (cement in kg and bags, sand and stone in cft), the calculation report, IFC | [BOQ](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/10-boq.md), [Exports](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/11-exports.md) |

## Good to know

- **Run All never writes reinforcement by itself.** When members fail design, the Design step
  stops with a **Design Reinforcement** button: you decide.
- **Out of date** means an earlier stage changed after this one ran; Run All brings it back.
- **Versions** keep every stage's files; restore any earlier state from Project › Versions.
- Values come from the project's [[Code Packs|code pack]], never from SAEngine itself.

# Getting Started

## The start page

When no project is open, SAEngine shows the start page:

- **New Project...** — the one way to start a project (see below).
- **Open Project...** — a project folder you already have.
- **Open Sample Project...** — a small frame to look around in.
- **Import from ETABS, STAAD or SAP2000...** — another program's model as a new project.
- **Recent Projects** on the right.

## Your first project

**New Project...** opens a wizard with three steps:

1. **Project** — the name and the folder.
2. **Site and Use** — where the building is and what it is for (this sets the code values such
   as wind and seismic zones and live loads).
3. **Grid and Storeys** — the grid lines and the storey heights. Choose to start from the grid
   and storeys (columns, beams, walls, slabs and footings on every storey with preliminary
   sizes), from a template, or from an empty project.

SAEngine blocks values that cannot be right (a 50 mm grid spacing, a 0.8 m storey) and says why.

## The window

- **Stage bar** (top): Site & Soil › Model › Loads › Analysis › Design › Drawings · BOQ · Report.
  Each stage shows done, in progress, out of date or failing; click one to open it.
- **Project sidebar** (left): the project's parts, numbered 1 to 11, with their state.
- **Model view** (centre): the floor plan, the 3D model or the analysis results.
- **Properties** (right): whatever you selected, ready to edit.
- **Tables** (bottom): members and storeys as tables; **Progress** shows running jobs.
- **Run All** (title bar): derives the analysis model, analyses, designs members and foundations,
  checks MEP, measures the BOQ and builds the report.

Selecting something anywhere (plan, table, model explorer) selects it everywhere.

## Next

Follow the [[Engineering Workflow]] stage by stage, or open the sample project and press
**Run All** to see every stage filled in.

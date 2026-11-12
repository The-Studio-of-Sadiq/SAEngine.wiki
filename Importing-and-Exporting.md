# Importing and Exporting

## Bring a model in

- **ETABS (.e2k), STAAD.Pro (.std) and SAP2000 (.s2k)**: start page › *Import from ETABS, STAAD
  or SAP2000...* makes a new SAEngine project from the model, with a report of what was
  converted and what was not.
  See [docs/manual/12-importing.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/manual/12-importing.md).
- **IFC** from Revit or ArchiCAD: as a linked reference in 3D, or adopted into the architecture
  layer.
- **DWG and DXF** plans as underlays on the floor plan (DWG needs the DWG import component).

## Take results out

- **Drawings** as DXF (open in LibreCAD or AutoCAD), with SAEngine's layer standard.
- **Calculation report** with every check and its clause.
- **BOQ** as a table and CSV.
- **IFC** of the structure, the architecture layer and MEP.
- **Tables** (members, storeys, results) to Excel.
- **Project archive** (`.civil`): the whole project in one file, to send or keep.

More: [docs/exchange.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/exchange.md),
[docs/import.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/import.md).

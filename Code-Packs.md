# Code Packs

SAEngine does not have a building code built in. A **code pack** gives the values, the methods
and the clause texts for one code, and the engine reads them from the pack. That keeps every
number traceable and lets an office add the code it works to.

- **BNBC 2020** (Bangladesh) is the default pack.
- Other packs cover ACI 318 / ASCE 7, the Eurocodes, the Indian standards and more regional
  codes; choose one in **2 Project Settings**.
- Each value carries its citation (part, section, page). Values that have not yet been checked
  against the code text are marked **verify** in the pack and in the results.
- A pack can extend another (a national annex on top of a base code) and can be installed from
  the packages page.

## For pack authors

Packs are data first: JSON files with an `extends` chain. Optional Python hooks run only when
the pack is trusted. See
[docs/code-packs.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/code-packs.md)
and [docs/packages.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/packages.md).

Code texts are copyrighted: packs cite and paraphrase them, they never copy them.

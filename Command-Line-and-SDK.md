# Command Line and SDK

## The `saengine` command

`saengine` does what the app does, without the window: it checks a project, runs **Run All**,
exports drawings and models, archives a project as `.civil` and keeps its versions. It reads and
writes the same files, so the app shows the results as current afterwards.

Tick *Add the saengine command to PATH* in the setup (or install with
`/MERGETASKS="addtopath"`), open a new terminal, then for example:

```console
> saengine --version
> saengine run-all "C:\Projects\Tower A"
> saengine check "C:\Projects\Tower A"
```

`saengine check` exits with code 1 when a design, foundation or MEP check fails, so it can stop a
change in continuous integration.

Full reference: [docs/cli.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/cli.md).

## Python SDK

The engine is a Python package (`saengine`); the SDK reference and examples are in
[docs/sdk](https://github.com/The-Studio-of-Sadiq/SAEngine/tree/beta/docs/sdk).

## Coming

Every editing action of the app (members, storeys, grids, loads, applying reinforcement) as a
command, so a whole project can be built and changed from the terminal. The AI assistant will use
the same actions.

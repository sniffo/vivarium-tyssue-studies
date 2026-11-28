# vivarium-tyssue-studies

Studies and investigations built on the **[vivarium-tyssue](https://github.com/vivarium-collective/vivarium-tyssue)**
vertex-model engine — a process-bigraph wrapper around the `tyssue` epithelial
vertex-mechanics simulator.

This repository is the **research workspace**: its `study.yaml` /
`investigation.yaml` specs pin the `vivarium-tyssue` simulator (see
`[tool.uv.sources]` in `pyproject.toml` and each study's `simulator:` block) and
compose it into investigations. The simulator itself — the `vivarium_tyssue`
Python package, its Processes/Steps, and the Rust kernels — lives in the
[vivarium-tyssue](https://github.com/vivarium-collective/vivarium-tyssue) repo and
is installed as a pinned dependency here.

> Split out of `vivarium-tyssue` so the engine can be reused lean by downstream
> repos while the studies evolve independently (the inverted sim/studies split —
> same pattern as `viva-munk` / `viva-munk-studies`).

## Layout
- `workspace/studies/` — the studies (e.g. `lumen-liftoff`).
- `workspace/investigations/` — the investigations (e.g. `monolayer-liftoff`).
- `workspace.yaml` — workspace config (the `layout:` map relocates research dirs under `workspace/`).

## Run it
Open the workspace in the dashboard:

```bash
uv run vivarium-workbench serve --workspace .
```

The engine is pinned in `pyproject.toml`; bump the `vivarium-tyssue` ref (and each
study's `simulator.ref`) to pull a newer engine release.

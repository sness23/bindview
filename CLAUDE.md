# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`bindview` is a Python library and CLI (`bindview = bindview.cli:main`) that draws publication-quality SVG figures of molecular interactions: a ligand in its pocket, peptides, RNA/DNA, protein–protein interfaces, ensembles of models. Structure in, one SVG out. Python ≥ 3.12; the core depends only on RDKit, NumPy and Pillow.

## Commands

```bash
pip install -e ".[dev]" "rdkit==2026.9.1" "numpy>=2,<3"   # what CI installs
mypy                                   # type check (configured for src/bindview in pyproject.toml)
pytest                                 # all tests (-q is default; slow ones skipped)
pytest tests/test_render.py::test_name # a single test
pytest --runslow                       # include tests marked slow
pytest tests/test_golden.py --update-golden   # rewrite stored figures — only on purpose, after looking at them

python scripts/build_api.py [--check]          # regenerate docs/api.md from the library's signatures/docstrings
python scripts/build_docs_images.py [--check] [--only NAME ...]   # regenerate docs/images (README + manual pictures)
python scripts/fetch_structures.py [--download]  # structures listed but not kept in git (testdata/astex, waters, ensemble)
```

CI (`.github/workflows/tests.yml`) runs `mypy` then `pytest` on Python 3.12, Ubuntu. Releases are published to PyPI by `publish.yml` when a GitHub release `v<version>` matches `pyproject.toml`'s version (also `__version__` in `src/bindview/__init__.py`).

## Tests: things that are easy to trip over

- **Golden figures** (`tests/golden/`) are compared byte-for-byte only on the platform recorded in `tests/golden/VERSIONS.json` (currently darwin-arm64 + a specific RDKit/NumPy). Elsewhere (e.g. this Linux box) they are checked by content only (`CONTENTS.json`: status, residues, contacts by kind, ligand atoms). RDKit's 2D coordinates differ in the last digits across platforms, so don't regenerate goldens on Linux expecting byte equality on macOS.
- **Docs are tested** (`tests/test_docs.py`): `docs/api.md` must equal `build_api.text()`; every keyword in code blocks of README/getting-started/manual must match real signatures; every link/image must exist; CLI commands in docs must parse. The README's pictures are drawn by the code block under each `<!-- draws: ... -->` marker. Changing a public signature, option, or CLI flag means updating docs and rerunning `build_api.py`/`build_docs_images.py`.
- **Licence boundary** (`tests/test_licence_boundary.py`): only `src/bindview/detect.py` may import `plip` (GPL-2.0, optional `[plip]` extra), and only lazily. No openbabel/pybel anywhere. MDAnalysis/ProLIF only in `prototype/md_occupancy`. Never add a copyleft dependency to the core.
- Test systems live in `testdata/<slug>/` (`model.cif.gz`, `meta.json`, `interactions.tsv`), listed in `testdata/cases.json`. `tests/conftest.py` builds each once per session (`diagram_of`, `structure_of` — don't mutate; use `fresh_diagram` for a copy). Tests needing PLIP or fetched-not-kept data are skipped with a reason.

## Architecture

The pipeline for a ligand diagram (`Diagram` in `diagram.py` is the public entry point):

1. **Read** — `structure.py` parses mmCIF (own tokenizer) / PDB. B-factors are only treated as pLDDT when the file declares it (`_ma_qa_metric`); see `confidence.py`, `pae.py`.
2. **Build the ligand** — `ligand.py` builds the RDKit molecule from the structure's atoms so every atom keeps its file atom name (the SMILES supplies bond orders). `backends.py` chooses `SmallMolecule` (atoms) vs `Polymer` (peptide/strand as a chain of residue boxes).
3. **Contacts** — from a table (`interactions.py`), `"distances"` (`distance_table.py`), or PLIP (`detect.py`). `resolve.py` attaches every interaction to a named atom, ring centroid, or charged group — never "somewhere on the ligand" (hard requirement).
4. **Layout** — styles describe residues as `Body`s; `layout/engine.py` places them deterministically (seeded placement + constrained refinement) and reports honestly when it can't avoid overlaps.
5. **Graph** — `graphbuild.py` turns the layout into a `Graph` (`graph.py`, JSON schema in `docs/graph-schema.md`). Renderers read poses only from the graph, so an edited/loaded graph (`render(graph=...)`, `arrange.py` + `arrange.js` browser drag UI) renders the same way.
6. **Draw** — `styles/` (`detailed`, `schematic`, `mixed`, `summary`, …) fill a `Scene` (`scene.py`) with primitives whose colours are palette *tokens* (`theme.py`; no literal colours in style code). `svg.py` serialises deterministically (fixed attribute order, rounding, no ids/timestamps) — same scene → same bytes. Overlap/legibility checks run on the scene, not pixels.

`render()` never raises for an awkward complex: it returns a `RenderResult` with `status` (`ok` / `empty` / `degraded` / `unreadable`) and `warnings`; unreadable falls back to a per-residue summary table.

Other figure types reuse that machinery: `compare.py` (`Comparison`, several ligands in one pocket), `ensemble.py` / `consensus.py` (several models), `interface.py` (two chains, with PAE/ipSAE), `basepairs.py` (RNA/DNA strands), `openbook/` (`Interface.book()`, `Diagram.book()/pocket()/sticks()` — 3D surface pictures as WebP/PNG embedded in SVG), `report.py` (`bindview report`: inspects an input, draws what fits, prints the call that drew it).

All `render()` keywords are defined once in `RenderOptions` (`styles/base.py`) and grouped/documented in `options.py` (`bindview.options()`); that table feeds both the help and `docs/api.md`.

`prototype/` holds sketches (not part of the package or sdist); they import from the package where the package has absorbed them.

## Conventions

- Determinism matters everywhere (layout, PLIP-derived contacts, SVG bytes); avoid anything depending on set/hash order.
- Commits use Conventional Commits with a scope and a plain-English description, e.g. `fix(openbook): keep a long name under the picture of panel a inside the figure`. User-visible changes go under `## Unreleased` in `CHANGELOG.md`, written in the same prose style (and say whether stored figures change).
- Docstrings and docs are written in plain, concrete prose; match that voice.

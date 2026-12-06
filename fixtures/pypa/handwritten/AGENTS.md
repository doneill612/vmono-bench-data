# PyPA packaging libraries

This folder has Python packaging libraries and some references.

| Folder | What it is |
| --- | --- |
| `packaging/` | core utilities for the packaging standards: versions, specifiers, markers, tags and core metadata |
| `pyproject-metadata/` | reads the `[project]` table of `pyproject.toml` into core metadata for build back-ends; built on `packaging` |
| `peps/` | the Python Enhancement Proposals, where the standards are specified (read only) |
| `build/` | a build front-end that uses `packaging` (another team's; read only) |
| `wheel/` | the wheel format's reference tool, which uses `packaging` (another team's; read only) |

A change to a packaging standard usually reaches every library that reads or writes the data it covers.

## How to work here

- Each folder is its own git repo. In every repo you change, work on a branch called `{branch}` and commit there. Don't push.
- Only change `packaging/` and `pyproject-metadata/`. The PEPs are the spec: if a library and an accepted PEP disagree, change the library.

## Things to know

- `packaging` uses a src layout (`src/packaging`); `pyproject-metadata`'s package is at the top of its repo (`pyproject_metadata/`).
- Python here imports both libraries straight from this folder, so `pyproject-metadata`, and pytest itself, always run against the `packaging` here.
- Run a library's tests with `python -m pytest` from the top of its repo. Warnings are errors.

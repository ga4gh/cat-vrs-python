# AGENTS.md

## Project overview

This repository implements GA4GH Categorical Variation Representation
(Cat-VRS) as Python Pydantic models. This branch implements Cat-VRS 1.1.1.
The `main` branch implements Cat-VRS 1.0.0. Use the specification
pinned in `submodules/cat_vrs` as the source of truth for the current branch.

## Setup

Use Python 3.12 for development. From the repository root, run these
commands for a fresh checkout (see [development setup](README.md#installing-for-development)).

```sh
git submodule update --init --recursive
make devready
source venv/3.12/bin/activate
pre-commit install
```

After switching branches, run `git submodule status --recursive`. A leading
`-` means a submodule is uninitialized. A leading `+` means its checkout
differs from the pinned commit. Check for local changes with
`git -C submodules/cat_vrs status --short` before updating an existing
checkout. Preserve local work and rerun the submodule update command above
to restore the pin when safe.

## Repository layout

Start with [`__init__.py`](src/ga4gh/cat_vrs/__init__.py) for public exports.
The two model modules follow the upstream schema definitions.

| Python path under `src/ga4gh/cat_vrs/` | YAML under `submodules/cat_vrs/schema/cat-vrs/` |
| --- | --- |
| `models.py` | `cat-vrs-source.yaml` |
| `recipes.py` | `recipes-source.yaml` |

`models.py` defines `CategoricalVariant`, the `Constraint` root model, and
individual constraint types. Recipes subclass `CategoricalVariant` and
restrict which combinations of constraints are valid.
These include `FunctionVariant` and `GeneFusion`.

[relations.py](src/ga4gh/cat_vrs/relations.py) defines the relation codes,
system URIs, and reusable `MappableConcept` constants used by recipe validators.

[metadata.py](src/ga4gh/cat_vrs/metadata.py) supplies `CatVRSMetadataMixin`.
[version.py](src/ga4gh/cat_vrs/version.py) defines the specification version
(`CATVRS_VERSION`). The installed Python package has its own `__version__`.

Cat-VRS builds on `ga4gh.core` and `ga4gh.vrs`. Check those packages for
existing types before defining new ones. See [pyproject.toml](pyproject.toml)
for the dependency versions this branch supports.

## Specification sources

Treat [the pinned specification](submodules/cat_vrs) as read-only. Change
the pin only when explicitly requested.

Under `submodules/cat_vrs/schema/cat-vrs/`, use the source YAML to determine
what each model represents and which fields it allows. Generated JSON
Schema files in `json/` have no file extension, for example
`json/CategoricalVariant` and `json/CanonicalAllele`.
See [upstream examples](submodules/cat_vrs/examples/yaml) for sample records.

## Model changes

- Compare the Python implementation with the pinned YAML, generated schemas,
  and examples. If they disagree, explain the discrepancy and identify
  whether the fix belongs here or upstream.
- Preserve field names and serialized structure. When changing a constraint,
  check the `type` discriminator in `Constraint.root` and verify that serialized
  constraints have no extra `root` key.
- For recipe changes, check constraint types and counts as well as required
  relations. Reuse the constants in `relations.py` and check both the code
  and system of each required relation.
- Add regression tests in [test_cat_vrs_models.py](tests/validation/test_cat_vrs_models.py)
  for valid and invalid inputs. Check serialized output as well as validation.
  [test_cat_vrs_schema.py](tests/validation/test_cat_vrs_schema.py) checks
  model coverage, field names, required fields, and descriptions against
  the pinned schemas.
- Check model maturity and abstract status against the generated schemas.
  [test_model_metadata.py](tests/validation/test_model_metadata.py) checks
  model metadata and the specification version.
- Keep code compatible with Python 3.10 and later as specified in `pyproject.toml`.

## Testing and linting

Run these commands from the repository root with the environment activated.

| Command | Purpose |
| --- | --- |
| `pytest tests/validation` | Check models, recipes, schemas, and metadata |
| `make test` | Run the full suite |
| `ruff format --check` | Check formatting without editing files |
| `ruff check` | Check lint rules without editing files |

# AGENTS.md

`soso` converts scientific metadata records (EML, SPASE) into Science On Schema.Org (SOSO) JSON-LD via a Strategy Pattern (`StrategyInterface` -> `soso.strategies.<name>` -> `soso.main.convert`).

## Context pointers

- **Strategy & SSSOM mapping**: read `docs/source/dev/design.rst` when adding a conversion strategy, editing `.sssom.*` files, or choosing SSSOM predicates; use `src/soso/strategies/eml/` as the reference implementation.
- **Strategy test contract**: read `tests/test_strategies.py` (module docstring) and `tests/conftest.py` when wiring, parametrizing, or skipping strategy tests.
- **Maintainer & PR workflow**: read `docs/source/dev/maintaining.rst` when reviewing PRs, managing branches/releases, or tracking upstream SOSO changes.
- **Issue & PR templates**: read `docs/source/dev/contributing.rst` and `.github/ISSUE_TEMPLATE/` when filing bugs, feature requests, or upstream PRs.

## Verification loop

Run `uv sync --extra dev` once in a fresh checkout (dev tools live in optional-dependencies), then run all four checks before reporting code or documentation work done:

1. `uv run ruff format src/ tests/`
2. `uv run ruff check src/ tests/`
3. `uv run pytest` (use `-m "not internet_required"` only when offline, and report the skipped tests)
4. `uv run make --directory=docs clean html`

Done means every check exits 0, every intentional conversion-output change has its snapshot diff inspected and updated, and `uv.lock` remains untracked.

## Code & strategy invariants

- **Null hygiene**: pass every strategy `get_*` return value through `soso.utilities.delete_null_values` so empty strings, empty containers, and `@type`-only dicts collapse to `None`.
- **MIME types**: resolve filename-based MIME lookups through `soso.utilities.guess_mime_type_with_fallback` (bundled `src/soso/data/mime.types`) for cross-platform consistency.
- **Schema versioning**: parse the source schema version into `self.schema_version` (`None` on empty records) and branch on it for version-specific rules.
- **SSSOM fidelity**: implement only `skos:exactMatch` mappings, or `skos:narrowMatch` / `skos:broadMatch` mappings transformed to exact equivalence. Keep narrow/broad predicates unchanged in `.sssom.tsv` and note the transformation in its `comment` column; inspect SSSOM diffs for unintended edits.
- **Helper placement**: put strategy-specific helpers at the bottom of the strategy module (tested in `tests/test_<strategy>.py`); put shared helpers in `src/soso/utilities.py` (tested in `tests/test_utilities.py`).
- **Docstrings & typing**: use PEP 484 type hints and PEP 287 docstrings (`:param:`, `:returns:`) with Sphinx Napoleon `Attributes:` / `Notes:` blocks; list unmappable SOSO properties under `Notes:` on each strategy class.
- **Ruff exceptions**: satisfy Ruff rules directly; open a GitHub issue for maintainer approval before adding `# noqa` or `per-file-ignores`.
- **Dependencies**: edit abstract version ranges directly in `pyproject.toml` and keep `uv.lock` untracked. Pin Read the Docs dependencies only in `docs/requirements.txt`.

## Testing & snapshots

- **Positive & negative fixtures**: pair every strategy with both a full example record and an empty record (`<strategy>_empty.*`) so every `get_*` method is verified to return `None` when metadata is absent.
- **Skipping strategy tests**: decorate inapplicable tests in `tests/test_strategies.py` with `@pytest.mark.skip_strategy(<Class>, reason=...)`, using `"Method Not Yet Implemented"` (temporary) or `"Property Not in Schema"` (permanent).
- **Snapshot verification**: `tests/test_main.py::test_convert_verify_strategy_results` compares `convert()` output verbatim against `tests/data/<strategy>/<strategy>.json`. Manually inspect every diff before committing an updated snapshot.

## Git & releases

- **Branches**: develop on feature branches (`<issue>-<short-description>`) from `main`; `main` requires linear history (rebase-and-merge PRs).
- **Commits**: write Angular commit headers with an optional scope and related issue references (e.g., `feat: add foo (#12)` or `fix(context): update URIs (#12)`), `<= 52` chars. Wrap body lines at `<= 72` chars and explain why the change was made rather than restating the diff.
- **Releases**: leave version bumps and `CHANGELOG.md` generation to `python-semantic-release` via the manual CD workflow on `main`.

# Contributing to `soso`

Thank you for your interest in contributing to `soso`!

Our canonical contributor documentation is maintained in Sphinx and published on Read the Docs:

- **Contributor's Guide**: [Read the Docs](https://soso.readthedocs.io/en/latest/dev/contributing.html) ([docs/source/dev/contributing.rst](docs/source/dev/contributing.rst))
- **Project Design & Adding a Strategy**: [Read the Docs](https://soso.readthedocs.io/en/latest/dev/design.html) ([docs/source/dev/design.rst](docs/source/dev/design.rst))
- **Code of Conduct**: [Read the Docs](https://soso.readthedocs.io/en/latest/dev/conduct.html) ([docs/source/dev/conduct.rst](docs/source/dev/conduct.rst))

## Quick Development Setup

Requires Python `>=3.11` and [`uv`](https://docs.astral.sh/uv/getting-started/installation/).

```bash
uv sync --extra dev
uv run ruff format src/ tests/
uv run ruff check src/ tests/
uv run pytest
SPHINXOPTS="-W" uv run make --directory=docs clean html
```

Please open a [GitHub issue](https://github.com/clnsmth/soso/issues) if you have questions, want to discuss a proposed change, or would like to report a bug.

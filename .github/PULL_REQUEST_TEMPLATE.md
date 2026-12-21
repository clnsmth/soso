## Summary

<!-- Briefly describe what this PR changes and why. -->

## Related Issue

<!-- Reference any related GitHub issue (e.g., Closes #123). -->

## Checklist

- [ ] Tests pass locally (`uv run pytest`, or note if run offline with `-m "not internet_required"`)
- [ ] Code is formatted and linted (`uv run ruff format src/ tests/` and `uv run ruff check src/ tests/`)
- [ ] Documentation builds without warnings (`SPHINXOPTS="-W" uv run make --directory=docs clean html`)
- [ ] Any intentional conversion-output snapshot changes (`tests/data/<strategy>/<strategy>.json`) have been manually inspected
- [ ] Commit messages follow the Angular commit convention

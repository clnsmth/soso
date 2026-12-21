.. _contributing:

Contributor's Guide
===================

Thanks for contributing to ``soso``. All participants are expected to follow the :ref:`Code of Conduct <conduct>`.

Maintainers decide whether a contribution fits the project's scope. Before starting significant work, open a `GitHub issue`_—we're happy to give early feedback so your time isn't wasted.

.. _GitHub issue: https://github.com/clnsmth/soso/issues

Code Contributions
------------------

Adding support for a new metadata standard? Start with :ref:`setting-up-a-new-metadata-conversion-strategy`.

Prerequisites
~~~~~~~~~~~~~

* Python 3.11+ (see ``requires-python`` in ``pyproject.toml``)
* `uv`_ for environment management and running project tools

.. _uv: https://docs.astral.sh/uv/getting-started/installation/

Workflow
~~~~~~~~

1. Fork the repository on GitHub and clone your fork.
2. Create a feature branch from ``main`` (e.g., ``<issue>-<short-description>``; see :ref:`feature-branches`). Rebase on ``main`` to keep history linear.
3. Install the package and dev tools::

       uv sync --extra dev

4. Run the existing test suite::

       uv run pytest

   If you are working offline, run ``uv run pytest -m "not internet_required"`` and note the skipped tests in your PR.
5. Add tests covering your bug fix or feature.
6. Implement your changes:

   * For dependency changes, edit abstract version ranges in ``pyproject.toml`` and keep ``uv.lock`` untracked. Pin Read the Docs dependencies only in ``docs/requirements.txt``.
   * If conversion output intentionally changes, inspect the diff and update ``tests/data/<strategy>/<strategy>.json``.
   * Update docs where relevant (see :ref:`documentation-contributions`).

7. Run tests, formatting, linting, and the docs build (see :ref:`code-format-and-analysis` and :ref:`documentation-contributions`).
8. Commit using :ref:`commit-messages` and open a PR against ``main``.

Code Review
~~~~~~~~~~~

All PRs go through review before merging. Address review feedback or discuss alternatives in the thread; maintainers make the final call if there's disagreement.

.. _code-format-and-analysis:

Code Format and Analysis
~~~~~~~~~~~~~~~~~~~~~~~~

We use `ruff`_ for formatting and linting, and `Python Type Hints`_ across the codebase::

    uv run ruff format src/ tests/
    uv run ruff check src/ tests/

.. _ruff: https://docs.astral.sh/ruff/
.. _Python Type Hints: https://peps.python.org/pep-0484/

If a rule genuinely gets in the way, open a `GitHub issue`_ for maintainer approval before adding ``# noqa`` or ``per-file-ignores``.

.. _documentation-contributions:

Documentation Contributions
---------------------------

Docs live in ``docs/``, written in `reStructuredText`_ and built with `Sphinx`_. API docs are generated from docstrings using `PEP 287`_ field lists (``:param:``, ``:returns:``) and Sphinx Napoleon sections (``Attributes:``, ``Notes:``).

Build locally with warnings treated as errors (matching CI and Read the Docs)::

    SPHINXOPTS="-W" uv run make --directory=docs clean html

.. _reStructuredText: https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html
.. _Sphinx: https://www.sphinx-doc.org/
.. _PEP 287: https://peps.python.org/pep-0287/

.. _bug-reports:

Bug Reports and Feature Requests
--------------------------------

Check existing `GitHub issues`_ for duplicates, then open a `Bug report`_ or `Feature request`_ using the matching issue template.

.. _Bug report: https://github.com/clnsmth/soso/issues/new/choose
.. _Feature request: https://github.com/clnsmth/soso/issues/new/choose
.. _GitHub issues: https://github.com/clnsmth/soso/issues

.. _commit-messages:

Commit Messages
---------------

Use the `Angular commit style`_, which drives automated releases via `Python Semantic Release`_. Scopes are optional; reference related GitHub issues when applicable:

``feat: add framework for new feature (#3, #5)``

``fix(context): update namespace URIs (#12)``

Keep headers ``<= 52`` characters and wrap body lines at ``<= 72`` characters. Explain *why* the change was made rather than restating the diff.

.. _Angular commit style: https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
.. _Python Semantic Release: https://python-semantic-release.readthedocs.io/en/latest/

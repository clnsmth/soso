.. _maintaining:

Maintainers Guide
=================

Thanks for helping maintain ``soso``. Maintainers follow the :ref:`Contributor's Guide <contributing>` for all code and doc changes, except you can branch directly on the upstream repository instead of forking (see :ref:`developing-features-as-a-maintainer`).

Strategy Maintainership & Governance
------------------------------------

Each conversion strategy is owned by one or more subject-matter experts in ``.github/CODEOWNERS``, which serves as the single source of truth for two governance workflows:

* **Strategy paths** (``/src/soso/strategies/<strategy>/``, ``/tests/data/<strategy>/``, ``/tests/test_<strategy>.py``, and strategy-specific docs): PRs require the author or a latest-commit approver to be a listed owner for that strategy.
* **Core and shared seams** (``src/soso/interface.py``, ``src/soso/main.py``, ``src/soso/utilities.py``, ``tests/conftest.py``, ``tests/test_strategies.py``, ``pyproject.toml``, general docs, and ``.github/``): Covered by the default ``*`` entry. GitHub notifies core owners, and any maintainer with ``write``/``admin`` access satisfies the merge gate.
* **Shared-seam notice:** ``CODEOWNERS`` does not notify strategy owners when shared core files change—``@mention`` affected strategy maintainers on PRs touching shared interfaces, utilities, or strategy tests.
* **``codeowner-review`` workflow** (``.github/workflows/codeowner-review.yml``): Enforces the ownership rules above via a required commit status (rather than GitHub's native minimum-review count) so solo strategy owners can self-merge PRs limited to their own strategy. New commits invalidate prior approvals. Repository admins retain bypass privileges for trivial mechanical/lint fixes or when a strategy owner is unreachable.
* **``route-strategy-issues`` workflow** (``.github/workflows/route-strategy-issues.yml``): Reads the **Strategy** selector on new bug reports and feature requests, applies ``strategy:<strategy>``, and assigns the matching ``CODEOWNERS`` maintainer(s). General or new-strategy issues remain unassigned for triage.

Pull Request Review
-------------------

We aren't looking for perfection—just that a contribution fits the project's design, works as intended, and is tested and documented. Be courteous, meet contributors halfway when it helps the project, and if you can't review promptly, leave a quick note letting them know when you'll get to it.

Review checklist:

1. Confirm :ref:`ci-workflow` and ``codeowner-review`` checks pass.
2. Verify new features and bug fixes include tests.
3. Review diffs for code, verification snapshots, and documentation.
4. Check :ref:`commit-messages` compliance.
5. Approve and rebase-merge into ``main``.

Branches & Releases
-------------------

Prefer small, incremental PRs that are easy to review.

.. _feature-branches:

Feature Branches
~~~~~~~~~~~~~~~~

``main`` is always releasable. Do all work on feature branches named ``<issue>-<short-description>`` (e.g., ``30-release-workflow``) and rebase-merge via PR.

Branch Protection Rules
~~~~~~~~~~~~~~~~~~~~~~~

Enforced on ``main``:

* Require a pull request before merging
* Require status checks to pass (``ci`` and ``codeowner-review``)
* Require branches to be up to date
* Require conversation resolution
* Require linear history

Releases
~~~~~~~~

A maintainer with write access cuts a release by manually dispatching the :ref:`cd-workflow`.

GitHub Actions & Secrets
------------------------

.. _ci-workflow:

CI Workflow
~~~~~~~~~~~

Runs on every PR and push to ``main``:

1. Formats ``src/`` and ``tests/`` with `ruff`_ (run ``uv run ruff format src/ tests/`` locally before pushing so committed files match).
2. Runs `ruff`_ lint checks on ``src/`` and ``tests/`` (strict).
3. Runs `Pytest`_ and uploads coverage to Codecov (strict).
4. Builds Sphinx docs with ``-W`` so warnings fail the build (strict).

.. _ruff: https://docs.astral.sh/ruff/
.. _Pytest: https://docs.pytest.org/en/latest/

.. _cd-workflow:

CD Workflow
~~~~~~~~~~~

Triggered manually via workflow dispatch:

1. Runs `Python Semantic Release`_ to bump the version, update the changelog, build distributions, and tag the release.
2. Publishes distributions to PyPI.

.. _Python Semantic Release: https://python-semantic-release.readthedocs.io/en/latest/

Secrets
~~~~~~~

Required repository secrets:

* ``RELEASE_TOKEN``: Maintainer PAT with write access, used by :ref:`cd-workflow` to commit release changes to ``main``.
* ``PYPI_API_TOKEN``: PyPI API token used by :ref:`cd-workflow` to publish releases.
* ``CODECOV_TOKEN``: Codecov upload token used by :ref:`ci-workflow`.

.. _developing-features-as-a-maintainer:

Developing Features as a Maintainer
-----------------------------------

You don't need to fork the repository—create feature branches directly on the upstream remote and open PRs from there.

Dependencies
------------

This project uses `uv`_ for development and distribution. As a PyPI library, package dependencies use abstract version ranges in ``pyproject.toml`` and ``uv.lock`` stays untracked. Do not commit general requirements files; ``docs/requirements.txt`` is the sole exception (pinned for Read the Docs builds). Dependabot scans ``pyproject.toml`` weekly for vulnerable ranges.

.. _uv: https://docs.astral.sh/uv/

Tracking Upstream SOSO Changes
------------------------------

Monitor the `Science-On-Schema.org GitHub repository`_ for convention updates that affect existing mappings, and open a tracking issue on ``soso`` when upstream changes require updates.

.. _Science-On-Schema.org GitHub repository: https://github.com/ESIPFed/science-on-schema.org

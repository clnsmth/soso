.. _maintaining:

Maintainers Guide
=================

Many thanks for your help maintaining our project! Without your contribution, development would be considerably slower and the user community left waiting longer.

This document complements the :ref:`Contributor's Guide <contributing>` by providing additional steps for integrating contributions into the project's codebase. As a maintainer, you are also a contributor, so please use the contributor guide when making changes in order to keep the development process open and consistent (note :ref:`developing-features-as-a-maintainer`).

Be Courteous
------------

Sometimes we need to meet contributors halfway. This means more work on our part, but for the benefit of the project and community. Please be courteous and patient.

If you are unable to respond fully to a pull request or issue in a timely manner, please let the contributor know that you will get to it as soon as you can.

Pull Request Review
-------------------

Pull request review facilitates refinement of a contribution before it's incorporated into the project. The goals are to ensure the contribution is consistent with the project's design, is well-documented, and is well-tested. We are not looking for perfection, but rather that the contribution does what it is intended to do.

*Though pull request review is required by the project's GitHub branch protection rules, maintainers are allowed to bypass review. Having said this, we generally encourage review in all cases.*

Here are steps to help with your pull request review:

1. Start a GitHub review on the pull request.
2. Check that the :ref:`ci-workflow` passes.
3. New features or bug fixes should include tests demonstrating the change.
4. Review the diffs of code, verification snapshots, and related documentation.
5. Check for compliance with our :ref:`commit-messages` style.
6. Submit the review.

When a pull request passes review, it is ready to be merged into the ``main`` branch.

Git and GitHub
--------------

We use a combination of git and GitHub features to version control and manage various aspects of our project. Generally, we prefer small, incremental changes that are easy to review and maintain.

Branch Management
~~~~~~~~~~~~~~~~~

The ``main`` branch is the releasable state. New work happens on feature branches and is rebased and merged into ``main`` via pull requests. Releases are cut from ``main`` using the :ref:`cd-workflow`.

.. _feature-branches:

Feature Branches
^^^^^^^^^^^^^^^^

Any sort of change, including new features, documentation, refactors, and fixes, should be done on a feature branch to facilitate iterative collaboration. It is helpful when feature branch names reference the issue and describe the feature, for example ``30-release-workflow``.

Releases
^^^^^^^^

When it's time to create a new release, a project maintainer with repository write access will manually dispatch the :ref:`cd-workflow`, which runs a series of automated tasks.

Branch Protection Rules
~~~~~~~~~~~~~~~~~~~~~~~

GitHub branch protection rules are used to help ensure the integrity of the codebase. The following rules are enforced on the ``main`` branch:

* Require a pull request approval before merging
* Require status checks to pass before merging
* Require branches to be up to date before merging
* Require conversation resolution before merging
* Require linear history

*The only protection rule maintainers are allowed to ignore is the "pull request approval" requirement. Having said this, we generally encourage review in all cases.*

Secrets
~~~~~~~

The following GitHub repository secrets are required by the project's GitHub Actions workflows:

* ``RELEASE_TOKEN``: A personal access token of a maintainer with write access, used by `Python Semantic Release`_ in :ref:`cd-workflow` to commit changes created during the release process to the ``main`` branch.
* ``PYPI_API_TOKEN``: A PyPI API token used by :ref:`cd-workflow` to publish built distributions to PyPI.
* ``CODECOV_TOKEN``: A Codecov repository upload token used by :ref:`ci-workflow` to publish test coverage reports.

.. _Python Semantic Release: https://python-semantic-release.readthedocs.io/en/latest/

Workflows
~~~~~~~~~

GitHub Actions are used for continuous integration and delivery.

.. _ci-workflow:

CI Workflow
^^^^^^^^^^^

The CI workflow runs on each pull request and push to the ``main`` branch. It performs the following steps:

1. Formats code in ``src/`` and ``tests/`` in-place using `ruff`_ (run ``uv run ruff format src/ tests/`` locally before pushing so committed files match).
2. Analyzes code in ``src/`` and ``tests/`` using the project's `ruff`_ configuration (see :ref:`code-format-and-analysis`). This check is strictly enforced and will fail the workflow.
3. Runs tests in ``tests/`` using `Pytest`_ and uploads coverage to Codecov. This check is strictly enforced and will fail the workflow.
4. Builds the documentation with warnings treated as errors (see :ref:`documentation-contributions`). This check is strictly enforced and will fail the workflow.

.. _ruff: https://docs.astral.sh/ruff/
.. _Pytest: https://docs.pytest.org/en/latest/

.. _cd-workflow:

CD Workflow
^^^^^^^^^^^

The CD workflow is run via workflow dispatch for releases. It performs the following steps:

1. Runs `Python Semantic Release`_ to update the changelog, build the distributions, bump the version number, and tag the release.
2. Publishes the package to PyPI.

.. _developing-features-as-a-maintainer:

Developing Features as a Maintainer
-----------------------------------

As a maintainer, when developing a new feature, you don't have to fork the project repository to your personal GitHub and submit pull requests via that route. Rather, you may create a feature branch in the project's remote repository and submit a pull request from there.

Dependency and Environment Management
-------------------------------------

This project uses `uv`_ to manage dependencies for development and distribution. ``uv`` keeps track of necessary packages and their versions, ensuring a consistent development environment.

As an open-source library distributed on PyPI, package dependencies are defined as abstract version ranges in ``pyproject.toml`` without committing ``uv.lock``. Maintainers do not export or maintain general environment or requirements files; the sole exception is ``docs/requirements.txt``, which pins Sphinx documentation dependencies for Read the Docs builds. GitHub Dependabot runs weekly scans directly against ``pyproject.toml`` and opens pull requests when declared version ranges permit known vulnerabilities.

.. _uv: https://docs.astral.sh/uv/

Keeping Current with Science On Schema.Org
------------------------------------------

Project maintainers are responsible for ensuring mappings stay current with new SOSO conventions. Maintainers should monitor the `Science-On-Schema.org GitHub repository`_ and open a general notice as an issue on our GitHub whenever new changes may impact existing mappings and implementations. This issue serves as a collective call to action for the developer community, encouraging collaboration to update implementations.

.. _Science-On-Schema.org GitHub repository: https://github.com/ESIPFed/science-on-schema.org

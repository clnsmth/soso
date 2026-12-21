.. _contributing:

Contributor's Guide
===================

Welcome to the open source community building this toolkit! We're thrilled you're interested in contributing – your ideas and efforts are what make this project thrive.

We encourage you to explore this guide and familiarize yourself with our collaborative development process. If you have any questions or need help getting started, feel free to reach out on our `GitHub issue`_ tracker.

Be Courteous
------------

In the spirit of collaboration, we emphasize the importance of maintaining a respectful and inclusive environment.

In this project, we uphold a golden rule that applies to all forms of contribution, including bug reports and feature requests: treat everyone involved with respect. We value the diverse perspectives and experiences of our contributors and encourage constructive and courteous interactions.

See the :ref:`Code of Conduct <conduct>` for details.

Contribution Suitability
------------------------

The final decision regarding the suitability of a contribution for the project rests with the project maintainers. While we carefully consider all contributions, there may be instances where certain contributions are not aligned with the project's current goals or needs, and as a result, they may be declined.

Need some feedback on whether your idea is suitable for the project? Open a `GitHub issue`_. We're happy to discuss your ideas and provide feedback!

.. _GitHub issue: https://github.com/clnsmth/soso/issues

Code Contributions
------------------

Thinking about adding support for a new metadata standard? The section titled :ref:`setting-up-a-new-metadata-conversion-strategy` provides a step-by-step guide.

Prerequisites
~~~~~~~~~~~~~

Before getting started, ensure you have:

* Python 3.11 or newer (see ``requires-python`` in ``pyproject.toml``).
* `uv`_ installed for managing the development environment and running project tools.

.. _uv: https://docs.astral.sh/uv/getting-started/installation/

Steps for Submitting Code
~~~~~~~~~~~~~~~~~~~~~~~~~

Here is a sequence of steps to help with your code contribution:

1. Fork the project repository on GitHub and clone your fork locally.
2. Create a feature branch from ``main`` (for example, ``<issue>-<short-description>``; see :ref:`feature-branches`). Keep your branch up to date with ``main`` by rebasing, as ``main`` requires a linear commit history.
3. Install the package and development dependencies by running ``uv sync --extra dev`` from the repository root.
4. Verify that all tests pass on your system by running ``uv run pytest``. A small subset of validation tests require internet access; if you are working offline, run ``uv run pytest -m "not internet_required"`` and note any skipped tests in your pull request. If you require assistance diagnosing unexpected failures, follow the guidelines for filing :ref:`bug-reports`.
5. Construct test cases that effectively illustrate the bug or feature.
6. Make your changes:

   * When adding or modifying package dependencies, edit the abstract version ranges directly in ``pyproject.toml`` and keep ``uv.lock`` untracked. Pin Read the Docs documentation dependencies only in ``docs/requirements.txt``.
   * If your change intentionally alters conversion output, manually inspect the diff and update the corresponding verification snapshot in ``tests/data/<strategy>/<strategy>.json``.
   * Update documentation where relevant (see :ref:`documentation-contributions`).

7. Re-run the complete test suite with ``uv run pytest`` to confirm all tests pass.
8. Format and analyze your code according to our :ref:`code-format-and-analysis` guidelines.
9. Verify that the documentation builds without warnings following :ref:`documentation-contributions`.
10. Commit your work following our :ref:`commit-messages` guidelines.
11. Submit a GitHub Pull Request to the ``main`` branch of the upstream repository.

Code Review
~~~~~~~~~~~

Once contributions have undergone a code review process, they will be merged. It is generally recommended to incorporate any feedback received during the code review, unless there are strong objections. If, after submitting your objections, it is determined that the original feedback is still applicable, you will have to either implement the suggested changes or retract your contribution.

.. _code-format-and-analysis:

Code Format and Analysis
~~~~~~~~~~~~~~~~~~~~~~~~

Our project uses `ruff`_ for code formatting and static code analysis to ensure the codebase maintains a consistent style as it grows. Both checks can be run from the command line::

    uv run ruff format src/ tests/
    uv run ruff check src/ tests/

.. _ruff: https://docs.astral.sh/ruff/

`Python Type Hints`_ are used to improve static code analysis and code clarity.

*Note: Ruff exceptions may be allowed. If you believe there is a valid reason to deviate from Ruff's requirements for a specific piece of code, please open a GitHub issue to discuss and gain approval for the exception before adding ``# noqa`` or ``per-file-ignores``.*

.. _Python Type Hints: https://peps.python.org/pep-0484/

.. _documentation-contributions:

Documentation Contributions
---------------------------

We greatly appreciate any efforts to enhance the project documentation! The documentation files reside within the ``docs/`` directory and are written in `reStructuredText`_. We utilize `Sphinx`_ to generate a comprehensive suite of documentation. API documentation is automatically generated by Sphinx from docstrings formatted using `PEP 287`_ field lists (``:param:``, ``:returns:``) together with Sphinx Napoleon NumPy-style sections (``Attributes:``, ``Notes:``).

Build the docs from the command line (warnings are treated as errors in CI and Read the Docs)::

    SPHINXOPTS="-W" uv run make --directory=docs clean html

.. _reStructuredText: https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html
.. _Sphinx: https://www.sphinx-doc.org/
.. _PEP 287: https://peps.python.org/pep-0287/

.. _bug-reports:

Bug Reports
-----------

We value your help in improving this project! To avoid duplicate reports, it's helpful to quickly check the existing `GitHub issues`_ to see if the bug has already been reported.

If you are reporting a bug, please use the `Bug report`_ issue template. We appreciate it!

.. _Bug report: https://github.com/clnsmth/soso/issues/new/choose
.. _GitHub issues: https://github.com/clnsmth/soso/issues

Feature Requests
----------------

Feature requests help this project grow with the user community. If you have an idea for a new feature, we'd love to hear about it! Before submitting a feature request, we kindly request you to check the existing `GitHub issues`_ to ensure that the feature hasn't been requested.

If you are proposing a feature, please use the `Feature request`_ issue template. Thanks!

.. _Feature request: https://github.com/clnsmth/soso/issues/new/choose

.. _commit-messages:

Commit Messages
---------------

Commit messages are incredibly valuable for understanding the project's code. When crafting your commit message, please provide context about the changes being made and the reasons behind them.

We use the `Angular commit style`_. This allows `Python Semantic Release`_ to streamline the release process. Scopes are optional and encouraged when they add helpful context, and any related GitHub issues should be referenced. For example:

``feat: add framework for new feature (#3, #5)``

or

``fix(context): update namespace URIs (#12)``

Do your best to keep the commit message header from exceeding 52 characters in length, and the commit message body from exceeding 72 characters.

.. _Angular commit style: https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
.. _Python Semantic Release: https://python-semantic-release.readthedocs.io/en/latest/

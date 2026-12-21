.. _design:

Project Design
==============

Overview
--------

``soso`` converts scientific metadata records into Science On Schema.Org (SOSO) JSON-LD for embedding in dataset landing pages and harvesting by search engines and aggregators.

A shared library avoids duplicated repository-specific converters and offers three main benefits:

* Easier adoption of SOSO conventions.
* Consistent output across repositories.
* Centralized updates as SOSO guidelines evolve.

**Functional requirements:**

* Support multiple metadata standards and multiple schema versions per standard.
* Allow repository-level customization for unmappable or overridden properties.

**Non-functional requirements:**

* Simple API for basic conversion.
* Fast enough for both batch conversion and real-time updates.
* Uniform test criteria across all conversion strategies.

Architecture
------------

``soso`` uses the `Strategy Pattern`_: each metadata standard is an interchangeable strategy implementing a common interface, which also lets a single test suite verify every strategy against the same rules.

.. _Strategy Pattern: https://en.wikipedia.org/wiki/Strategy_pattern

Key components:

* **Strategy Interface** (``src/soso/interface.py``): ``StrategyInterface`` method signatures structured around SOSO properties.
* **Strategies** (``src/soso/strategies/{strategy}/``): Per-standard subpackages implementing ``StrategyInterface``, bundled with SSSOM mappings, test fixtures, and strategy-specific helpers.
* **Context** (``src/soso/main.py``): ``convert()`` instantiates the selected strategy, builds the JSON-LD graph, applies ``kwargs`` overrides, and strips nulls and unused ``@context`` vocabularies.
* **Utilities & Bundled Data** (``src/soso/utilities.py``, ``src/soso/data/mime.types``): Shared helpers for null hygiene, vocabulary pruning, citation lookup, and cross-platform MIME resolution.
* **Validation** (``src/soso/validation.py``, ``src/soso/data/soso_common_v1.2.3.ttl``): SHACL validation against bundled or custom shapes via ``pyshacl``.

.. image:: class_diagram.svg
   :alt: Strategy Pattern class diagram showing Context, StrategyInterface, EML Strategy, and SPASE Strategy
   :align: center
   :width: 500

Adding a standard or schema version is mostly self-contained inside its strategy subpackage, with small registration hooks in ``src/soso/main.py``, ``src/soso/utilities.py``, and the shared test fixtures.

In practice, callers iterate over metadata files and pass each file, its strategy name, and any ``kwargs`` overrides to ``convert()``:

.. image:: sequence_diagram.png
   :alt: Conversion sequence diagram showing user workflow, main.convert, and Strategy interactions
   :align: center
   :width: 400

Metadata Mapping
----------------

Mappings from source standards to SOSO are documented in the `Simple Standard for Sharing Ontological Mappings`_ (SSSOM), with the source standard as ``subject`` and SOSO as ``object``. See ``src/soso/strategies/eml/`` as the reference implementation.

Project conventions on top of `SSSOM guidelines`_:

* Store mapping files in ``src/soso/strategies/{strategy}/`` as ``soso-{strategy}.sssom.tsv`` (mapping table) and ``soso-{strategy}.sssom.yml`` (metadata, CURIE map, and standard-specific notes).
* Group SOSO properties in ``object_category`` (e.g., *Common Properties*) for readability.
* Nested property paths (mainly ``object_id``, and ``subject_id`` where needed) may use path-like expressions (e.g., ``schema:keywords/schema:DefinedTerm/schema:name``). These clarify context for humans but are not machine-actionable URIs.

Because semantic mapping is partly subjective, follow :ref:`predicate-mapping-guidelines`, have a second pair of eyes review mapping changes, and check the original mapping creator listed in the SSSOM file when clarifying intent. Always inspect SSSOM diffs before committing to catch unintended row or formatting edits.

.. _Simple Standard for Sharing Ontological Mappings: https://mapping-commons.github.io/sssom/
.. _SSSOM guidelines: https://mapping-commons.github.io/sssom/mapping-predicates/

.. _predicate-mapping-guidelines:

Predicate Mapping Guidelines
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Our predicate rules extend `SSSOM guidelines`_ to account for **both** semantic definition and data type, because data types matter to JSON-LD parsers and Schema.org semantics.

Types often form a specificity hierarchy:

* ``Text`` > ``URL`` > ``URI`` > ``IRI``
* ``Text`` > ``Numeric`` > ``xsd:decimal``
* ``schema:Date`` > ``schema:DateTime``

Schema.org properties often accept multiple types, while SOSO marks types as "preferred" or "acceptable." Target the preferred type whenever possible; fall back to acceptable types only when needed.

**When definitions match:**

* ``skos:exactMatch``: Definitions and types match.
* ``skos:narrowMatch``: Definitions match; object type is narrower.
* ``skos:broadMatch``: Definitions match; object type is broader.

**When definitions do not match:**

* ``skos:closeMatch``: Definitions are close; object type may or may not match.
* ``skos:relatedMatch``: Definitions align broadly with an analogous concept in another category; object type may or may not match.
* Unmappable SOSO property: Set ``predicate_id`` to ``skos:exactMatch`` and ``subject_id`` to ``sssom:NoMapping``.

Mapping Implementation
~~~~~~~~~~~~~~~~~~~~~~

Implement a mapping in code only when semantic fidelity is preserved:

* **Exact Match:** Subject and object form a ``skos:exactMatch`` in the SSSOM file.
* **Transformable Match:** Subject and object form a ``skos:narrowMatch`` or ``skos:broadMatch`` that can be transformed in code to achieve exact equivalence. Keep the original narrow/broad predicate in the SSSOM file and document the transformation in its ``comment`` column.

Testing
-------

``tests/test_strategies.py`` runs the same contract checks across every registered strategy, verifying SOSO resource/data types and ensuring empty strings or containers collapse to ``None``. ``tests/test_main.py`` compares full ``convert()`` output against saved JSON snapshots.

Each strategy registers two fixtures in ``tests/conftest.py``:

* **Positive fixture:** A populated example record verifying expected output.
* **Negative fixture:** An empty record verifying every ``get_*`` method returns ``None`` when metadata is absent.

Test strategy-specific helpers in ``tests/test_{strategy}.py`` and shared utilities in ``tests/test_utilities.py``.

Schema Versioning
-----------------

To handle multiple versions of a metadata standard:

* Each strategy parses the schema version from the input record into ``self.schema_version`` (``None`` for empty records).
* Property methods branch on ``self.schema_version`` where version-specific rules apply.

Customization
-------------

Unmappable properties (like landing page URLs) and community-specific overrides can be passed via ``kwargs`` to ``convert()``, or applied by editing the parsed JSON-LD afterward. See :ref:`quickstart` for examples.

Shared Conversion Scripts
-------------------------

Communities sharing a metadata standard and external databases can build richer conversion scripts on top of ``soso`` (see the SPASE strategy for an example). Because these scripts add maintenance overhead and scope-creep risk, we monitor their upkeep closely and may relocate them if the burden grows too large.

.. _setting-up-a-new-metadata-conversion-strategy:

Setting Up a New Metadata Conversion Strategy
---------------------------------------------

Use ``src/soso/strategies/eml/`` as the reference implementation.

1. **Create SSSOM mappings:** Add ``soso-{strategy}.sssom.yml`` and ``soso-{strategy}.sssom.tsv`` in ``src/soso/strategies/{strategy}/`` following :ref:`predicate-mapping-guidelines`.
2. **Add test fixtures:** Add a full example record (``{strategy}.*``) and an empty record (``{strategy}_empty.*``) in ``src/soso/strategies/{strategy}/``.
3. **Create and register the strategy:**

   * Add ``src/soso/strategies/{strategy}/__init__.py`` and ``{strategy}.py`` with a class inheriting from ``StrategyInterface``.
   * Register the strategy in ``convert()`` (``src/soso/main.py``) and add an ``.. autoclass::`` entry in ``docs/source/user/api.rst``.
   * Add ``elif`` branches to ``get_example_metadata_file_path`` and ``get_empty_metadata_file_path`` in ``src/soso/utilities.py``.

4. **Wire up the shared test suite** in ``tests/conftest.py``:

   * Add the **lowercase** strategy acronym (e.g., ``"eml"``) to ``strategy_names``.
   * Add ``(MyStrategy, MyStrategy)`` to ``STRATEGY_PARAMS``.
   * Add ``elif`` branches in ``strategy_instance`` and ``strategy_instance_no_meta``.

5. **Skip unfinished methods (optional):** Decorate unimplemented tests in ``tests/test_strategies.py`` with ``@pytest.mark.skip_strategy`` (see the module docstring for standard reasons).
6. **Implement strategy methods:**

   * Remove each ``@pytest.mark.skip_strategy`` decorator as methods are completed.
   * Pass every return value through ``utilities.delete_null_values``.
   * Use ``utilities.guess_mime_type_with_fallback`` for filename-based MIME lookups.

7. **Save the verification snapshot:** Inspect ``convert()`` output for the example record and save it to ``tests/data/{strategy}/{strategy}.json`` for ``tests/test_main.py::test_convert_verify_strategy_results``.
8. **Place helpers appropriately (optional):** Put strategy-specific helpers at the bottom of ``{strategy}.py`` (tested in ``tests/test_{strategy}.py``) and shared helpers in ``src/soso/utilities.py`` (tested in ``tests/test_utilities.py``).
9. **Register governance (recommended):**

   * Add anchored paths (``/src/soso/strategies/{strategy}/``, ``/tests/data/{strategy}/``, ``/tests/test_{strategy}.py``, and any strategy docs) and maintainer handles to ``.github/CODEOWNERS``.
   * Add the strategy to the **Strategy** dropdown in ``.github/ISSUE_TEMPLATE/bug_report.yml`` and ``.github/ISSUE_TEMPLATE/feature_request.yml``, and create the ``strategy:{strategy}`` GitHub label.

10. **Verify:** Run ``uv run pytest``, ``uv run ruff format src/ tests/``, ``uv run ruff check src/ tests/``, and ``SPHINXOPTS="-W" uv run make --directory=docs clean html``.

Alternative Implementations Considered
--------------------------------------

Before choosing the Strategy Pattern, we evaluated JSON-LD Framing (``EML.xml`` -> ``EML.jsonld`` -> crosswalk -> ``Frame.jsonld`` -> ``SOSO.jsonld``). While framing simplifies adding new standards via crosswalks, not all standards serialize cleanly to JSON-LD and framing loses information on nested structures. Avoiding information loss outweighed the maintenance savings.

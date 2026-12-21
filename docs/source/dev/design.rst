.. _design:

Project Design
==============

Welcome to the design document for ``soso``! This document provides an in-depth overview of the architectural design, key components, and design principles behind our work. It aims to enhance your understanding of our project's design philosophy and empower you to contribute effectively.

We encourage you to explore this document and reach out with any questions or suggestions. Your feedback is invaluable as we continuously improve and evolve our project.

Introduction
------------

This software converts scientific metadata standards into Science On Schema.Org (SOSO) JSON-LD, which can be embedded in the landing pages of data repository datasets for harvesting by search engines (like Google) and other applications.

Currently, most repositories have their own implementations, however, a shared implementation offers some advantages:

* Facilitates the adoption of SOSO conventions through an intuitive application.
* Promotes community-wide consistency by providing a standardized approach to metadata conversion.
* Simplifies updates to SOSO records as standards and conventions evolve, ensuring that dataset metadata remain current and interoperable.

Functional design requirements we considered in the development of this application:

* Support a wide range of metadata standards for conversion to SOSO format.
* Handle various schema versions within supported metadata standards.
* Offer customization options to accommodate unique use cases.

Non-functional design requirements we considered:

* The application should be intuitive for novice users.
* Meets performance requirements for batch conversion or real-time updates of metadata records in data repositories.
* Test each conversion strategy against a consistent set of pre-defined criteria.

Architecture
------------

The system architecture implements the `Strategy Pattern`_, a behavioral design pattern that allows us to define a set of algorithms for converting metadata, encapsulate each one, and make them interchangeable. This pattern enables the client code to choose an algorithm or strategy at runtime without needing to know the details of each algorithm's implementation. This flexibility applies not only to metadata conversion but also to a test interface implementing a consistent set of checks.

.. _Strategy Pattern: https://en.wikipedia.org/wiki/Strategy_pattern

Implementation Overview:

* **Strategy Interface** (``src/soso/interface.py``): Declares the ``StrategyInterface`` method signatures that all strategy classes inherit, serving as a common contract structured around SOSO properties.
* **Strategies** (``src/soso/strategies/{strategy}/``): Subpackages implementing ``StrategyInterface`` for each supported metadata standard (e.g., ``eml``, ``spase``), together with SSSOM mapping files, test fixtures, and any strategy-specific helper functions.
* **Context** (``src/soso/main.py``): Manages the conversion workflow in ``convert()``, dynamically instantiating the selected strategy, assembling the JSON-LD graph, applying user ``kwargs`` overrides, and removing null values and unused ``@context`` vocabularies.
* **Utilities & Bundled Data** (``src/soso/utilities.py``, ``src/soso/data/mime.types``): Shared helpers for null hygiene, vocabulary pruning, citation lookup, and consistent cross-platform MIME type resolution.
* **Validation** (``src/soso/validation.py``, ``src/soso/data/soso_common_v1.2.3.ttl``): Validates SOSO JSON-LD records against a bundled or user-supplied SHACL shape graph using ``pyshacl``.

.. image:: class_diagram.svg
   :alt: Strategy Pattern class diagram showing Context, StrategyInterface, EML Strategy, and SPASE Strategy
   :align: center
   :width: 500

With this pattern, support for new metadata standards or schema versions can be added as self-contained strategy subpackages with minimal registration hooks in ``src/soso/main.py``, ``src/soso/utilities.py``, and the shared test fixtures.

Users typically define workflows that iterate over a series of metadata files. For each file, along with its corresponding strategy and any unmappable properties expressed as ``kwargs``, users invoke ``convert``, which returns a SOSO record.

.. image:: sequence_diagram.png
   :alt: Conversion sequence diagram showing user workflow, main.convert, and Strategy interactions
   :align: center
   :width: 400

Metadata Mapping
----------------

We utilize the `Simple Standard for Sharing Ontological Mappings`_ (SSSOM) for semantically mapping metadata standards to SOSO. SSSOM provides a framework for expressing match precision and other essential information to guide developer implementations.

We apply SSSOM following `SSSOM guidelines`_, using the source metadata standard as the ``subject`` and SOSO as the ``object``, with a few conventions tailored to this project (see ``src/soso/strategies/eml/`` as the reference implementation):

* Mapping files live in ``src/soso/strategies/{strategy}/`` and are named ``soso-{strategy}.sssom.tsv`` (the mapping table) and ``soso-{strategy}.sssom.yml`` (the mapping set metadata and CURIE map).
* An ``object_category`` column groups SOSO properties into logical sections (such as *Common Properties*) to improve readability.
* Nested property identifiers (particularly ``object_id``, and ``subject_id`` where needed) may use a hierarchical path-like expression (for example, ``schema:keywords/schema:DefinedTerm/schema:name``) to clarify context. Note that while these paths are human-readable, they are not machine-actionable URIs.

Beyond these general conventions, each metadata standard's mapping may have unique nuances that are documented in its ``soso-{strategy}.sssom.yml`` file.

Creating or updating a metadata standard's SSSOM files involves subjectively mapping properties. To mitigate subjectivity, we've established a set of :ref:`predicate-mapping-guidelines`. Additionally, we recommend having a second set of eyes review any mapping work to identify potential biases or misunderstandings. The original mapping creator is listed in the SSSOM file and can serve as a helpful reference for clarification.

Before committing any changes to SSSOM files, review the diff carefully to ensure unintended alterations haven't been made to other rows or formatting.

.. _Simple Standard for Sharing Ontological Mappings: https://mapping-commons.github.io/sssom/
.. _SSSOM guidelines: https://mapping-commons.github.io/sssom/mapping-predicates/

.. _predicate-mapping-guidelines:

Predicate Mapping Guidelines
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

`SSSOM guidelines`_ form the basis of our predicate mapping guidelines. However, we broaden property definitions to include their data types, not only their descriptions. We do this because data types matter to JSON-LD parsers and Schema.org semantics. Therefore, two key factors inform the selection of a mapping predicate: property definition and property type.

**Definitions**: Definitions represent the underlying semantic meaning of a property, discerned by understanding the definitions of the properties being mapped.

**Types**: Types denote the data types in which properties are expressed. Types often adhere to a hierarchy, for example:

* Text > URL > URI > IRI (e.g., Text is broader than URL, and URL is broader than URI)
* Text > Numeric > xsd:decimal (e.g., Text is broader than Numeric, and Numeric is broader than xsd:decimal)
* schema:Date > schema:DateTime (e.g., schema:Date is broader than schema:DateTime)

It's important to note that Schema.org properties can accept a range of data types. However, SOSO provides recommendations for these data types, categorized as "preferred" and "acceptable." When mapping data to SOSO, prioritize using the "preferred" data type whenever possible, and fall back to "acceptable" types only if necessary.

We've categorized mapping predicates into two groups to expedite selection:

**When Definitions Match**: Consider these predicates:

* ``skos:exactMatch``: Definitions and types match precisely.
* ``skos:narrowMatch``: Definitions match, but object type is narrower.
* ``skos:broadMatch``: Definitions match, but object type is broader.

**When Definitions Don't Match**: Use these predicates:

* ``skos:closeMatch``: Definitions don't match, but are close. Object type may or may not match.
* ``skos:relatedMatch``: Definitions don't match, but broadly align with an analogous concept in a different category. Object type may or may not match.
* When a source metadata property cannot be mapped to a SOSO target property, use ``skos:exactMatch`` for ``predicate_id`` and ``sssom:NoMapping`` for ``subject_id``.

Mapping Implementation
~~~~~~~~~~~~~~~~~~~~~~

This section outlines the conditions for implementing a mapping in code. Our goal is to maintain the fidelity of the semantic information within the metadata by ensuring an exact match between the two schemas.

**Conditions for Implementing a Metadata Mapping**

* **Exact Match**: The subject and object values in the mapping form a ``skos:exactMatch`` as defined in the SSSOM file.
* **Transformable Match**: The subject and object values in the mapping form a ``skos:narrowMatch`` or ``skos:broadMatch`` but the source value(s) can be transformed to achieve a ``skos:exactMatch``. Do not change the predicate to ``skos:exactMatch`` in the SSSOM file; instead, document the transformation in the ``comment`` column to alert developers.

Testing
-------

The test suite utilizes the strategy design pattern to implement a standardized set of checks that all strategies must undergo (``tests/test_strategies.py``). It verifies that returned property values (resource types and data types) adhere to SOSO conventions and ensures that null values (e.g., ``""``) or empty containers (e.g., ``[]``) are not returned, reducing detritus in the resultant SOSO record. Additionally, verification tests against snapshots of full SOSO records check the consistency of inputs and outputs produced by the system (``tests/test_main.py``).

Setting up tests for a new strategy requires creating a positive strategy instance (populated with an example metadata record) and a negative strategy instance (populated with an empty metadata record) and registering them in ``tests/conftest.py``. The negative instance ensures that strategy methods return ``None`` when metadata is absent.

Strategy-specific utility functions are tested in their own test suite module named ``tests/test_{strategy}.py``. General utility functions used across different strategies are tested in ``tests/test_utilities.py``.

Schema Versioning
-----------------

To ensure compatibility with multiple versions of supported metadata standards, ``soso`` employs a schema version handling mechanism. During conversion:

* The conversion strategy parses the schema version information directly from the metadata record itself.
* This extracted information is stored as the ``schema_version`` attribute on the strategy instance (``None`` for empty records).
* Conversion methods for individual properties inspect ``self.schema_version`` to apply version-specific processing rules.

This approach ensures that backward-incompatible changes introduced between schema versions are handled gracefully, maintaining overall conversion success.

Customization
-------------

The Strategy Pattern employed in this application enables a high degree of user customization to solve common challenges:

* Properties that don't map from a metadata standard but require external data, such as dataset landing page URLs.
* Properties requiring custom processing due to community-specific application of metadata standards.

These cases can be addressed by providing information as ``kwargs`` to the ``convert`` function, which overrides properties corresponding to ``kwargs`` key names, or by applying additional modifications to the resulting JSON-LD. For further details, refer to the user :ref:`quickstart`.

Shared Conversion Scripts
-------------------------

When a community of repositories utilizes a common metadata standard and shared infrastructure, it becomes feasible to develop conversion scripts that yield a more information-rich SOSO record than what the strict standard-based conversion strategies can provide. This is achieved by allowing these scripts to reference shared databases or other document stores containing additional relevant information.

This approach carries the risk of increasing maintenance overhead and the potential for scope creep within this software package. These risks will be carefully managed. We are currently accepting this functionality but will actively monitor the maintenance burden. Should it become too significant, we will consider relocating this code elsewhere.

For an example of this implementation, refer to the SPASE strategy.

.. _setting-up-a-new-metadata-conversion-strategy:

Setting Up a New Metadata Conversion Strategy
---------------------------------------------

This section provides a high-level overview of the steps involved in implementing a new metadata conversion strategy. Detailed information can be found in the sections above, and ``src/soso/strategies/eml/`` provides the reference implementation.

Steps:

1. **Metadata Mapping:**

   * Define how the source metadata standard translates to SOSO.
   * Create ``soso-{strategy}.sssom.yml`` and ``soso-{strategy}.sssom.tsv`` in ``src/soso/strategies/{strategy}/`` following the :ref:`predicate-mapping-guidelines`.

2. **Metadata Fixtures for Tests:**

   * Add a complete example metadata record (``{strategy}.*``, e.g., ``eml.xml``) in ``src/soso/strategies/{strategy}/``.
   * Add an empty metadata record (``{strategy}_empty.*``, e.g., ``eml_empty.xml``) in the same directory for negative test cases.

3. **Create and Register the Conversion Strategy:**

   * Create a strategy subpackage ``src/soso/strategies/{strategy}/`` containing ``__init__.py`` and ``{strategy}.py`` with a class inheriting from ``StrategyInterface`` (starting with method stubs).
   * Register the new strategy in ``convert()`` in ``src/soso/main.py`` and add an ``.. autoclass::`` entry in ``docs/source/user/api.rst``.
   * Add ``elif`` clauses to ``utilities.get_example_metadata_file_path`` and ``utilities.get_empty_metadata_file_path`` in ``src/soso/utilities.py`` to return the new fixture paths.

4. **Connect the Strategy to the Shared Test Suite:**

   * In ``tests/conftest.py``:

     * Add the **lowercase** strategy acronym (e.g., ``"eml"``) to the ``strategy_names`` fixture.
     * Add the strategy class tuple (e.g., ``(MyStrategy, MyStrategy)``) to ``STRATEGY_PARAMS`` (used by ``pytest_generate_tests`` to parametrize strategy tests).
     * Add ``elif`` clauses in ``strategy_instance`` and ``strategy_instance_no_meta`` to instantiate the strategy with its example and empty metadata files.

5. **Skip Undeveloped Tests (Optional):**

   * While methods are still under development, skip their tests in ``tests/test_strategies.py`` using ``@pytest.mark.skip_strategy`` as documented in that module's docstring.

6. **Implement Strategy Methods Incrementally:**

   * Implement property methods one by one, removing the corresponding ``@pytest.mark.skip_strategy`` decorator in ``tests/test_strategies.py`` as each method is completed.
   * Pass every return value through ``utilities.delete_null_values`` so empty strings, empty containers, and ``@type``-only dictionaries collapse to ``None``.
   * Use ``utilities.guess_mime_type_with_fallback`` for all filename-based MIME lookups to ensure cross-platform consistency.

7. **Add Verification Snapshot:**

   * Generate and manually inspect the expected SOSO JSON-LD output from ``convert()`` and save it to ``tests/data/{strategy}/{strategy}.json`` (matching the lowercase acronym in ``strategy_names``) for ``tests/test_main.py::test_convert_verify_strategy_results``.

8. **Strategy Helper Functions (Optional):**

   * Place helper functions specific to the strategy at the bottom of ``src/soso/strategies/{strategy}/{strategy}.py`` and test them in ``tests/test_{strategy}.py``.
   * Place helpers shared across strategies in ``src/soso/utilities.py`` and test them in ``tests/test_utilities.py``.

9. **Register Strategy Governance (Recommended):**

   * Add anchored paths for the new strategy (``/src/soso/strategies/{strategy}/``, ``/tests/data/{strategy}/``, ``/tests/test_{strategy}.py``, and any strategy-specific docs) and its maintainer handle(s) to ``.github/CODEOWNERS``.
   * Add the strategy to the **Strategy** dropdown in ``.github/ISSUE_TEMPLATE/bug_report.yml`` and ``.github/ISSUE_TEMPLATE/feature_request.yml``, and ensure a matching ``strategy:{strategy}`` label exists on GitHub.

10. **Run Verification Checks:**

    * Run ``uv run pytest``, ``uv run ruff format src/ tests/``, ``uv run ruff check src/ tests/``, and ``SPHINXOPTS="-W" uv run make --directory=docs clean html`` to confirm everything passes without warnings.

Alternative Implementations Considered
--------------------------------------

Before settling on the Strategy Pattern as the design for this project, we considered the use of JSON-LD Framing. This approach involves converting a metadata record to JSON-LD, applying a crosswalk to obtain equivalent SOSO properties, and structuring the result with a JSON-LD Frame (e.g., EML.xml => EML.jsonld => crosswalk => Frame.jsonld => SOSO.jsonld).

The benefits of the JSON-LD Framing approach include ease of extension to other metadata standards through the creation of new crosswalks and simplified maintenance, as modifications are primarily made to the crosswalk file. However, this approach has its downsides. Some metadata standards cannot be serialized to JSON-LD, necessitating additional custom code. Additionally, when dealing with metadata standards with nested properties, framing results in information loss, as framing works best for flat sets of properties.

Ultimately, we determined that the potential loss of information during conversion outweighed the benefits of simplified maintenance.

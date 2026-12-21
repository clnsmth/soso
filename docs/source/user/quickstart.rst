.. _quickstart:

Quickstart
==========

Welcome to the Quickstart guide! Whether you're a beginner or experienced developer, this guide helps you install the package, convert metadata records, validate SOSO markup, and customize outputs for your repository.

Installation
------------

Install from PyPI::

    $ pip install soso


Metadata Conversion
-------------------

To perform a conversion, specify the file path of the metadata and the desired conversion strategy. Each metadata standard corresponds to a specific strategy.

.. code-block:: python

    >>> from soso.main import convert
    >>> r = convert(file="metadata.xml", strategy="EML")
    >>> r
    '{"@context": ["https://schema.org/", {"prov": "http://www. ..."}]}'

For a list of available strategies, please refer to the documentation of the ``convert`` function in :ref:`api`.


Validating SOSO Markup
----------------------

You can validate a generated JSON-LD file against the bundled Science On Schema.Org SHACL shape (or a custom Turtle SHACL shape) using ``soso.validation.validate``.

.. code-block:: python

    >>> from soso.validation import validate
    >>> result = validate(data_graph="record.jsonld")
    >>> result["conforms"]
    True
    >>> print(result["report"])

Pass ``shacl_graph="path/to/custom_shape.ttl"`` to validate against a custom SHACL shape instead of the default bundled ``soso_common_v1.2.3.ttl`` resource.


Adding Unmappable Properties
----------------------------

Some SOSO properties may not be derived from metadata records alone. In such cases, additional information can be provided via ``kwargs``, where keys match the top-level property name and values are the property value.

For example, the ``url`` property representing the landing page URL does not exist in an EML metadata record, but this information is known to the repository hosting the dataset.

.. code-block:: python

    >>> kwargs = {"url": "https://sample-data-repository.org/dataset/472032"}
    >>> r = convert(file="metadata.xml", strategy="EML", **kwargs)
    >>> r
    '{"@context": ["https://schema.org/", {"prov": "http://www. ..."}]}'

It's worth noting that this ``kwargs`` approach is not limited to supplying unmappable properties; it can be utilized to override any top-level SOSO property.

Unmappable properties are listed in each strategy's documentation in :ref:`api`.

Other Modifications
-------------------

Any additional modifications can be made to the resulting JSON-LD string before it is used. Simply parse the string into a Python dictionary, make the necessary changes, and then convert it back to a JSON-LD string.

Wrapping it All Up
------------------

The ``soso`` package is designed to be both flexible and extensible. By following the examples provided, you can customize the conversion process to meet your specific needs. Below is an example of a wrapper function that supplies repository-specific properties.

.. code-block:: python

    from soso.main import convert
    from soso.utilities import generate_citation_from_doi


    def dataset(metadata_file: str, dataset_id: str, doi: str) -> str:
        """Wrapper function for convert that adds repository-level properties.

        :param metadata_file: The path to the metadata file.
        :param dataset_id: The dataset identifier, assigned by the repository.
        :param doi: The dataset's Digital Object Identifier.
        """
        # Add properties that can't be derived from the EML record
        url = "https://www.sample-data-repository.org/dataset/" + dataset_id
        version = dataset_id.split(".")[1]
        is_accessible_for_free = True
        citation = generate_citation_from_doi(doi, style="apa", locale="en-US")
        provider = {"@id": "https://www.sample-data-repository.org"}
        publisher = {"@id": "https://www.sample-data-repository.org"}

        # Call convert to process data with additional properties
        additional_properties = {
            "url": url,
            "version": version,
            "isAccessibleForFree": is_accessible_for_free,
            "citation": citation,
            "provider": provider,
            "publisher": publisher,
        }
        return convert(
            file=metadata_file,
            strategy="EML",
            **additional_properties,
        )


Shared Conversion Scripts
-------------------------

When data repositories use a common metadata standard and adopt shared infrastructure, such as databases containing ancillary information, a shared conversion script can be used. These scripts reliably reference the shared infrastructure to create a richer SOSO record by incorporating this additional information. Below is a list of available scripts and their usage examples:

.. toctree::
   :maxdepth: 1

   examples/spase-HowToConvert


Notes
-----

**Adding Vocabularies**

The ``convert`` function only recognizes vocabularies that are specified within its implementation. You can view the source code for more details on these vocabularies. If you add additional vocabularies after conversion, ensure the ``@context`` remains valid JSON-LD.

**Leverage Partial Property Method Implementations**

Before building custom logic for unmappable properties, inspect existing strategy methods for partial templates you can adapt. For example, ``EML.get_subject_of`` sketches most of the ``subjectOf`` structure for an EML dataset, returning ``None`` only because ``contentUrl`` is not present in EML and must be supplied by the hosting repository.

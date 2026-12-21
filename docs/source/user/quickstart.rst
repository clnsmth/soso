.. _quickstart:

Quickstart
==========

Installation
------------

Install from PyPI::

    $ pip install soso


Metadata Conversion
-------------------

Pass a metadata file path and strategy name to ``convert()`` (see :ref:`api` for available strategies):

.. code-block:: python

    >>> from soso.main import convert
    >>> r = convert(file="metadata.xml", strategy="EML")
    >>> r
    '{"@context": ["https://schema.org/", {"prov": "http://www. ..."}]}'


Validating SOSO Markup
----------------------

Validate a JSON-LD file against the bundled SOSO SHACL shape (``soso_common_v1.2.3.ttl``) with ``soso.validation.validate``:

.. code-block:: python

    >>> from soso.validation import validate
    >>> result = validate(data_graph="record.jsonld")
    >>> result["conforms"]
    True
    >>> print(result["report"])

Pass ``shacl_graph="path/to/custom_shape.ttl"`` to validate against a custom Turtle SHACL shape instead.


Adding or Overriding Properties
-------------------------------

Some SOSO properties cannot be derived from a metadata record alone—for example, a dataset's landing page ``url`` in EML. Pass them (or override any top-level SOSO property) as ``kwargs``:

.. code-block:: python

    >>> kwargs = {"url": "https://sample-data-repository.org/dataset/472032"}
    >>> r = convert(file="metadata.xml", strategy="EML", **kwargs)
    >>> r
    '{"@context": ["https://schema.org/", {"prov": "http://www. ..."}]}'

Each strategy lists its unmappable properties under ``Notes`` in :ref:`api`.


Post-Processing the Output
--------------------------

For edits beyond top-level ``kwargs``, parse the returned JSON-LD string with ``json.loads()``, modify the dictionary, and serialize it back.


Repository Wrapper Example
--------------------------

In production, most repositories wrap ``convert()`` to inject repository-specific metadata:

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

Communities sharing a metadata standard and ancillary databases can build shared conversion scripts on top of ``soso`` to produce richer records:

.. toctree::
   :maxdepth: 1

   examples/spase-HowToConvert


Notes
-----

**Adding Vocabularies**

``convert()`` only emits ``@context`` entries for vocabularies it recognizes (see ``src/soso/main.py``). If you inject terms from other vocabularies after conversion, add them to ``@context`` yourself to keep the JSON-LD valid.

**Partial Property Templates**

Before writing custom logic for an unmappable property, check the strategy's source for partial implementations you can adapt. For example, ``EML.get_subject_of`` sketches most of the ``subjectOf`` structure and returns ``None`` only because EML lacks ``contentUrl``.


.. _support:

Getting Help
------------

For questions, bug reports, or feature requests, open an issue on the `GitHub issue tracker`_.

.. _GitHub issue tracker: https://github.com/clnsmth/soso/issues

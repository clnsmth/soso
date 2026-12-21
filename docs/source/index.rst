soso
====

Release v\ |version|. (:ref:`Installation <quickstart>`)

.. image:: https://www.repostatus.org/badges/latest/active.svg
   :alt: Project Status: Active – The project has reached a stable, usable state and is being actively developed.
   :target: https://www.repostatus.org/#active

.. image:: https://github.com/clnsmth/soso/actions/workflows/ci.yml/badge.svg
    :target: https://github.com/clnsmth/soso/actions/workflows/ci.yml
    :alt: CI pipeline status

.. image:: https://github.com/clnsmth/soso/actions/workflows/cd.yml/badge.svg
    :target: https://github.com/clnsmth/soso/actions/workflows/cd.yml
    :alt: CD pipeline status

.. image:: https://codecov.io/github/clnsmth/soso/graph/badge.svg?token=2J4MNIXCTD
    :target: https://codecov.io/github/clnsmth/soso
    :alt: Code coverage status

.. image:: https://zenodo.org/badge/666558073.svg
    :target: https://zenodo.org/badge/latestdoi/666558073
    :alt: Latest Zenodo DOI

.. image:: https://img.shields.io/pypi/v/soso?color=blue&label=pypi
    :target: https://pypi.org/project/soso/
    :alt: Package version

Convert dataset metadata into `Science On Schema.Org`_ JSON-LD markup and validate records against SOSO SHACL shapes.

.. _Science On Schema.Org: https://github.com/ESIPFed/science-on-schema.org

-------------------

Install from PyPI::

    $ pip install soso

Convert a metadata record and validate the resulting JSON-LD:

.. code-block:: python

    >>> from soso.main import convert
    >>> from soso.validation import validate
    >>> record = convert(file="metadata.xml", strategy="EML", url="https://example.org/dataset/1")
    >>> result = validate(data_graph="record.jsonld")
    >>> result["conforms"]
    True

See the :ref:`quickstart` for full usage, ``kwargs`` customization, and shared conversion scripts.

User Guide
----------

.. toctree::
   :maxdepth: 2

   user/quickstart

API Reference
-------------

.. toctree::
   :maxdepth: 2

   user/api

Contributor's Guide
-------------------

.. toctree::
   :maxdepth: 3

   dev/contributing

Maintainers Guide
-----------------

.. toctree::
   :maxdepth: 3

   dev/maintaining

Project Design
--------------

.. toctree::
   :maxdepth: 3

   dev/design

Code of Conduct
---------------

.. toctree::
   :maxdepth: 2

   dev/conduct

Release History
---------------

.. toctree::
   :maxdepth: 1

   CHANGELOG

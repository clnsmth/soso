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

For converting dataset metadata into `Science On Schema.Org`_ markup and validating JSON-LD records against SOSO SHACL shapes.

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

See the :ref:`quickstart` for full usage examples, customization via ``kwargs``, and shared conversion scripts.

The User Guide
--------------

This part of the documentation covers installation, conversion, validation, customization, and support.

.. toctree::
   :maxdepth: 2

   user/quickstart
   user/support

The API Documentation / Guide
-----------------------------

If you are looking for information on a specific function, class, or method,
this part of the documentation is for you.

.. toctree::
   :maxdepth: 2

   user/api

The Contributor Guide
---------------------

If you want to contribute to the project, this part of the documentation is for
you.

.. toctree::
   :maxdepth: 3

   dev/contributing

The Maintainer Guide
--------------------

If you are a project maintainer, this part of the documentation is for
you.

.. toctree::
   :maxdepth: 3

   dev/maintaining

Project Design
--------------

The project design documentation provides an overview of the project's
architecture and design decisions.

.. toctree::
   :maxdepth: 3

   dev/design

Code of Conduct
---------------

In the spirit of collaboration, we emphasize the importance of maintaining a respectful and inclusive environment.

.. toctree::
   :maxdepth: 2

   dev/conduct

Release History
---------------

.. toctree::
   :maxdepth: 1

   CHANGELOG

# soso

[![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active)
![CI](https://github.com/clnsmth/soso/actions/workflows/ci.yml/badge.svg)
![CD](https://github.com/clnsmth/soso/actions/workflows/cd.yml/badge.svg)
[![codecov](https://codecov.io/github/clnsmth/soso/graph/badge.svg?token=2J4MNIXCTD)](https://codecov.io/github/clnsmth/soso)
[![DOI](https://zenodo.org/badge/666558073.svg)](https://zenodo.org/badge/latestdoi/666558073)
![PyPI - Version](https://img.shields.io/pypi/v/soso?color=blue)

For converting dataset metadata into [Science On Schema.Org](https://github.com/ESIPFed/science-on-schema.org) (SOSO) JSON-LD markup and validating records against SOSO SHACL shapes.

## Quick Start

### Installation

Install from PyPI:

```bash
pip install soso
```

### Convert Metadata

Specify the metadata file path and conversion strategy (`EML` or `SPASE`), optionally passing repository-specific or override properties via `kwargs`:

```python
from soso.main import convert

record = convert(
    file="metadata.xml",
    strategy="EML",
    url="https://sample-data-repository.org/dataset/472032",
)
```

### Validate SOSO Markup

Validate a JSON-LD file against the bundled SOSO SHACL shape (or a custom Turtle SHACL shape):

```python
from soso.validation import validate

result = validate(data_graph="record.jsonld")
print(result["conforms"])
```

For full customization examples, wrapper patterns, and shared conversion scripts (such as the [SPASE-schema.org Conversion Script](https://soso.readthedocs.io/en/latest/user/examples/spase-HowToConvert.html)), see the [Quickstart Guide](https://soso.readthedocs.io/en/latest/user/quickstart.html).

## Documentation

- [User Guide & Quickstart](https://soso.readthedocs.io/en/latest/user/quickstart.html)
- [API Reference](https://soso.readthedocs.io/en/latest/user/api.html)
- [Release History](https://soso.readthedocs.io/en/latest/CHANGELOG.html)

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md), the [Contributor's Guide](https://soso.readthedocs.io/en/latest/dev/contributing.html), and the [Project Design](https://soso.readthedocs.io/en/latest/dev/design.html) documentation to get started.

## Code of Conduct

In the spirit of collaboration, we emphasize the importance of maintaining a respectful and inclusive environment. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and the full [Code of Conduct](https://soso.readthedocs.io/en/latest/dev/conduct.html) for details.

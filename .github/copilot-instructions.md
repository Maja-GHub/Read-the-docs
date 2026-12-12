# Copilot instructions

## Project context

This is a Read the Docs/Sphinx tutorial template for a fictional Python package, Lumache. The package example is in `lumache.py`; reStructuredText documentation is under `docs/source/`. Sphinx configuration is `docs/source/conf.py`, and `.readthedocs.yaml` builds with Python 3.10 and installs `docs/requirements.txt`.

## Setup and validation

Install documentation dependencies with `python -m pip install -r docs/requirements.txt`. Build HTML from the repository root with `make -C docs html`; generated output is under `docs/build/`. Sphinx doctests can be run with `make -C docs doctest` when documentation examples are present. No separate Python unit-test suite is configured.

## Working guidance

- Keep Sphinx references, toctrees, and API documentation consistent with `lumache.py` and the files under `docs/source/`.
- Follow the existing reStructuredText and Sphinx configuration patterns.
- Treat this as a tutorial/template repository; do not describe the fictional package as a production service.
- Report documentation-build or doctest failures explicitly.
- Never expose credentials or other secrets.

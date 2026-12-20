# Contributing to infermark

Thanks for helping improve infermark. Keep changes focused and include tests for
new benchmark behavior or report calculations.

## Development setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[all]'
pip install pytest ruff mypy
```

Run the test suite with:

```bash
pytest
```

Before opening a pull request, format and check the code with `ruff check .`.
Avoid committing benchmark output files or API credentials.

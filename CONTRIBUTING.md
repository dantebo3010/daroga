# Contributing to DAROGA

Thank you for helping improve DAROGA. Bug reports, documentation fixes, and
focused code contributions are welcome.

## Development setup

Use Python 3.10 or later:

```bash
python -m venv .venv
```

Activate the environment, then install the project and test runner:

```bash
python -m pip install -e . pytest
```

## Checks

Run the test suite and compile check before opening a pull request:

```bash
python -m pytest -q
python -m compileall -q agent.py daroga
```

## Pull requests

- Explain the behavior change and any operational or security implications.
- Add or update focused tests for behavior changes.
- Keep AWS inspection read-only unless a separately reviewed feature explicitly
  requires otherwise.
- Do not include real AWS identifiers, credentials, browser URLs, customer data,
  or generated migration reports from private infrastructure.
- Redact sensitive details from logs and issue attachments.

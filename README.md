# TaBar Pro

TaBar Pro is an engineering software project for ETABS model identification, Iranian code review, and Persian engineering report generation.

## Current scope

- ETABS E2K model reading
- Model identification
- Engineering unit conversion
- Project input readiness checks
- Desktop review workspace
- Model inventory reporting foundations

## Future scope

- Iranian Standard 2800 seismic checks
- INBC Part 6 loading checks
- INBC Part 9 concrete checks
- INBC Part 10 steel checks
- ETABS result-table import
- Persian Word reports
- AI-assisted review agents

## Install

```bash
pip install -e ".[dev]"
```

For the GUI:

```bash
pip install -e ".[dev,gui]"
```

## CLI

```bash
tabar-pro identify path/to/model.e2k
```

## GUI

```bash
tabar-pro-gui
```

## Tests

```bash
pytest -q
```

## Engineering rules

1. Canonical SI units are used internally.
2. Units are never inferred from numerical values.
3. E2K parsing is kept separate from engineering review logic.
4. Missing input data produces a not-evaluated result, never an assumed pass.
5. Reports format stored results and do not recalculate engineering values.
6. AI agents may review and propose, but may not approve or modify engineering results.

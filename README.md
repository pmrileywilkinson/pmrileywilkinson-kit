# pmrileywilkinson-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m pmrileywilkinson_kit.cli --help
```

```python
from pmrileywilkinson_kit.core import PmrileywilkinsonTool

tool = PmrileywilkinsonTool()
print(tool)
```

## Layout

```
pmrileywilkinson_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 pmrileywilkinson

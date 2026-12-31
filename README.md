# li-wenugg-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m li_wenugg_kit.cli --help
```

```python
from li_wenugg_kit.core import LiWenuggTool

tool = LiWenuggTool()
print(tool)
```

## Layout

```
li_wenugg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 li-wenugg

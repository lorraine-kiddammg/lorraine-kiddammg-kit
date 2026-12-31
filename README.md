# lorraine-kiddammg-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m lorraine_kiddammg_kit.cli --help
```

```python
from lorraine_kiddammg_kit.core import LorraineKiddammgTool

tool = LorraineKiddammgTool()
print(tool)
```

## Layout

```
lorraine_kiddammg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 lorraine-kiddammg

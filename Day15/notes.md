# Day 15 Notes: Filesystem Automation

## pathlib Basics

`Path` makes filesystem paths easier to inspect and manipulate.

```python
from pathlib import Path

source = Path("sample_files")
for path in source.iterdir():
    if path.is_file():
        print(path.name, path.suffix)
```

## Dry Run and Move

```python
def move_file(source, destination, dry_run=False):
    if destination.exists():
        print(f"SKIP: destination exists: {destination}")
        return

    print(f"{'PLAN' if dry_run else 'MOVE'}: {source} -> {destination}")
    if not dry_run:
        destination.parent.mkdir(parents=True, exist_ok=True)
        source.rename(destination)
```

## Extension Mapping

```python
categories = {
    ".log": "logs",
    ".txt": "documents",
    ".png": "images",
    ".jpg": "images",
}
category = categories.get(path.suffix.lower(), "other")
```

## Practice Steps

1. Create a test directory containing `.log`, `.txt`, `.png`, and hidden files.
2. Create `file_organizer.py`.
3. Add `--dry-run` using `argparse`.
4. Skip hidden files and directories.
5. Run dry-run first and verify no files moved.
6. Run without dry-run and verify existing destinations are not overwritten.

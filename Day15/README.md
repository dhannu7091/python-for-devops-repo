# Day 15: Filesystem Automation

## Learning Goals

- Automate filesystem tasks with `pathlib`.
- Find, organize, and archive files.
- Use dry-run mode before destructive operations.

## Tasks

1. Create `file_organizer.py`.
2. Accept a source directory and optional `--dry-run`.
3. Group files by extension into folders such as `logs`, `images`, and `documents`.
4. Skip hidden files and directories.
5. Log every move or planned move.
6. Do not overwrite existing files.

## Acceptance Criteria

- `--dry-run` makes no filesystem changes.
- Existing files are never overwritten.
- The script handles missing directories with a clear error.

# image-process

![Project preview](docs/project-preview.webp)

Actual command output with synthetic files.

`image-modified-date.py` recursively copies files to a destination and sets their access/modification timestamps to the source modification date; on Windows it also sets creation time (requires pywin32).

```sh
python image-modified-date.py <source folder> <destination folder>
```

Use a separate destination; existing files with matching relative paths may be overwritten.

[MIT License](LICENSE).

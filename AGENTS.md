# nanobot-portable

Build a portable Windows distribution of [nanobot-ai](https://pypi.org/project/nanobot-ai/) using Python embedded.

## Build workflow (`.github/workflows/build.yml`)

Single job on `windows-latest`:

1. **Download** Python 3.13.2 embedded package (64-bit) from:
   `https://www.python.org/ftp/python/3.13.2/python-3.13.2-embed-amd64.zip`
2. **Extract** contents into `nanobot-ai/` subdirectory.
3. **Enable `import site`** — edit `python313._pth`: remove or comment the `#import site` line so site-packages are discoverable.
4. **Install pip** — download and run `get-pip.py` under the embedded Python.
5. **Install nanobot-ai** — `python -m pip install nanobot-ai`.
6. **Clean** — recursively delete all `__pycache__` directories in the build tree.
7. **Create launcher scripts** — `start-gateway.bat` runs `%~dp0nanobot-ai\python.exe gateway`; `start-shell.bat` opens a new cmd window with `%~dp0nanobot-ai` prepended to `PATH`.
8. **Upload** the entire build directory as a GitHub Actions artifact named `nanobot-portable`.
9. **Package & release** — only on tag push (`v*`): zip the build dir and create a GitHub Release with auto-generated notes.

## Output structure

```
start-gateway.bat
start-shell.bat
nanobot-ai/
  ├── python.exe
  ├── python313._pth
  ├── ...
  └── Lib/
```

## Triggers

| Event | Action |
|---|---|
| Push to `main` | Build + upload artifact only |
| Push tag `v*` | Build + upload artifact + create GitHub Release |
| `workflow_dispatch` | Build + upload artifact only |

## Notes

- The embedded Python zip omits pip, `import site` is disabled by default — steps 3–4 fix both.
- `get-pip.py` URL: `https://bootstrap.pypa.io/get-pip.py`
- Artifact retention: 7 days (adjust if needed via `retention-days`).
- Release zip is named `nanobot-portable-<tag>.zip`.

BinScope Studio Free

BinScope Studio is a local GUI for static triage of executable files. It reads files as data and never launches or modifies the selected sample.

## Features

- GUI file selection and configurable ASCII / UTF-16LE string extraction
- ELF, PE, and Mach-O header identification, architecture and entry-point metadata
- PE and ELF section listing
- SHA-256, Shannon entropy, file metadata, and a hex preview
- JSON report export
- No telemetry, network access, or runtime dependencies beyond Python's standard library and Tkinter

This is an early free edition. It is not a decompiler or a replacement for a mature disassembler. Mach-O currently reports header metadata; section parsing and instruction disassembly are not included in this edition.

## Requirements

- Python 3.10 or newer
- Tkinter (usually included with Python on Linux; included with the official Windows and macOS installers)

## Run

```bash
python3 binscope.py
```

Open a file directly:

```bash
python3 binscope.py ./sample
```

On Linux, if Tkinter is missing, install your distribution's `python3-tk` package.

## Build native Linux or Windows apps

Build on the operating system you want to package. PyInstaller creates native, platform-specific executables; a Linux build does not produce a Windows `.exe`.

Linux (builds both editions if the local Pro source is present):

```bash
./build-linux.sh all
```

Windows PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\build-windows.ps1 -Edition all
```

Choose `free` or `pro` instead of `all` to build one edition. Artifacts appear under `dist/<platform>/<edition>/`. The build script uses PyInstaller 6.22.3. Linux executables should be built on the oldest Linux release you intend to support.

## Use

1. Choose a file with **Browse** or pass its path on the command line.
2. Set string length, output limit, and encodings in **Analysis options**.
3. Select **Analyze file**.
4. Inspect the overview, sections, strings, and hex preview tabs.
5. Use **Export JSON** to save the report locally.

The tool processes the selected file locally. It does not execute, upload, or alter the file.

## Free and Pro editions

The public GitHub package is the free edition and excludes Pro source. Pro is not being sold or represented as commercially available. See [PRO_EDITION.md](PRO_EDITION.md) for the feature boundary and roadmap.

The local development workspace may include an experimental Pro preview under `pro/`; that directory is ignored by Git and excluded from the downloadable Free ZIP.

## License

MIT. See [LICENSE](LICENSE).

# Warframe/OpenWF Update Patch Repair

Repairs incomplete Warframe update patches captured with **Ninja Capture Tool v1.0** for OpenWF/SpaceNinjaServer. NCT v2.0 is intended to integrate this functionality.

Validated against U44.0.1–U44.0.3. U45 and newer builds still require validation.

See [Internals](Warframe-Patch-Repair-Internals.md) for format research and implementation details.

## Requirements

Python 3.11+ is recommended. Keep the bundled `oo2core_9.dll` next to the script.

```text
py -m pip install -r requirements.txt
```

## Normal repair

```text
py warframe_patch_repair.py <patch> <base>
```

Example:

```text
py warframe_patch_repair.py "D:\GitHub\U44.0.x\44.0.2" "D:\Warframe\Original-Steam-Base"
```

Use the original, unupdated Steam base used for the capture, or its `Cache.Windows` directory. Normal repair modifies the patch in place, not the base. Executable type analysis is cached automatically in `TypeCache/` beside the script.

The script attempts to recover missing target manifests and assets. Unverified manifest coverage, unresolved assets or repair failures result in an incomplete run and a non-zero exit status. Ctrl+C cancels the repair while preserving completed files.

## Arguments

| Argument | Description |
| --- | --- |
| `root` | Patch or installation root; defaults to the current directory. |
| `base` | Original Steam base; required for normal repair. |
| `-h`, `--help` | Show help. |
| `-t`, `--patch-types-only` | Diagnostic FontCache-only repair without a base. |
| `--extract-metadata <output-dir>` | Extract available build metadata for research. |
| `--extract-packages <output>` | Extract only Packages.bin. |
| `-l`, `--openwf-log <path>` | Use current-session OpenWF 404 requests as fallback evidence. |
| `-n`, `--no-stripped` | Exclude stripped assets. |
| `-s`, `--only-stripped` | Export changed/new stripped assets without modifying the source patch. |
| `-o`, `--stripped-output <path>` | Specify a new output directory for stripped assets. |
| `--base-fingerprint <SHA256>` | Require the previously recorded H.TOC fingerprint of a verified base, not its entire installation. |
| `--type-cache <directory>` | Override the default executable type cache directory (`TypeCache/` beside the script). |
| `--no-type-cache` | Disable persistent executable type caching. |
| `--parallel-oodle` | Experimental concurrent Oodle decompression. |
| `-w <N>`, `--download-workers <N>`, `--download-threads <N>` | Download threads (1–1024; default 2). |

`--no-stripped` and `--only-stripped` are mutually exclusive. `--stripped-output` requires `--only-stripped` and a new directory. Extraction modes do not accept repair arguments. `--patch-types-only` does not accept a base or section filters.

## Examples

```text
py warframe_patch_repair.py <patch> <base> --no-stripped
py warframe_patch_repair.py <patch> <base> -s -o "D:\Exports\U44-stripped"
py warframe_patch_repair.py <patch> <base> -l "D:\OpenWF\trace.log"
py warframe_patch_repair.py <patch> <base> --type-cache "D:\WFPR-TypeCache"
py warframe_patch_repair.py <patch> <base> -w 4
py warframe_patch_repair.py <patch> <base> --base-fingerprint <SHA256>
py warframe_patch_repair.py <patch> --patch-types-only
```

Higher worker counts can consume substantially more RAM and may reduce throughput. Concurrent Oodle decoding is experimental and disabled by default.

## Metadata extraction

Use separate new output directories for the original Steam base and the updated installation:

```text
py warframe_patch_repair.py "D:\Warframe\Original-Steam-Base" --extract-metadata "U45-base-metadata"
py warframe_patch_repair.py "D:\Warframe\Live" --extract-metadata "U45-target-metadata"
```

The command collects available executable, build label, Packages.bin, dependency and language metadata, retained H.Cache/B.Cache manifests, relevant TOCs and small cache samples. See `report.txt` for results and diagnostics. Missing optional metadata is not an error. Full cache archives are not copied.

To extract only Packages.bin:

```text
py warframe_patch_repair.py "D:\Warframe\Live" --extract-packages "Packages.bin"
```

Neither extraction mode downloads files or modifies the installation.


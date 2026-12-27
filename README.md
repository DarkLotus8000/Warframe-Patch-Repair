# Warframe/OpenWF Update Patch Repair

Standalone repair script for incomplete Warframe update patches captured with **Ninja Capture Tool v1.0** for OpenWF/SpaceNinjaServer.

NCT v2.0 is intended to perform this repair internally. This standalone script remains useful for existing/archived NCT v1.0 captures, diagnostics, recovery, and format research.

The current implementation has been validated against **Warframe Update 44**, including U44.0.1 through U44.0.3. A future content update may change Packages.bin, B.Cache manifests, SHCC/Oodle framing, Cache.Windows, or Warframe.x64.exe type registration. Unsupported formats should be validated before parser support is widened.

For the detailed format notes and maintenance rationale, see [`Warframe-Patch-Repair-Internals.md`](Warframe-Patch-Repair-Internals.md).

## Requirements

Python 3.11+ is recommended.

```text
py -m pip install -r requirements.txt
```

`pycurl` provides the libcurl network transport used for official H.Cache/B.Cache and asset CDN downloads. Each download worker reuses one thread-local libcurl easy handle so compatible HTTP connections can remain persistent across many assets instead of reconnecting for every object. `pefile` and `capstone` are optional at runtime but recommended for matching `Warframe.x64.exe` type extraction. `google-crc32c` is used when its native C extension is available, giving CRC32C hardware/native acceleration; if that extension cannot be loaded, the repairer automatically keeps its built-in table-based Python CRC32C fallback. The release bundle also contains the pinned `oo2core_9.dll` used for Oodle decompression.

## Normal repair

```text
py warframe_patch_repair.py <update-patch-root> <original-base-root>
```

Example:

```text
py warframe_patch_repair.py "D:\GitHub\U44.0.x\44.0.2" "D:\Warframe\Original-Steam-Base"
```

The base must be the original, unupdated Steam base used for the update capture, or its `Cache.Windows` directory. Normal repair modifies the supplied patch in place.

Before parsing the target B.Cache set, the repairer also tries to establish complete manifest coverage from `H.Cache.bin`. A captured matching H.Cache is preferred; otherwise the official DE sentinel H.Cache is fetched for the observed manifest type. Both captured/local and official H.Cache inputs are capped at 16 MiB before decoding. An official H.Cache is trusted only when every already-captured B.Cache hash agrees with it. If it matches, any missing B.Cache families are downloaded by their exact H.Cache target hashes before normal repair continues. A valid captured H.Cache can also bootstrap a capture that contains no B.Cache manifests at all. If manifest coverage cannot be verified, the script may continue best-effort but the final status is incomplete/non-zero rather than `Repair completed successfully.`

## Extract metadata for format research

Run against the original Steam base and a separately updated installation, using a new
output directory for each build:

```text
py warframe_patch_repair.py "D:\Warframe\Original-Steam-Base" --extract-metadata "U45-base-metadata"
py warframe_patch_repair.py "D:\Warframe\Live" --extract-metadata "U45-target-metadata"
```

The command accepts an installation root or its Cache.Windows directory. It collects
the executable, optional loose build label, Packages.bin, Dependancies.bin (or
Dependencies.bin), Languages.bin and any retained H.Cache.bin/B.Cache.*.bin
payloads in loose files or H/B/F archives. The output directory must not exist.

- `loose/`, `cache-loose/`, `cached/<archive>/<entry-index>/`: original loose files
  and decompressed installed metadata entries; separate cache components and duplicate
  entries remain separate. If decoding fails, the original stored bytes are retained
  as `.raw` when readable.
- `tocs/`: TOCs containing matching metadata entries, or a bounded prefix of an unreadable-format TOC for research.
- `samples/`: up to one small stored and one small compressed ordinary asset per
  archive (64 KiB maximum per stored or decoded entry), with original bytes and
  decoded data when different. H samples also provide hash/type observations where
  the CommonHeader layout permits. The scanner reads only these selected payloads.
- `report.txt`: source archive/path/offset, sizes, SHA-256, scanned TOC counts,
  TOC magic/version, Packages diagnostics, missing installed metadata and actual errors.

Retained H.Cache.bin and B.Cache.*.bin entries are optional; their absence alone
is not an error and does not produce a missing-file message. Decoded headers
are checked for the observed H-only self-hash and parsed for version, sections
and H.Cache family/hash coverage. A matching embedded B.Cache hash without
independent self-hash verification is reported separately, not called a
verified match or a missing family. Identical payloads are inspected once
while their source files remain preserved. A verified decoded H.Cache can be
reframed as an uncompressed SHCC object in `reframed/`. This preserves the
existing payload and embedded hash; compression, CRC32C and container size
can differ without changing that hash. Existing compressed H.Cache objects
are also reframed; an already uncompressed object needs no duplicate wrapper.
A complete verified manifest in a non-H cache component is inspected too.
The research output is not installed into an OpenWF patch automatically.
B.Cache payloads are retained without
duplicating large files into new wrappers. Unknown formats remain available
as extracted bytes. Do not fabricate missing CDN manifests from TOCs:
TOCs alone do not prove section membership, CDN object sizes, stripped assets
or the complete original manifest byte layout. Obtain missing originals from
a matching NCT capture. `index.txt` is server-side update metadata and is not
searched for in installed caches.
Missing installed metadata and sample-only decode observations are recorded in
the report without per-file console noise. Actual TOC/read/metadata-decode
errors or an entirely empty metadata export return non-zero. No full cache
archives are copied.

For just the root Packages.bin H-cache entry, `--extract-packages <output.bin>`
remains available. The padding calculation follows
[LotusLib's deterministic locator](https://github.com/Puxtril/LotusLib/commit/3bf5ee1ffd02ac64b0c714a057fefe1422ed4089).
Normal repair still accepts only v46. The older structurally validated v46 locator
remains a fallback until the seeded approach has been checked against real fixtures.
A successful diagnostic on a newer version is not a declaration of repair support.

Neither extraction mode downloads files or alters existing installation files.

## Repeated analysis of the same build

Optional `--type-cache DIRECTORY` saves the executable's extracted type tables
as JSON for reuse in subsequent repairs. The identity includes the executable
SHA-256, repair-script SHA-256 and installed Capstone/pefile versions.
A changed executable, parser or dependency causes fresh analysis. Missing,
invalid or unwritable cache files are non-fatal. The default does not create
a persistent cache or hash the executable an extra time.

On a CPU with 12 logical cores, `-w 12 --parallel-oodle` permits up to 12
independent CDN workers to overlap native decompression. It does not parallelize
the disk-ordered base scan or a single Oodle stream. Each active download may
retain its response and decode buffers, so benchmark against the default
worker count on the actual disk and network before using it routinely.

```text
py warframe_patch_repair.py "D:\Patch" "D:\Steam-Base" --type-cache "D:\WFPR-TypeCache"
```

## Arguments

| Argument | Description |
| --- | --- |
| `root` | Warframe/update-patch root. Defaults to the current directory if omitted. |
| `base` | Original unupdated Steam-base root or `Cache.Windows` directory. Required for normal repair. |
| `-h`, `--help` | Show command-line help and exit. |
| `-t`, `--patch-types-only` | Diagnostic FontCache-only repair without base comparison. |
| `--extract-metadata <output-dir>` | Collect available loose and cached research metadata from an installation; no base or repair arguments. |
| `--extract-packages <output>` | Extract only the root Packages.bin H-cache entry; no base or repair arguments. |
| `-l`, `--openwf-log <path>` | Exact current-session OpenWF trace used only as a final type fallback. |
| `-n`, `--no-stripped` | Repair service + packed sections while excluding stripped entries. |
| `-s`, `--only-stripped` | Export only changed/new stripped-section assets to a separate OpenWF/Content tree. H.Cache/B.Cache completion is staged temporarily so the source patch is not modified. |
| `-o`, `--stripped-output <path>` | With `--only-stripped`, use this exact new output directory. |
| `--base-fingerprint <SHA256>` | Optional previously verified original-base H.TOC fingerprint. Mismatch aborts before patch modifications. |
| `--type-cache <directory>` | Optional content-addressed PE type-analysis cache for repeated runs. |
| `--parallel-oodle` | Experimental independent native Oodle calls in CDN worker threads; serialized by default. |
| `-w <N>`, `--download-workers <N>` | Parallel manifest CDN asset downloads. Defaults to **2**; use `1` for sequential downloading/debugging. Accepted range: 1-16. |

### Argument rules

- `--patch-types-only` cannot be combined with a base path or manifest section filters.
- `--no-stripped` and `--only-stripped` are mutually exclusive.
- `--stripped-output` requires `--only-stripped`, and the destination must not already exist.
- `-w` / `--download-workers` accepts 1-16. The default is 2, matching the official PC updater's aggressive two-fetch-worker behavior observed during reverse engineering. Each worker can hold one complete CDN object in memory while it is verified/saved, so very high worker counts trade additional memory for possible throughput and are mainly intended for experiments/debugging.
- `--base-fingerprint` requires normal repair mode and a 64-hex SHA-256 value. The fingerprint covers the names and complete bytes of original-base `H.*.toc` files, not `H.*.cache` payloads or a verified Steam manifest. It is a consistency check, not proof that the base is authoritative.
- Long-option abbreviation is disabled; standard `argparse` short-option behavior is otherwise retained.

## Examples

```text
py warframe_patch_repair.py <patch> <base> --no-stripped
py warframe_patch_repair.py <patch> <base> --only-stripped
py warframe_patch_repair.py <patch> <base> -s -o "D:\Exports\U44-stripped"
py warframe_patch_repair.py <patch> <base> -l "D:\OpenWF\trace.log"
py warframe_patch_repair.py <patch> <base> -w 1
py warframe_patch_repair.py <patch> <base> -w 4
py warframe_patch_repair.py <patch> <base> --base-fingerprint <previously-recorded-64-hex-value>
py warframe_patch_repair.py <patch> --patch-types-only
```

## Original-base identity (optional)

A normal run prints `[Base] H.TOC fingerprint: <SHA256>` before patch modification.
After independently verifying that an original, **unupdated** Steam base is correct,
record that fingerprint with the base's Steam manifest ID in your preservation notes.
On subsequent runs, pass `--base-fingerprint <SHA256>` to stop early if the base TOC
metadata differs (for example, when the wrong base directory was selected).
The fingerprint is independent of absolute path and timestamps, and reading it does
not modify the base. It does **not** authenticate the Steam depot, nor does it hash
entire backing `.cache` archives. Without a supplied pinned value, the fingerprint
is informative only and cannot determine whether the selected base is correct.

## Interrupting downloads

During parallel CDN completion, Ctrl+C cancels queued work and signals active workers.
Workers check cancellation during libcurl transfers, retry delays, disk-space waits,
and atomic writes; already completed objects remain intact, and interrupted temporary
files are cleaned up. Main exits with status `130`. An in-progress native verification
or operating-system filesystem call must finish before it can observe cancellation.
Completed asset-result rows retain path order; per-worker retry/warning messages are
printed immediately using a shared console lock. A worker waiting for disk space
prints one `[Waiting]` message and one `[Resumed]` message on recovery (instead of
competing with other workers' transient progress lines).
The previous high-rate `[Completion] Processing ...` status spam is no longer printed
after planned downloads; the section summary still reports every candidate.

## Important behavior

- `H.Cache.bin` is used as the meta-manifest for B.Cache coverage. Matching is proven against every captured B.Cache hash before missing manifest families are recovered; a valid captured H.Cache can bootstrap the family set when no B.Cache manifests were captured. Captured/local and official H.Cache inputs share the same 16 MiB size limit.
- The complete target B.Cache set is then the authoritative target path/hash inventory. The family set is derived from H.Cache rather than hard-coding the 19 families observed in U44. Unverified coverage makes the run incomplete even if every discovered asset otherwise succeeds.
- Manifest version **14** is the only accepted format. It was directly verified across all **38/38** supplied U44.0.1/U44.0.2 manifests, including the large decoder-type-12 families.
- Manifest discovery accepts unsuffixed Windows/DX manifests and `B.Cache.Windows_<ASCII-alphanumeric-token>.bin`; DX11/DX12 suffixes and malformed Windows suffixes are rejected. Missing DX11 and DX12 manifests are recovered independently from verified H.Cache metadata, and their `Content/9` / `Content/A` type evidence remains isolated.
- The owning manifest determines the CDN namespace. Language-looking filenames do not override it; `_xx` is an observed U44 family and maps to `Content/0_xx`. U44.0.1/U44.0.2 do not expose a separate `B.Cache.LanguageVO` family: dialog/audio assets are carried by the existing Windows language/variant manifests, so an `_en.wav` owned by `B.Cache.Windows_zh` remains in `Content/0_zh`.
- Decoded manifest payloads and Oodle SHCC chunk payloads require exact consumption; unexplained trailing bytes are rejected.
- Packages.bin version **46** is the only accepted Packages layout.
- Packages ambiguity is decided before format parsing. Multiple integrity-valid Packages objects stop the run instead of selecting a stale supported one.
- A single integrity-valid unsupported/changed Packages layout is fatal.
- Missing or integrity-broken Packages metadata remains non-fatal because other type evidence can still complete a repair.
- Existing/downloaded objects must pass exact container/hash verification. CRC32C uses the native `google-crc32c` C backend when it is actually available; otherwise the built-in Python implementation remains the compatibility fallback.
- Manifest entry `info` metadata is retained. For the evidenced U43/U44 layout, the low **29 bits** are the exact CDN object size. U43 `/Lotus/Videos/ShrinesIntro.bk2` is the boundary fixture: `info = 0xB0466F76`, while its observed H+F payload sizes plus direct-container framing total **273,051,510 bytes = 0x10466F76**, proving that bit 28 is size bit 28 rather than a metadata flag. Bits 29/30/31 correlate with H/B/F participation respectively.
- Before asset downloads begin, the repairer checks which selected objects are already valid/copyable and prints the remaining manifest CDN file count and total byte size. Final non-mutating preflight outcomes such as already-valid local objects and unresolved types are cached for the result pass, avoiding an immediate duplicate validation read. Manifest CDN transfers use **2 bounded workers by default** (`-w 1` restores sequential behavior). PyCURL/libcurl keeps one reusable easy handle per worker thread; the old forced `Connection: close` behavior is gone, allowing libcurl to reuse compatible persistent connections across successive assets. Completed CDN results are displayed permanently in logical-path order (including numbered ability assets), regardless of which worker finishes first. A finished result may be held briefly until earlier paths finish; downloads and the transient bottom `[Download]` progress row continue independently. The row is restored after result/retry/warning messages and reports combined progress, smoothed speed and ETA. Per-file verification/saving rows are suppressed while the aggregate row owns the console. Native Oodle decompression is serialized behind the concurrent network transfers rather than assuming undocumented thread-safety for the shared DLL handle. Verified response-size mismatches adjust the running total instead of silently corrupting progress. Direct OpenWF-404 fallback objects remain outside that manifest-derived total.
- Type/metadata ambiguity is not guessed away. Same-path type evidence can cross `Content/0*` language namespaces only when all observed types agree; conflicting language-family evidence stays unresolved.
- Writes are atomic; low/full-disk handling preserves a 64 MiB reserve.
- Parsed manifest summaries show the observed version, for example `v14`, alongside service/packed/stripped counts.
- Run-mode combinations, the supplied Steam base/`Cache.Windows` (including the presence of at least one usable regular `H.<package>.toc` file), and an explicit OpenWF log are validated before H.Cache/B.Cache completion can modify the patch. `run()` enforces the same mode contract as the CLI for direct callers.
- The modern Cache.Windows reader supports the encodings observed in the fully scanned original, unupdated Steam base used for the U44 validation runs: raw/stored blocks and blocks matching the observed Oodle `0x8C` marker. That scan covered **95 archives, 1,089,950 live entries and 1,592,680 blocks** with **267,860 raw/stored, 1,324,820 `0x8C` Oodle-classified, 0 LZ/LZF-compatible, 0 unknown and 0 scan errors**. The scanner classified `0x8C` blocks by the observed marker rather than decompressing every block solely for codec identification. Other compressed encodings now fail closed instead of being guessed as legacy LZ/LZF.
- Unverified B.Cache coverage, unresolved types, unknown base classification, and parse/download failures make the run incomplete and return a non-zero status. Ctrl+C returns 130.

## Tests

From the project root:

```text
py -B -m unittest discover -s tests -v
```

From inside the `tests` directory:

```text
py -B -m unittest discover -s . -v
```

Or run the file directly from `tests`:

```text
py -B test_warframe_patch_repair.py -v
```

The focused suite contains **131 tests** covering H.Cache parsing/self-hash validation, missing-manifest completion including independent DX11/DX12 recovery, captured-H.Cache-only bootstrap, fail-closed/unverified coverage status, end-to-end non-destructive stripped-manifest staging, bounded captured/official H.Cache inputs, fail-fast run/base/OpenWF-log validation, latest-session OpenWF 404 scoping, B.Cache-over-H.Cache content-root precedence, Packages compatibility boundaries, manifest v14, real U44 language-manifest structure and 29-bit CDN-size metadata, `_de`/`_xx` namespace ownership, VO-style language-manifest ownership, cross-language same-path type resolution with ambiguity rejection, DX11/DX12 type-evidence isolation and base-package namespace mapping, strict manifest filename grammar and duplicate-family rejection, direct and outer-`0x43` SHCC CRC/hash validation, Oodle trailing-payload rejection, raw framed Cache.Windows blocks and intentional fail-closed rejection of valid legacy LZF, manifest CDN planning/global progress retry accounting, pinned-bottom aggregate progress with path-ordered finished-asset rows, cooperative Ctrl+C cancellation of queued/running workers, consolidated disk-wait messages, optional base-TOC fingerprint verification, preflight-result reuse, shared manifest type-fallback resolution, configurable two-worker concurrency/sequential fallback with deterministic output ordering and the `-w` alias, libcurl connection-handle reuse, redirect-body isolation and transient-HTTP retry behavior, transient-line cursor restoration after stale-tail erasure, native/google CRC32C selection with Python fallback, atomic-write/disk-full retry safety, Windows-safe generated CDN path rejection, malformed Cache.Windows TOC numeric-field rejection, cache-entry backing-file bounds rejection, optional EXE-extractor failure normalization, and filesystem-enumeration diagnostics.

The `-B` flag prevents the test runs themselves from creating `.pyc`/`__pycache__` files. The test harness also suppresses transient repair-progress output so verbose `unittest` rows remain readable; on Windows it enables console VT processing up front so Python 3.14 can retain its normal colored `ok`/`OK` output without depending on repair progress as a side effect. `.gitignore` still excludes Python cache/test-environment artifacts from Git, while `.gitattributes` keeps source/docs on LF and marks bundled binaries as binary.

## Future-build note

If U45+ changes manifest version 14, Packages version 46, SHCC/Oodle framing, Cache.Windows, or Warframe.x64.exe registration patterns, validate the new real format first. Do not widen version checks merely to make a new build run.


## U43 manifest/cache research helper

The full research bundle also includes `dump_u43_manifest_info.py`. It is a read-only helper for
correlating final-U43 `B.Cache` manifest `info` bits with a pre-U43 Steam-base `Cache.Windows`.

Keep the helper next to `warframe_patch_repair.py` and `oo2core_9.dll`, then run:

```text
py dump_u43_manifest_info.py "D:\U43 Research"
```

The research root should contain one pre-U43 `Cache.Windows` directory with the available
`H.*`, `B.*`, and `F.*` `.toc`/`.cache` files plus the final-U43 `B.Cache*.bin!<hash>` objects.
The helper validates every cache file/range referenced by the TOCs, then reads/decompresses
matching H-cache payloads and compares their leading hashes with the final-U43 manifest hashes.
Standard CommonHeaders are decoded further for type metadata; known non-CommonHeader H payloads
remain valid hash evidence rather than being mislabeled as parser failures.

The normal correlation outputs are followed by a focused bit-28 probe. For every bit-28 candidate
the helper compares same-extension/same-cache-family peers, expands CommonHeader source-path and
attribute fields, records H/B/F TOC sizes, samples a few nearby cache payloads, and searches any
`CachePlan.txt` below the research root for the candidate path. Optional cross-build probing can
also be supplied without changing the main U43 dataset:

```text
py dump_u43_manifest_info.py "D:\U43 Research" ^
  --compare-manifest-dir "D:\U44.0.1 b.cache" ^
  --compare-manifest-dir "D:\U44.0.2 b.cache"
```

Each comparison directory should contain one extracted build's `B.Cache*.bin!<hash>` objects.
The helper is read-only and does not modify game/cache files. If multiple `Cache.Windows`
directories are below the research root, select the intended pre-U43 base with `--cache-dir`.

The helper intentionally remains a separate research frontend. It imports the production
`warframe_patch_repair.py` module and reuses its real manifest, SHCC/Oodle and Cache.Windows
parsers, so the binary-format logic is not duplicated. Keeping the expensive CSV/CachePlan/
cross-build experiments outside the normal repair CLI lets research assumptions change without
adding risk or surface area to ordinary patch repair. Proven findings that affect correctness can
then be moved into the repairer itself.

Zip and return the generated `u43_analysis_output` directory for analysis.

### Long paths and disk space

Windows repair and extraction roots use extended-length absolute drive/UNC paths
(`\\?\` / `\\?\UNC\`) so nested cache assets do not depend on the legacy
260-character MAX_PATH setting. Individual filesystem component and extended-path
limits still apply; paths are not renamed. The output volume is checked against
planned CDN bytes (an estimate, because replacements may reclaim space). Existing
per-object disk-full waiting and atomic replacement remain in effect. Metadata
exports check free space before each known-size write, preserve existing outputs,
and remove failed partial files. Loose executables and other non-parsed metadata
are copied and hashed in 1 MiB chunks. Temporary stripped-manifest staging checks
its own volume rather than assuming it shares the patch volume.

### Long-running stages

The existing cyan progress renderer now also reports base/EXE fingerprinting,
PE extension/native registration scans, Packages entity parsing, metadata TOC
scanning, large cache/SHCC decompression and research exports, and temporary manifest
staging. Transient lines remain disabled when output is redirected. Updates that
would be throttled skip expensive formatting and terminal-size queries. Metadata
extraction retains only selected entries, reads them in offset order through one
archive handle, and preserves each original TOC ordinal in the output path.

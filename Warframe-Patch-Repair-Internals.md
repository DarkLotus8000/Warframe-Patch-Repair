# Warframe/OpenWF Update Patch Repair Internals

Maintainer and reverse-engineering reference. The standalone repairer was validated
primarily against U44.0.1–0.3. U45 and later require real-file verification before
format gates are widened. See [README.md](README.md) for CLI usage and requirements.

# 1. Repair scope

Reconstruct the required **CDN object set** of an NCT update capture, not a complete
Warframe installation. Compare target B.Cache hashes with the original unupdated
Steam base; recover changed/new objects plus the observed FontCache exception.
Use captured objects, Packages.bin, matching EXE, original-base hints and an optional
current-session OpenWF log to resolve missing type IDs. Never substitute a different
build's bytes or fabricate metadata simply to make repair succeed.

---

# 2. Storage representations

- Original Steam base: `Cache.Windows/H.*.toc` and `H.*.cache` supply path/hash
  evidence and optional type hints. They are not CDN objects.
- Target patch: `Warframe.x64.exe` and `OpenWF/Content/{0,0_<language>,9,A}/...`.
  Content roots are checked only at `<root>/OpenWF/Content`, `<root>/OpenWF`,
  `<root>/Content` and `<root>`. Prefer B.Cache evidence over H.Cache-only roots;
  never recursively guess an unrelated patch.
- Target installation: represented by the target manifests during repair; a complete
  installed target is not required.
- CDN/OpenWF object: namespace + logical path + numeric type + modified-base64 hash
  (see §3). Installed metadata extraction is a separate research operation.

---

# 3. CDN object naming and modified base64

The 16-byte target digest embedded in a manifest/CommonHeader is encoded into the object name
using the game's modified base64 convention:

```python
base64.b64encode(data)
    .decode("ascii")
    .rstrip("=")
    .replace("/", "-")
```

The repairer calls this representation `b64m`.

The slash replacement matters because the hash is embedded in a URL/path-like object name.
The `+` character is left in the logical object name, but URL construction percent-encodes it
rather than allowing it to be interpreted as a space.

The numeric type ID appears in uppercase hexadecimal when the repairer generates a name:

```text
namespace + logical_path + "!" + TYPE_HEX + "_" + b64m_hash
```

The type is **not part of the 16-byte manifest hash**. It is separate metadata required to
construct the exact CDN object path.

This separation is the central reason the repair problem is difficult: the target manifests
can tell us the path and hash while still leaving us without the type number.

---

# 4. Namespaces: normal, language, DX11 and DX12

The repairer currently recognizes these target manifest families:

| Manifest family | OpenWF/CDN namespace |
|---|---|
| `B.Cache.Windows.bin` | `0` |
| `B.Cache.Windows_<language>.bin` | `0_<language>` |
| `B.Cache.Dx11.bin` | `9` |
| `B.Cache.Dx12.bin` | `A` |

Examples:

```text
B.Cache.Windows_de.bin -> Content/0_de
B.Cache.Windows_en.bin -> Content/0_en
B.Cache.Windows_xx.bin -> Content/0_xx
B.Cache.Dx11.bin       -> Content/9
B.Cache.Dx12.bin       -> Content/A
```

## 4.1 Observed U44 language/variant families

The U44.0.1 and U44.0.2 captures each contain the same 16 suffixed Windows manifest
families:

```text
de en es fr it ja ko pl pt ru tc th tr uk xx zh
```

Together with unsuffixed `B.Cache.Windows.bin`, `B.Cache.Dx11.bin` and
`B.Cache.Dx12.bin`, that makes 19 observed target manifest families in each capture.

The suffix is deliberately treated as an opaque namespace token rather than being checked
against a hard-coded language list. In particular, `_xx` is a real observed U44 family and
maps to `Content/0_xx`. This document does not assign a semantic meaning to `xx`; the
important repair behavior is to preserve the manifest family exactly instead of dropping or
renaming it because it does not look like an ordinary user-facing language code. The captured
`B.Cache.Windows_xx.bin` object is also byte-for-byte identical between the supplied U44.0.1
and U44.0.2 samples, illustrating that a hotfix does not necessarily replace every manifest
family.

Manifest discovery intentionally accepts `B.Cache.Windows.bin` and
`B.Cache.Windows_<ASCII-alphanumeric-token>.bin` without hard-coding the observed U44 tokens.
DX manifests are intentionally unsuffixed: only `B.Cache.Dx11.bin` and `B.Cache.Dx12.bin` are
accepted. This prevents malformed names such as `Windows__xx` or `Dx11_de` from being treated
as separate manifest identities that later collapse into the same CDN namespace.

## 4.2 Why language is not inferred from filenames

A filename can contain apparent language markers, but that is not authoritative enough to
select a namespace.

For example, something named like:

```text
F_en_sdf.png
```

must not automatically be treated as `Content/0_en` merely because `_en` occurs in the name.

The namespace comes from the manifest/cache family that owns the entry. This avoids crossing
language families when two logical paths or filename patterns resemble one another.

## 4.3 Namespace groups used by type learning

For some type-learning operations, namespaces are grouped so related Windows language
namespaces can share appropriate evidence while shader families remain isolated.

The important design constraint is that DX11 and DX12 are not allowed to collide with each
other or with ordinary `Content/0` evidence.

A type learned from a DX11 shader object must not become a generic answer for a DX12 shader
with the same suffix.

## 4.4 Voiceover language behavior

The supplied U44.0.1/U44.0.2 target sets do not contain a separate `B.Cache.LanguageVO` or
`B.Cache.VO*` family. Voice/dialog content is carried by the existing Windows language/variant
manifests. In particular, the retained `Windows_en` and `Windows_zh` manifests contain dialog/audio
paths, and manifest ownership remains authoritative even when a filename contains another language
marker. For example, an `_en.wav` entry owned by `B.Cache.Windows_zh` maps to `Content/0_zh`.

`LanguageVO` is therefore treated as launcher/runtime selection context, not as another manifest
namespace grammar. Do not hard-code the currently observed VO choices into repair logic; future
builds may add languages without changing the ownership rule.

---

# 5. Target B.Cache manifests

The target manifests are the repairer's authoritative inventory of target logical paths and
16-byte target hashes.

## 5.1 U44 structure currently parsed

For Update 44, the parser expects the SHCC-decoded manifest header to begin with:

```text
embedded object hash[16]
u32 version
```

followed by three sections in this exact order:

```text
service
packed
stripped
```

Each section begins with:

```text
u32 entry_count
```

Each entry is parsed as:

```text
u32 path_length
path[path_length]
manifest_hash[16]
u32 info
```

The `info` field is retained in `ManifestAsset`. Current U43 evidence establishes:

```text
bits  0..28  -> exact CDN object size in bytes
bit      29  -> H-cache participation
bit      30  -> B-cache participation
bit      31  -> F-cache participation
```

The 29-bit size boundary is directly proven by the supplied U43 data.
`/Lotus/Videos/ShrinesIntro.bk2` carries `info = 0xB0466F76`. Its matching pre-U43
`H.VideoTexture` payload is 134 bytes and its `F.VideoTexture` payload is 273,051,336 bytes.
For the directly comparable raw H+F VideoTexture objects, the CDN container is the H payload plus
the F payload plus 40 bytes of framing. Therefore the expected object size is:

```text
134 + 273,051,336 + 40 = 273,051,510 = 0x10466F76
```

Masking the manifest value with `0x1FFFFFFF` yields that exact value. Masking with the former
`0x0FFFFFFF` drops exactly `0x10000000` (256 MiB) and incorrectly reports 4,616,054 bytes.
This proves that bit 28 is the high size bit, not a fourth metadata flag. The earlier >16 MiB
`Packages.bin` fixtures proved only that the old 24-bit interpretation was too small; they did not
distinguish a 28-bit field from a 29-bit field.

The three remaining high bits correlate extremely strongly against the complete pre-U43 Steam
base: bit 29 with H participation, bit 30 with B participation, and bit 31 with F participation.
The hash-confirmed U43 classes are therefore represented by high-three-bit combinations for H,
H+B, H+F and H+B+F while bit 28 remains part of the byte size. The repairer currently needs only
the 29-bit size for download planning, so the H/B/F flag bits remain preserved in raw `info`
without becoming repair dependencies.

### U43 research fixture details

The U43 study used **19 final-U43 v14 B.Cache manifests containing 482,714 entries** and a
pre-U43 Steam `Cache.Windows` set with **95 H/B/F TOCs**. All 95 referenced cache files were
present and every live TOC range stayed within the corresponding file. Namespace+path indexing
of that base produced:

```text
H          482,346
B          367,710
F          222,434

H only      89,968
H+B        169,944
H+F         24,668
H+B+F      197,766
```

In that particular base, every B entry and every F entry was also present in H. This made the
four H/H+B/H+F/H+B+F classes especially useful for identifying the three high manifest bits.
There is an important provenance caveat: these TOCs belong to the **pre-U43 Steam base**, not to
the final U43 target. Path-only membership is therefore structural/correlative evidence rather
than direct target-side proof. The stronger confirmation comes from entries whose decoded H hash
exactly matches the final-U43 manifest hash; the H/B/F bit mapping remains consistent on that
hash-confirmed unchanged subset.

The research helper intentionally remains separate from the repair path. It can scan the entire
cache set, emit large CSVs, compare unrelated builds and inspect experimental correlations without
turning those diagnostics into production dependencies. Proven format facts are folded back into
this document and, where useful to repair correctness, into `warframe_patch_repair.py`.

Download preflight, worker scheduling and progress accounting are described in §25.

The parser reads the `u32 version` field explicitly and accepts only:

```text
version 14
```

That value is evidence-backed rather than guessed. All **38/38** supplied U44.0.1/U44.0.2
`B.Cache.*` manifests were directly decompressed and inspected, including the six large
decoder-type-12 families in both builds. Every one used manifest version 14, and every decoded
manifest payload was consumed exactly by the service/packed/stripped parser with zero trailing
bytes.

`UnsupportedManifestVersionError` is therefore a compatibility boundary. A future version such
as 15 must stop the repair before entry interpretation rather than being counted as one ordinary
manifest parse failure and ignored. Likewise, unexplained trailing bytes are rejected even when
they are zero: exact payload consumption is part of the observed U44 layout.

## 5.2 Why the section name is retained

The section is retained because CLI behavior depends on it:

- default: service + packed + stripped;
- `--no-stripped`: service + packed only;
- `--only-stripped`: stripped only.

The final report also breaks results down by section.

## 5.3 Duplicate entries

Manifest objects are deduplicated by:

```text
(namespace, logical_path, manifest_hash)
```

A duplicate occurrence is not automatically an error because the same target object can be
referenced more than once.

## 5.4 Multiple manifests for one family are different

The script refuses to continue if the capture contains more than one target manifest for the
same cache family/language.

For example, two different captured `B.Cache.Windows.bin!TYPE_HASH` objects would make it
unclear which target build is being repaired.

The repairer does **not** merge them and does **not** choose the newest filesystem timestamp.
That would turn stale capture debris into silent target-build selection.

## 5.5 H.Cache meta-manifest completion

`H.Cache.bin` sits one level above the B.Cache manifests. Its decoded header uses a 20-byte
prefix followed by grouped path/hash records. The repairer structurally parses that table and
selects only supported B.Cache paths; it does not hard-code the 19 families observed in U44.

The official sentinel object is requested using the manifest type already observed on the
captured B.Cache files. For U44 that is type `E`, producing:

```text
https://origin.warframe.com/origin/00000000/0/H.Cache.bin!E_---------------------w
```

Older target builds can therefore use their observed manifest type instead of forcing `E`. A
captured/local H.Cache object is preferred when available. The official DE object is used only
when the local copy is missing, unreadable, or does not match the captured target evidence. Both
captured/local and official H.Cache inputs are capped at 16 MiB before decoding. Official responses
check both Content-Length and actual streamed bytes; local files are size-checked and read through the
same fixed upper bound. This prevents a broken or unexpected input from consuming unbounded memory
before verification.

The sentinel filename deliberately does not carry H.Cache's real object hash. The repairer
therefore verifies its SHCC CRC32C and recomputes the embedded H-only object hash from the
decoded header payload before trusting the table.

Version matching is conservative. Every B.Cache manifest already present in the capture must:

1. exist in H.Cache under the same logical path; and
2. have exactly the same 16-byte target hash as the captured `B.Cache.*!TYPE_HASH` filename.

If any overlapping manifest disagrees, the H.Cache candidate is treated as another build and
no missing B.Cache files are downloaded from it. When all overlaps match, H.Cache becomes the
authoritative family inventory for that target and the repairer downloads each missing B.Cache
object by its exact H.Cache hash before parsing target assets.

The `/B.Cache.Windows.bin` entry is also the cache-manifest/build hash used by OpenWF. Printing
that value is useful diagnostics, but the repairer does not rely on that single entry alone when
other captured B.Cache hashes are available; all overlaps must agree.

This design fixes an important passive-capture limitation: the launcher can request individual
`0_<language>` assets without re-requesting that language's B.Cache manifest during the same
NCT session. H.Cache allows the standalone repairer to recover those omitted manifests without
guessing a language list or silently mixing builds.

A valid captured H.Cache can also bootstrap a capture with **zero initial B.Cache manifests**.
In that case there is no overlap set to compare, so the script trusts only the captured/local
H.Cache after its SHCC CRC and embedded self-hash verify; it does not fetch a live official
H.Cache and guess that it belongs to an otherwise unidentified historical target. The captured
H.Cache then supplies the complete B.Cache family inventory and exact target hashes.

If no H.Cache candidate can be verified, the script may continue best-effort with the B.Cache
manifests that are already present, but manifest coverage is explicitly marked `unverified`.
Unverified coverage forces an incomplete/non-zero result even if all discovered
assets succeed. A captured B.Cache with an unreadable SHCC or mismatched embedded
hash is recovered by exact object name only after H.Cache verifies the target
coverage. Unsupported decoded versions/layouts are not retried as corruption.

---

# 6. SHCC containers and object verification

A correct URL is not enough. Every downloaded or existing object must verify against the
expected target hash before it is trusted.

## 6.1 Normal SHCC form

The normal SHCC preamble is:

```text
53 48 43 43 1F 00 00 00
"SHCC" ...
```

The first chunk after the preamble contains the logical header. The first 16 bytes of that
header are the digest compared with the target manifest hash.

The normal direct SHCC representation uses a footer marker:

```text
0x52
```

followed by a stored CRC32C. The repairer recomputes CRC32C over the container up to, but not
including, the final four-byte CRC field.

A direct SHCC object is accepted only if:

1. the SHCC preamble is valid;
2. the footer marker is `0x52`;
3. CRC32C matches;
4. the header chunk can be decoded;
5. the embedded 16-byte hash equals the exact expected hash.

CRC32C prefers the `google-crc32c` C extension when `google_crc32c.implementation == "c"`.
The native checksum is updated in 1 MiB chunks, so excluding the stored four-byte footer does not
require a second full-object copy. If the extension is absent or only its non-C implementation is
available, the repairer uses its existing table-based Python CRC32C path. This keeps old/offline
repair environments functional while allowing hardware/native acceleration in normal installs.

## 6.2 Observed U44 whole-object `0x43` wrapper

Real U44.0.2 samples exposed another representation, observed for at least B7 HDR and 8B WAV
objects.

These objects do not begin directly with the SHCC preamble. Instead, the complete SHCC object
is Oodle-compressed and ends with an outer wrapper footer containing:

```text
[... compressed inner SHCC ...]
raw_size (u32)
0x43
crc32c (u32)
```

The repairer validates this representation by:

1. checking the outer `0x43` marker;
2. verifying the outer CRC32C;
3. reading the advertised raw size;
4. Oodle-decompressing the complete inner object;
5. requiring the decompressed object to begin with the SHCC preamble;
6. decoding the SHCC header chunk;
7. comparing the embedded hash with the exact expected target hash.

### Important U44 lesson

The decompressed inner representation is **not required to contain another ordinary `0x52`
footer/CRC**.

Earlier reasoning assumed that the wrapper contained a complete ordinary SHCC object. Real
U44 samples showed that treating trailing inner payload bytes as a second footer causes valid
objects to be rejected.

Therefore the current rule is:

```text
normal direct SHCC:
    verify inner 0x52 CRC + target hash

0x43 whole-object wrapper:
    verify outer 0x43 CRC + successful SHCC unwrap + target hash
```

Do not change this back unless later samples prove a different representation.

## 6.3 SHCC chunk types currently handled

The header decoder currently handles:

```text
chunk type 0 -> uncompressed
chunk type 2 -> Oodle-compressed
```

Any other chunk type is rejected rather than guessed.

That is another future-build checkpoint.

---

# 7. Oodle runtime policy

The full repair bundle contains:

```text
oo2core_9.dll
```

next to the Python script.

The repairer intentionally:

- does not download Oodle at runtime;
- does not search a Warframe installation for a random Oodle DLL;
- does not search LocalAppData or the system path;
- verifies the bundled DLL's exact expected size;
- verifies its pinned SHA-256 before loading it.

Current pinned values in the source are:

```text
size:   582656 bytes
SHA256: 19452ae1abae65e1305d3818354d4fae7b1200294322f0d9c6d5ddeb7bd9f978
```

The reason is reproducibility. A decompression failure should not secretly mean that the
machine happened to load a different `oo2core_9.dll`.

The Oodle block parser also requires exact compressed-payload consumption. Once the expected
decompressed chunk size has been produced, any unexplained trailing bytes inside that SHCC
chunk are rejected. This is evidence-backed: the supplied U44.0.1/U44.0.2 B.Cache set covers
38 manifest objects and 370 observed Oodle blocks, and every block consumed its payload
exactly. A future build that adds framing after the final block should therefore fail clearly
instead of being silently accepted as U44-compatible.

---

# 8. Original-base Cache.Windows comparison

Normal repair needs the original unupdated Steam base because target manifests alone describe
the target state, not the delta from the base.

## 8.1 Why only H caches are needed

The repairer scans:

```text
H.*.toc
H.*.cache
```

The H entry/CommonHeader is sufficient for the information normal repair needs:

- target-comparable 16-byte hash;
- optional same-path type hint.

The standalone repairer does not reconstruct CDN objects from B/F cache payloads.

An earlier reconstruction direction was intentionally removed because the update patch does
not contain a target `Cache.Windows` tree from which a correct target CDN representation could
be synthesized. Downloading the exact CDN object and verifying it is safer.

## 8.2 TOC format accepted by the current code

The code requires:

```text
magic = 0x1867C64E
version in {16, 20}
```

Entries use the current struct:

```text
<qqiiii64s
```

Conceptually this includes:

- cache offset;
- timestamp;
- compressed length;
- decompressed length;
- reserved field;
- parent directory index;
- 64-byte name field.

`cache_offset == -1` means the entry defines a directory node.

`timestamp == 0` is skipped as a deleted/duplicate style TOC entry, matching the behavior the
repair work derived from LotusLib references. Live file entries must also have non-negative cache
offsets, compressed lengths and decompressed lengths. Deleted non-directory
records are skipped before validating live-file metadata; directory records
are still processed regardless of timestamp. This validation happens before any cache
payload read so a malformed signed length such as `-1` cannot accidentally turn into an
unbounded `read(-1)` of the remaining archive.

`read_cache_entry_raw()` also checks each live entry against the actual backing `.cache` file
size before reading. An offset beyond EOF or a positive compressed range extending past EOF is
rejected immediately rather than issuing a potentially very large read and discovering the
short result afterwards.

## 8.3 Base namespace mapping from H package names

The cache package determines the namespace:

```text
...Dx11 -> 9
...Dx12 -> A
..._<2-3 letter language> -> 0_<language>
everything else -> 0
```

Examples include the normal H families and language-suffixed families such as
`H.Misc_en` / `H.Texture_en`.

This makes base comparison namespace-aware. The same logical path in `0_de` cannot satisfy a
`0_en` manifest entry.

## 8.4 Cache entry decompression

For the modern base-cache format exercised by the U44 repair validation, an entry can be:

- stored raw when the entry or framed block has equal compressed/decompressed sizes;
- framed into Warframe blocks using the observed 8-byte block header;
- Oodle-compressed, identified by the observed `0x8C` compressed-block marker.

A critical observed rule is:

> If a framed block advertises equal compressed and decompressed sizes, treat the block as raw
> stored data rather than sending it into Oodle decompression.

Without this distinction valid cache entries can fail decompression. Compressed blocks that are
neither raw/stored nor the tested Oodle form now fail closed as unsupported instead of being
guessed as another codec. The unframed single-block fallback is only attempted
at offset zero, not after a valid frame has been consumed. Block output must
match its advertised size and fit within the TOC entry's remaining output.

### Legacy LZ/LZF note

Older Warframe Cache.Windows data did use LZ/LZF-compatible compression; the retained U11.1.3
font-fix research is a concrete legacy example. That does **not** make LZ/LZF part of the modern
repairer's supported cache format.

To settle whether the fallback was still needed for the modern repair path, the original, unupdated
Steam base used for the U44 repair validation was scanned exhaustively through every live
TOC-addressable entry:

```text
Archives scanned      : 95
Entries scanned       : 1,089,950
Blocks classified     : 1,592,680
Raw/stored            : 267,860
`0x8C` Oodle-classified: 1,324,820
LZ/LZF-compatible     : 0
Unknown compressed    : 0
Scan errors           : 0
Entry bytes           : 51.3 GiB stored / 123.4 GiB logical
```

The scanner identified Oodle-classified blocks by the observed `0x8C` marker rather than loading Oodle merely to prove codec identity for every block. The important result for this decision was that every non-raw, non-`0x8C` compressed block was tested as a possible LZ/LZF stream and the exhaustive scan found **0 LZ/LZF-compatible**, **0 unknown**, and **0 scan errors**.

That real-format evidence is why the legacy `lzf_decompress()` fallback was removed. The modern
reader now accepts the raw/`0x8C` Oodle-classified forms observed in that tested base and reports an
unsupported-compression error for anything else. This is deliberately narrower and safer than
treating every non-`0x8C` compressed block as LZF.

This does **not** claim an exact historical update at which Warframe stopped using LZ/LZF. Older
cache work should continue to use real fixtures and format-specific tooling rather than assuming
the modern U44 reader applies to historical builds.

## 8.5 CommonHeader information

The beginning of a decoded CommonHeader contains the 16-byte hash used for base comparison.

The parser then advances through:

```text
16-byte hash
u32 source_path_count
repeated source paths
u32 attribute_len
attribute bytes
optional attribute terminator
u32 type field
```

Only the low 16 bits of the type field are currently used as the CDN/cache type hint.

### Hash comparison is more fundamental than type parsing

A very important design decision is that a CommonHeader can still participate in base hash
comparison even if the later metadata layout cannot be parsed far enough to recover the type.

In other words:

```text
first 16 bytes readable -> hash evidence may still be valid
later type metadata unreadable -> lose the optional type hint only
```

This prevents a type-parser limitation from incorrectly converting a clearly unchanged or
changed asset into an unknown asset. U43 research also showed that some readable H-cache payloads
are intentionally not standard CommonHeaders at all: service payloads and a large MissionDeck /
DropTable-style `16*n+1` family still expose the leading hash but no normal CommonHeader type
field. The production repairer therefore reports their type metadata as unavailable rather than
loosening the CommonHeader grammar to accept unrelated layouts.

The full U43 cache pass found **1,958** readable H payloads without normal CommonHeader type
metadata:

```text
opaque 16*n+1 payloads     1,936
service payloads              17
other non-CommonHeader         5
```

Of those, **1,934** had a base hash identical to the final-U43 target and therefore needed no
target type for delta repair. The remaining **24** were changed, and all 24 had an exact target
type independently visible in a captured final-U43 CDN/OpenWF object filename. Thus this fixture
contained no changed repair candidate whose success depended on forcing one of these special H
payloads through the CommonHeader type parser. This is useful evidence for keeping hash extraction
and type extraction separate, and for preferring an explicit unavailable type hint over a
permissive parser that could misclassify unrelated payload formats.

---

# 9. Base classification

For each target `(namespace, logical_path, hash)`:

| Result | Evidence |
| --- | --- |
| Unchanged | At least one readable matching base entry has the exact hash. |
| Changed | Readable same-path entries exist, none match, and relevant evidence is complete. |
| New | No matching base entry exists and the relevant TOCs were read completely. |
| Unknown | Read/decode failure or partial namespace scan prevents proving changed/new. |

Unknown assets are not guessed; they make full repair incomplete. Optional type
metadata failure alone does not invalidate a readable hash. Suppress conflicting
or incomplete same-path type hints. Group hints use all available language
evidence for actual repair candidates, including proactive FontCache.

Base indexing retains a single CacheEntry per ordinary path, promoting it to a
list only for duplicates. Compare raw 16-byte hashes; visit assets in archive/offset
order, reuse one stream and read repeated target paths once. Do not retain a
separate per-target-hash classification cache.

---

# 10. FontCache exception

Real U44 runtime requests proved that base-identical `/Temp/FontCache/` assets
can still be required during preprocessing. Add every selected manifest FontCache
asset not already classified changed/new. This works without an OpenWF log.
`--patch-types-only` exercises this diagnostic path without base comparison;
normal delta repair is preferred.

---

# 12. Type-resolution order

For a manifest asset, the current effective order is:

1. exact namespace/path type observed in the current captured patch;
2. same-path type observed elsewhere in the same namespace group, only when all observed types agree;
3. patch-local `Packages.bin` parent -> type evidence;
4. patch-local unambiguous filename/suffix evidence;
5. matching current `Warframe.x64.exe` mappings;
6. same-namespace/path original-base CommonHeader type hint;
7. same-path original-base namespace-group CommonHeader type hint, only when all hints agree;
8. exact current-session OpenWF 404 type hint, only when a log was explicitly supplied;
9. unresolved.

There is an additional optimization before ordinary resolution:

- if the patch already contains the exact `(namespace, path, hash)` object under one unique
  type, verify and reuse that exact object directly.

Patch and current-EXE evidence are closer to the target than older base hints.
For ordinary namespace group 0, try native EXE resolution before suffix rules.
DX namespaces use platform-aware rules, not generic native registrations.

---

# 13. Patch-local type learning

Record namespace, logical path, type ID, expected hash and filesystem path from
captured CDN filenames. Exact namespace/path, namespace-group/path and exact
namespace/path/hash reuse require one unambiguous observed type. Keep conflicts
ambiguous; never choose the first conflicting type.

For `/Lotus/`, `/EE/` and `/Temp/` paths, learn parent/type correlations from
Packages chains and filename patterns from matching EXE rows plus observed suffixes.
Mappings are scoped to namespace groups. Prefer the longest matching unambiguous
suffix; a generic ambiguous extension is not a permanent global mapping.
Same-path group evidence also covers root-level service objects such as Languages.bin.

---

# 14. Packages parent evidence

Only the child → parent index is required; decoding all property payloads is
unnecessary. Learn numeric types by following observed objects' parent chains
and retaining unambiguous parent/type consensus in the same namespace group.

A package-relative parent may terminate in `MissionRewardItemManifest` while the
EXE registers `/Lotus/Types/Game/MissionRewardItemManifest`. Try canonical native
paths first, then the terminal class name only if all matching EXE registrations
agree on one type. This is semantic evidence, not fuzzy filename matching.

---

# 15. Packages.bin v46 parser: verified U44 layout

The current standalone parser intentionally supports only:

```text
Packages.bin version 46
```

because that is the directory-block layout validated against real U44 repair workflows.

Earlier experimental fallback parsers were removed from the current source. Git history is the
right place to preserve unvalidated ideas; production repair should contain formats that are
known to work.

## 15.1 Fixed header checks

The current parser verifies:

```text
u32 @ 16 == 20      # header size
u32 @ 20 == 46      # Packages version
u32 @ 24 == 1       # flags
```

A version other than 46 is rejected.

This is deliberate. Do **not** change `version != 46` into a broad `version >= 46` test just to
make a future build run.

## 15.2 Why the locator does not use fixed build offsets

Real Packages.bin files are large and contain metadata/compressed regions before the entity
table. Hard-coding a byte offset from one build would be fragile.

The v46 locator now first attempts the seeded padding calculation introduced by
[LotusLib commit 3bf5ee1](https://github.com/Puxtril/LotusLib/commit/3bf5ee1ffd02ac64b0c714a057fefe1422ed4089).
It reads the u32 seed following flags, advances the unsigned 64-bit MMIX LCG
(state * 0x5851F42D4C957F2D + 0x14057B7EF767814F), and uses the high 32 bits
masked with 0xFF, 0x3FF, 0x3FF, 0x3FF and 0xF before the reference count,
compression buffers and entity table respectively. It bounds every skipped
region, validates the dictionary and parses the complete advertised directory
table before accepting a candidate. The normal seeded repair path collects parents
while validating the table, avoiding a second traversal. The existing U44-validated structural
locator remains the fallback if this calculation fails; real fixtures must
confirm the new locator before that fallback is removed.

The structural fallback anchors itself using structural invariants.

## 15.3 Zstandard dictionary anchor

The locator searches for the embedded full Zstandard dictionary magic:

```text
37 A4 30 EC
```

For a candidate dictionary offset:

```text
u32 immediately before dictionary -> comZ length
entity_count offset                -> dictionary_offset + comZ_length
u32 at entity_count offset         -> entity_count
```

Candidates with implausible lengths/counts are discarded.

## 15.4 Locating the entity table

After `entity_count`, the verified U44 sample contained nearby metadata before the directory
blocks. Instead of assuming the observed gap is universally 15 bytes, the code scans a small
bounded window (currently up to 8192 bytes) for a structurally plausible first directory block.

A candidate is accepted only after the parser can validate **exactly the advertised number of
entities**.

This is significantly stronger than accepting a position because one marker happens to match.

## 15.5 Directory-block structure

The v46 entity table is organized as shared-directory blocks.

The parser reads:

```text
u32 directory_length
directory bytes
u8  directory metadata
u32 entity_count_in_directory
```

Then each entity contains:

```text
u32 filename_length
filename bytes
3 bytes entity metadata
u32 parent_length
parent bytes
```

The one-byte directory metadata is intentionally treated as opaque.

### Why that byte is not hard-coded

One verified sample initially suggested a fixed marker such as `0x01`. Real U44.0.1 data later
contained `0x00` in other directory blocks, and the reference decoder simply advanced over the
byte.

Hard-coding `0x01` would therefore reject a valid real file.

That bug is exactly the kind of thing this document is intended to prevent from being
reintroduced.

## 15.6 Text decoding

Packages byte strings are decoded with latin-1 semantics after structural validation.

Most real paths are ordinary ASCII, but rejecting the entire table solely because one future
path has a high-bit byte would be unnecessarily fragile.

Embedded NULs/control-like path corruption are still rejected where appropriate.

## 15.7 Parent normalization

For each full child path:

```text
full_path = directory + filename
```

The parent is normalized as:

```text
empty parent        -> ""
absolute parent     -> parent as-is
relative parent     -> directory + parent
```

The resulting mapping is stored in `PackagesParentIndex.parents`.

Parent chains are followed with:

- cycle detection;
- a maximum depth of 128;
- stop on empty/missing parent.

## 15.8 Full structural validation before trust

The seeded path validates and collects parents in one traversal. The structural
fallback dry-parses a candidate before collecting the mapping. Both require exact
entity counts and at most 4096 unexplained trailing bytes; this guards against
false-positive table starts, not against changes in the total file size.

---

# 16. Packages.bin selection, ambiguity and version gating

Captured patches can accumulate stale objects. Selection therefore happens in two separate
phases:

1. validate each candidate object's SHCC/container integrity and verify that the embedded target
   hash matches the `Packages.bin!TYPE_HASH` filename;
2. only after object selection is unambiguous, parse the selected Packages payload format.

Behavior:

```text
0 integrity-valid -> Packages evidence unavailable; continue with other evidence
1 integrity-valid -> parse that one object's Packages version/layout
>1 integrity-valid -> fatal PackagesAmbiguityError before format parsing
1 valid object with unsupported version -> fatal UnsupportedPackagesVersionError
1 valid supported-version object whose validated layout cannot be parsed -> fatal UnsupportedPackagesLayoutError
```

The order matters. If a stale U44 v46 object and a current future v47 object are both intact, the
repairer must **not** discard the v47 object merely because its parser is unsupported and then
silently choose the stale v46 object. Both are valid captured target candidates, so the capture is
ambiguous and must be cleaned first.

A previous implementation also raised an ambiguity error inside the loader but accidentally
caught it in generic `RepairError` handling and continued without Packages evidence.
`PackagesAmbiguityError`, `UnsupportedPackagesVersionError` and
`UnsupportedPackagesLayoutError` are now re-raised through the normal run path. Missing or
integrity-broken Packages metadata remains non-fatal because the repairer can still use other
independent type evidence. Once one Packages object has passed full object integrity, however, a
format/layout failure is compatibility evidence rather than absence of evidence and must stop the
run.

Do not collapse these compatibility errors back into the generic non-fatal Packages warning.

---

# 19. Warframe.x64.exe extraction

The repairer can derive type mappings from the matching `Warframe.x64.exe` without launching or
modifying the game.

Optional dependencies:

```text
pefile
capstone
```

are listed in `requirements.txt`.

If they are unavailable, or extraction fails, normal repair can still continue using
patch-local evidence, Packages evidence, base type hints, and optionally OpenWF fallback.
`extract_type_tables_from_exe()` is the subsystem boundary: expected extractor failures already
use `RepairError`, while unexpected parser/emulator exceptions are normalized into `RepairError`
there so a changed future executable cannot crash the entire repair with a raw traceback.

## 19.1 Why the EXE is better than an embedded table

A hard-coded mapping snapshot from U44 would be convenient but dangerous:

- a type can change in a newer build;
- shader mappings can differ by platform namespace;
- native registrations can be added/removed;
- a stale table can return a plausible-looking but wrong CDN URL.

The matching executable is much closer to an authoritative description of the target build.

## 19.2 PE sections used

The extractor relies on PE information including:

```text
.text
.rdata
.pdata
```

`.text` supplies code to inspect/emulate.

`.rdata` supplies strings, tables and vtable-like data.

`.pdata` supplies function start information used while recovering native registration call
sites.

## 19.3 Small x86-64 evaluator

The extractor does not execute Warframe code natively. It contains a deliberately small x86-64
evaluator for the instruction subset encountered in cache-type getter functions.

It models registers, a synthetic stack, flags, direct calls/jumps and selected arithmetic/data
movement instructions.

The evaluator intentionally fails on unsupported behavior rather than pretending to emulate a
complete process.

Examples of unsafe situations include:

- indirect calls/jumps not modeled by the evaluator;
- accesses to runtime object fields outside the synthetic stack;
- unsupported condition codes/instructions;
- too many unknown runtime globals.

This failure behavior is a feature. An incomplete emulator should not manufacture a type ID.

## 19.4 Extension/pattern rows

One extraction path finds extension-list getters in `.text`/`.rdata`, resolves the associated
cache-type getter, and evaluates it for the Windows platform.

The result is a set of `TypePatternRow` values:

```text
type_id
patterns[]
note
```

Shader/platform-dependent getters are handled separately where the extractor can safely resolve
known platform namespace values.

Current shader platform labels include:

```text
0x9 -> DX11 (Content/9)
0xA -> DX12 (Content/A)
```

## 19.5 Native registered types

The extractor also reconstructs native type registrations.

At a high level it:

1. locates a known graphics-resource package string;
2. uses call-site voting to identify the native registration function;
3. scans direct call sites to that function;
4. identifies the surrounding function boundaries using `.pdata`;
5. gathers package/class strings and factory-related code references;
6. recovers a vtable;
7. resolves the cache-type getter slot;
8. evaluates that getter for Windows;
9. stores canonical native path -> type mappings.

Platform-dependent native getters that cannot be safely treated as generic Content/0 mappings
are skipped.

## 19.6 Matching EXE location

The standalone script currently looks only for:

```text
<supplied-root>/Warframe.x64.exe
```

Do not recursively select an executable from another build.

The extractor scans bounded ranges of one mapped image, decodes the fixed
RIP-relative extension getter directly, memoizes successful getter evaluations
by function/platform, and reuses factory-to-vtable results. Optional
`--type-cache DIRECTORY` stores completed tables under executable SHA-256,
script SHA-256 and Capstone/pefile versions. Failed analysis is not cached.
Without this option, no persistent cache I/O or additional executable hashing
occurs.

---

# 21. OpenWF trace-log handling

Optional `--openwf-log` supplies exact hashed 404 requests. Stream the log
once; retain unique request names and reset ordered current-session requests
at each `Using log file:` marker. No marker means no recovery candidates.
Historical count excludes names also present in the latest session.

Reject conflicting type hints for the same namespace/path/hash. Static
resolution wins; remaining exact 404s outside the repair candidate set can
go through direct recovery. Section filters apply to known manifest objects.
Index only manifest paths actually requested in the log, not the entire
manifest set.

---

# 22. Section filtering and stripped assets

## 22.1 Default mode

All three manifest sections are selected:

```text
service
packed
stripped
```

## 22.2 `--no-stripped`

The `stripped` section is excluded before base comparison.

This matters because omitted stripped assets must not later appear as "unknown" and make the
run incomplete.

The option is non-destructive. If a stripped object is already present in the patch, the script
does not delete it.

## 22.3 `--only-stripped`

Only stripped-section entries are selected and compared against the base.

Changed/new stripped assets are exported to a **new separate output tree**:

```text
<output>/OpenWF/Content/...
```

The source patch is used as an evidence/source pool but is not modified. Before H.Cache/B.Cache
completion, the script copies only the captured manifest metadata (`H.Cache.bin` and `B.Cache.*`)
into a temporary staging directory. Any official H.Cache or missing B.Cache downloads are written
there, the completed manifests are parsed, and the staging directory is removed before stripped
asset repair begins. This keeps metadata recovery from mutating the source patch.

If a required exact object already exists in the source patch and verifies, it is copied to the
export. Otherwise the repairer resolves/downloads it normally.

Without `--stripped-output`, the output directory is timestamped:

```text
YYYY-MM-DD_HH-MM-SS_stripped-assets
```

A custom destination must not already exist. This prevents accidental merging with an older
export.

---

# 24. CachePlan.txt

Not a correctness dependency: manifests supply target inventory and H caches
supply base classification. NCT may use it as an accelerator only if its
semantics are established.

---

# 25. Download planning and execution

- Preflight uses the normal exact-object/type/verification rules. Sum
  `info & 0x1FFFFFFF` for actual CDN candidates. Reuse final preflight results.
  Verified stripped exports may be copied from the preflight buffer; a planning
  call without a result consumer remains read-only. Free rejected buffers before
  downloading replacements or retrying failed verification. No persistent
  verification cache based on timestamps.
- CDN: `https://content.warframe.com/`. PyCURL/libcurl, up to 3 attempts,
  30-second connection timeout, low-speed limit 1 B/s for 30 seconds, up to
  5 redirects, normal TLS verification. Retry HTTP 408/425/429/500/502/503/504
  and failed body verification within the same budget. Never trust 200 alone.
- Reuse one thread-local easy handle per worker; resetting it preserves libcurl
  connection/DNS/session caches. Reset after each transfer to release callback
  references to response buffers. Default 2 workers (observed aggressive PC updater
  pool); `-w 1` sequential, up to 16. At most 2× worker count pending futures.
  Independent workers may each hold one response plus decode buffers.
- Oodle DLL initialization is synchronized; decompression serialized by default.
  Experimental `--parallel-oodle` permits independent calls from existing workers,
  not extra pools. Base disk reads stay ordered.
- Aggregate progress tracks committed and active bytes, wire speed, ETA and file
  count. Roll back provisional bytes on retry, adjust total for verified size
  discrepancies, and exclude direct OpenWF fallback objects whose sizes are unknown.
  Permanent result rows are emitted in deterministic path order without limiting
  worker scheduling. Suppress nested verify/save rows under aggregate progress;
  warnings and retry output use its message lock.
- Ctrl+C sets a shared cancellation event, cancels queued futures and joins
  active workers. Libcurl header/body/transfer callbacks, retry sleeps, disk
  waits and write loops check cancellation. Native calls or OS syscalls may
  finish first. CLI exit status 130.

---

# 26. Atomic writes and disk space

Save verified objects to same-directory `.wfpr-*.tmp` files, then
`os.replace()` the destination. Preserve the old object on failure/cancellation.
Retain 64 MiB free-space headroom, warn once per volume at ≤1 GiB free, and report
planned CDN bytes versus available space (an estimate; replacements can reclaim
space). Check actual write sizes and wait/retry disk-full failures without another
download. Check the temporary manifest staging volume separately.

Research exports use exclusive creation, check known-size writes, clean up failed
partial outputs and preserve successful exports. Reserve room for the report.
Loose non-parsed metadata is copied and SHA-256 hashed in 1 MiB chunks.

---

# 27. Windows paths

Use absolute extended-length drive/UNC paths (\\?\ and \\?\UNC\) at repair
and extraction roots before recursive enumeration. Validate ≤255 UTF-16 units per
component and ≤32760 total. Reject raw CDN names with empty, . or .. segments,
backslashes or colons before joining to avoid root/ADS reinterpretation. Do not
rename asset filenames to accommodate legacy MAX_PATH.

---

# 28. Console behavior

Reuse cyan counters and byte-progress rendering for scans, parsing, fingerprinting,
verification, transfers and large exports. Throttle formatting as well as redraws;
clear transient lines before nested operations or permanent messages. Erase stale
tails without flicker, return the cursor to the visible end, and honor NO_COLOR.
Disable transient rows for redirected output. Temporarily disable Windows
QuickEdit during long work. Errors are normalized to one console line.

---

# 29. CLI and base identity

See README and `--help` for current arguments. Standard argparse; no long-option
abbreviation, normal mutually exclusive mode groups, and identical mode validation
in direct `run()` calls. Validate original base and explicitly supplied trace
before modifying patch metadata. Stripped export requires a new output directory.

The H.TOC fingerprint is SHA-256 over sorted H TOC names, lengths and bytes with
a versioned preamble; reuse one read buffer. Optional `--base-fingerprint` must
match before patch writes. It identifies TOC metadata only, not backing cache
payloads, Steam depot authenticity or the entire game. Do not persist base
CommonHeader results using TOC fingerprint alone.

---

# 31. Known U44 validation results

The current design was developed using real U44 repair cases rather than synthetic format work
alone.

Important observed validation points include:

## U44.0.1

A repaired target completed with approximately:

```text
8,138 changed/new target objects
5,869 already present
2,269 downloaded
0 asset failures
0 skipped
```

## U44.0.2

One repair classification identified approximately:

```text
6,336 changed/new candidates
0 unknown base assets
```

U44.0.2 testing also exposed the special `0x43` whole-object wrapper behavior for real B7 HDR
and 8B WAV samples.

## U44.0.3

A full U44.0.3 repair against the original Steam base provided another real end-to-end validation:

```text
19/19 B.Cache manifests verified by captured H.Cache
489,082 unique target manifest objects
488,768 unchanged base objects
314 changed/new objects
0 unknown base objects
403 proactive FontCache additions
717 repair candidates
510 planned CDN downloads / 473.8 MiB / 2 workers
207 already present
510 downloaded
0 failed
0 skipped
0 manifest parse failures
verified + complete manifest coverage
```

The section accounting also balanced exactly: the 403 packed candidates were 207 present + 196
downloaded, while all 314 stripped candidates were downloaded. This run exercised the manifest
size planner, two-worker libcurl path, Packages/EXE/patch-local type evidence, language namespaces,
DX shader namespaces and a comparatively large stripped-asset update without unresolved types.

## FontCache follow-up

A runtime FontCache failure proved that base-identical FontCache objects can still be required
as CDN objects.

A later no-log FontCache coverage run processed:

```text
403 manifest FontCache candidates
263 already present
140 downloaded
0 failed
0 skipped
```

The exact counts are historical validation evidence, not future invariants.

---

# 32. Compatibility boundaries

Only validated formats are supported. A historical exact CDN object may no longer
be served; a 404 differs from parser or type-resolution failure. Preserve original
objects even when metadata survives. Do not broaden version gates, merge stale
manifests, choose ambiguous objects by mtime, infer namespace from a filename or
replace matching-build EXE evidence with hard-coded mappings.

---

# 33. U45 / future-build validation

1. Preserve the untouched Steam base, incomplete NCT target patch, matching
   executable, original H.Cache/B.Cache/Packages objects, NCT capture and
   current-session OpenWF logs.
2. Run `--extract-metadata <new-output-dir>` on base and updated installation
   separately (or `--extract-packages <output.bin>` for just root Packages).
   Compare actual TOC versions, cache framing, hash/type metadata, and captured
   executable mappings.
3. Check retained H.Cache/B.Cache payloads: structure, versions, exact entry
   consumption, family/hash coverage and namespace ownership. Check original
   B.Cache section ordering and info fields with real samples.
4. Read the actual Packages version. Verify seeded offsets and complete entity
   parsing against real files. New-version diagnostics are not production
   support; only add validated format paths.
5. Check native/extension PE extraction, unsupported instructions, shader namespace
   separation and direct SHCC 0x52/outer 0x43 verification across type families.
6. Run static repair first; test login, preprocessing/FontCache, languages,
   DX11/DX12 and residual server 404s on the repaired client. Update this guide
   with actual results and retain fixtures.

Metadata research scans H/B/F TOCs once, retains selected root metadata and at
most one stored/one compressed small ordinary sample per archive (64 KiB each),
reads selected payloads in offset order and releases TOC buffers before decoding.
Preserve separate components and source ordinals, raw bytes on decode failure,
and actual report errors. Missing optional files and unsupported experimental
diagnostics are not extraction failures.

For retained decoded H.Cache, verify MD5 over SHCC preamble + payload after
the embedded 16-byte hash. A valid header may be reframed as uncompressed SHCC;
embedded hash stays identical while container CRC32C and size can differ.
Require one header chunk ending at the footer. Report independently verified
B.Cache matches separately from mere embedded hash matches. Missing manifests
are not synthesized from TOCs: installed language/DX coverage does not prove
original stripped inventories, CDN sizes or exact manifest serialization.
`index.txt` is server-side update metadata and is not searched in installed caches.

---

# 34. Validation

Run `py -B -m unittest discover -s tests -v` from the repository root.
Tests cover the parser boundaries, target identity, section selection,
namespace/type ambiguity, cache reads and compression, downloads/retries,
cancellation, atomic writes, extraction, long paths and progress behavior.
See test source for individual cases rather than maintaining a duplicate list.

Keep real fixtures (U43/U44 and newer) for parser validation, complete Windows
repair/runtime tests, and representative HDD/SSD timing and peak-memory
measurements before claiming performance improvements or enabling experimental
concurrency by default. Synthetic fixtures alone do not prove native Oodle
behavior, new-build format compatibility or client acceptance.

---

# 39. NCT / NPT integration

NCT v2 is intended to integrate repair for incomplete captures. The standalone
tool remains a recovery path, format reference and regression oracle. NPT handles
file-level installation diffs, not CDN-object completeness; do not mix their
base semantics. Launcherless capture must establish target identity and manifest
coverage before downloading missing assets.

---

# 40. Research provenance for the integrated EXE type extractor

The one-file `_WarframeTypeExtractor` did not originate as a fresh speculative implementation in
this repair script. It was adapted from two project research-reference scripts retained during
development:

```text
find_types.py
wfemu.py
```

The recovered reference copies used for this maintenance audit have these SHA-256 values:

```text
ad7d90a171bbad646b1c50c49024504ef8d2349358b9ff56890f5074fe9e081f  find_types.py
2c58202f55f477b122a8c96137d33f7c3f343ce0296779d2c627e870ea164034  wfemu.py
```

`find_types.py` performs the higher-level cache-type discovery: it finds extension getters,
resolves platform-dependent type functions, and reconstructs native registered type mappings.
`wfemu.py` contains the small x86-64 evaluator and PE-image helpers used by that research path.
The repairer integrates the required behavior so those files are **not runtime dependencies**.

This provenance matters for future maintenance. If a newer `Warframe.x64.exe` breaks extraction,
compare the integrated code against the reference algorithm and the new executable pattern before
adding emulator instructions or heuristics. A raw extractor failure should remain optional/fallback
behavior unless real evidence establishes the new pattern. Do not replace target-build extraction
with a hard-coded U44 type table merely because that would be simpler.


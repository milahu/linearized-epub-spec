# Linearized EPUB Specification

`linearized-epub-spec` · Draft 0.3 · Independent EPUB 3.3 packaging profile

Linearized EPUB puts the parts of a book that are useful first near the beginning of its ZIP archive. A sequential reader can start with the text, add illustrations as they arrive, and then display the original scanned pages. It need not wait for the source files or the ZIP central directory.

**Authors choose paths. Packers sort paths.** A packer does not need to understand XHTML, parse the package document, walk the spine, or maintain a list of priority levels. Unpack a book, edit it, and apply the same two ordering rules to restore its layout.

## 1. Physical file order

1. Write `mimetype` first, uncompressed, with no extra field. Its entire contents are the 20 ASCII bytes `application/epub+zip`, without a newline or byte order mark.
2. Write all remaining files in ascending bytewise order of their complete UTF-8 archive paths.

Compare unsigned bytes, case sensitively, with `/` as the separator and no leading `./`. Do not use locale collation, case folding, natural numeric sorting, or a directories-first traversal. Sort the complete relative paths, not their basenames. Omit explicit directory entries; directories are implicit in the paths.

Order means the order of local file headers in the ZIP byte stream. Sorting only the central directory does not change what arrives first. The EPUB spine still determines the default reading order.

## 2. Example: a scanned book

This abbreviated listing shows physical file order. The gaps between page numbers stand for omitted examples, not missing files in a real book.

```text
mimetype
.gitignore
.nojekyll
META-INF/container.xml
config.toml
content.opf
git-init.py
index.xhtml
license.txt
readme.md
s/cover.avif
s/nav.xhtml
shell.nix
t/fulltext.xhtml
t/style.css
u/001.1.avif
u/001.2.avif
u/001.xhtml
u/002.xhtml
u/003.avif
u/003.xhtml
u/007.1.avif
u/007.xhtml
w/001.avif
w/001.xhtml
w/002.avif
w/002.xhtml
w/003.xhtml
w/007.avif
w/007.xhtml
w/203.avif
w/203.xhtml
x/allpages.xhtml
z/bin/scan.py
z/doc/build.md
z/src/scanner/__init__.py
z/tests/test_pages.py
```

This is a layout example, not a complete EPUB test fixture. AVIF illustrates the source project's image format. It is not a core EPUB 3.3 image type; supply applicable fallbacks or use core formats such as JPEG or PNG.

## 3. Root-level discovery

Keep the root small, but allow files that readers, contributors, build tools or hosting platforms need to find before they know the project's directory layout. Put bulk resources and implementation files in priority directories. **Only `mimetype` has a fixed position.** Neither `META-INF/container.xml` nor `content.opf` needs a particular entry number. Minimize the bytes that precede them instead.

| Path | Role |
| --- | --- |
| `mimetype` | Required EPUB identification file |
| `.gitignore` | Repository-wide exclusions, such as `/trash/` |
| `.nojekyll` | Empty marker for GitHub Pages when the root is the publishing source |
| `META-INF/container.xml` | Required EPUB package discovery document |
| `config.toml` | Project configuration, including the location of source files |
| `content.opf` | Package document for conventional EPUB readers |
| `git-init.py` | Generated helper for initializing a repository from a snapshot |
| `index.xhtml` | Optional custom reader; EPUB does not launch it automatically |
| `license.txt` | License notice |
| `readme.md` | Human-readable project introduction |
| `shell.nix` | Development environment discovered by `nix-shell` |

Project files are optional. Sort them exactly like publication resources: `.gitignore` precedes `META-INF/container.xml`, `config.toml` precedes `content.opf`, and `shell.nix` falls between `s/` and `t/`. No root-file allowlist or special sorting pass is necessary.

A required document need not have a required filename. For example, the package document is required, but the name `content.opf` is not. Place it at the root, after the container files and before `index.xhtml`, and identify its actual path in `META-INF/container.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container">
  <rootfiles>
    <rootfile full-path="content.opf" media-type="application/oebps-package+xml"/>
  </rootfiles>
</container>
```

Keep `s/cover.avif` before `s/nav.xhtml`. Compress the preview to roughly 100–500 kB; this is a target, not a minimum. Retain the high-quality front cover in the scan sequence, for example `w/203.avif` in a book with 200 numbered pages. The scan identifier follows the source sequence, not a fixed offset from the printed page count. The preview and full scan serve different purposes and are not duplicates.

## 4. Priority levels

Earlier paths have higher download priority. Use the following assignments for the resources present in a book. A level need not exist if there is nothing to put there.

| Level | Assignment | Examples |
| --- | --- | --- |
| `s/` | Startup resources | `cover.avif`, `nav.xhtml` |
| `t/` | Complete text and shared presentation | `fulltext.xhtml`, `style.css` |
| `u/` | Illustrated pages and their images | `001.1.avif`, `001.avif`, `001.xhtml` |
| `v/` | Reserved for future use | — |
| `w/` | Original page images and fixed-layout documents | `001.avif`, `001.xhtml` |
| `x/` | Views that depend on the complete page collection | `allpages.xhtml` |
| `y/` | Reserved for future use | — |
| `z/` | Source files and build environment | `bin/`, `data/`, `doc/`, `src/`, `tests/` |

The letters encode position, not abbreviations. A short directory name saves bytes in both ZIP headers for every entry and in references to shared resources. Changing `pages/` to `w/` saves eight filename bytes per entry across the local and central headers, or 8,000 bytes for 1,000 entries, before counting references.

### Intermediate levels

Only the single-letter levels have fixed assignments or reservations. Authors can insert additional top-level directories without renaming existing files or changing the packer. Append digits to a letter, for example:

```text
s/nav.xhtml
s0/fonts.css
s1/fonts/regular.woff2
t/fulltext.xhtml
u/001.1.avif
u0/captions.xhtml
w/001.avif
x/allpages.xhtml
y0/supplement.xhtml
y1/notes.xhtml
y2/credits.xhtml
z/src/build.py
```

This works because `/` (hex `2f`) sorts before `0` (hex `30`), and digits sort before the next lowercase letter. Every file under `s/` therefore precedes every file under `s0/`, which precedes `t/`. Use `s0/`, not `s/0/`, to create a sibling level. Use fixed-width suffixes if needed: `s10/` sorts before `s2/`.

Leave `v/` and `y/` unassigned in this draft. Their reservation does not prohibit `v0/` or `y0/`. Readers should not assume that the next directory is a known single-letter level.

## 5. Authoring for partial downloads

**Choose the earliest useful representation.** A 200 MB scan takes about 27 minutes to transfer at 1 Mbit/s. If the text and all its essential dependencies end within the first 500 kB, a sequential client can have them in about four seconds at the same ideal throughput. These numbers illustrate a design target, not a guarantee.

Make `t/fulltext.xhtml` readable without its illustrations. Include alternative text and reserve image dimensions where practical. The client can add images from `u/` without waiting for `w/`. Since `t/style.css` follows `t/fulltext.xhtml`, a client may initially show unstyled text. Put essential blocking styles earlier if necessary.

### Page identity and first use

**The basename identifies the image; the directory identifies its download priority.** Use a consistent page width across the book (`0001` through `1200` for 1,200 pages). Reserve `003.avif` exclusively for the full scan of page 3. Every extracted, cropped or derived page image takes a second number, even when there is only one: `003.1.avif`. This convention applies to numbered page assets, not named previews such as `s/cover.avif`.

Number extracts in reading order starting at 1. Prefer equal-width image numbers within each page when needed (`003.01.avif` through `003.12.avif`). This minor optimization preserves reading order during transfer; unpadded image numbers are allowed.

Store an image once, with the earliest page group that needs it in physical download order. For example, `u/002.xhtml` can reuse `001.2.avif`. If the illustrated version needs the full scan `u/003.avif`, omit `w/003.avif` and reference `../u/003.avif` from `w/003.xhtml`. Otherwise keep the full scan in `w/`. To enumerate full scans, select numeric-only image stems in both directories and sort by numeric page identifier, not archive path.

### Range coalescing

The shared page prefix groups newly introduced images immediately before the page XHTML. A range client can fetch that group in one contiguous request, from its first local header through the end of the XHTML entry. Reused images may require separate requests on a cold cache. Prefer first-use placement over duplicating bytes to make every group self-contained.

Place `x/allpages.xhtml` after the scans when its main value is a complete facsimile view. Unlike the full text, it may offer little without the page images. This layout deliberately favors the complete illustrated text over the first high-resolution scan.

Resolve references from the referring document, not the archive root:

| From | Reference | Target |
| --- | --- | --- |
| `content.opf` | `w/003.xhtml` | `w/003.xhtml` |
| `t/fulltext.xhtml` | `../u/001.2.avif` | `u/001.2.avif` |
| `u/002.xhtml` | `001.2.avif` | `u/001.2.avif` |
| `w/001.xhtml` | `001.avif` | `w/001.avif` |
| `w/003.xhtml` | `../u/003.avif` | `u/003.avif` |
| `x/allpages.xhtml` | `../u/003.avif` | `u/003.avif` |

## 6. Source snapshots and repacking

### Configuration precedes the source tree

Keep `config.toml` at the project root so a tool can locate the source tree without already knowing its name. For the layout in section 2, the relevant setting is:

```toml
source_directory = "z"
```

Resolve this path relative to the project root. A root-level `shell.nix` can read the same setting instead of hardcoding `z`. This minimal example assumes `nix-shell` is invoked from the project root:

```nix
{ pkgs ? import <nixpkgs> {} }:
let
  config = builtins.fromTOML (builtins.readFile ./config.toml);
in pkgs.mkShell {
  SOURCE_DIRECTORY = config.source_directory;
  shellHook = ''
    export PATH="$PWD/$SOURCE_DIRECTORY/bin:$PATH"
  '';
}
```

This example illustrates discovery, not a pinned build environment. The ZIP packer does not read the configuration to decide ordering.

### Git selects files; paths determine order

In the [epub-fxl-scanner workflow](https://github.com/milahu/epub-fxl-scanner/blob/main/bin/120-git2epub.py), the Git repository is the source of truth. Contributors review changes to individual files rather than diffs of a binary EPUB. Each EPUB is a build artifact: a snapshot of the selected Git tree plus generated files such as `git-init.py`.

Select the tree's files, add the generated files, then apply the same ordering rules to the complete set. Do not include `.git/` or untracked working files. A root `.gitignore` containing `/trash/` keeps local scratch files out of normal staging; it does not exclude files already tracked by Git.

After extraction, a contributor can inspect `git-init.py` and use it to initialize a local repository. A snapshot alone does not preserve the original commit history. Git, Nix and the helper are optional: readers and repackers need none of them. Never run build tools automatically when opening a book.

### Ordering an already selected file set

The following Python function implements the ordering rules. Its input is a collection of unique, valid, root-relative archive path strings, not host filesystem paths.

```python
def ordered_paths(paths):
    paths = list(paths)
    if paths.count('mimetype') != 1 or len(paths) != len(set(paths)):
        raise ValueError('expected one mimetype and no duplicate paths')
    paths.remove('mimetype')
    return ['mimetype', *sorted(paths, key=lambda p: p.encode('utf-8'))]
```

Write each file in the returned order. Preserve the directory structure. A repacker restores an existing layout; it does not turn an arbitrarily named book into a well-prioritized one.

For reproducible builds, also fix timestamps (for example `1980-01-01 00:00:00`), permissions, ZIP metadata, compression settings, and compressor versions. Stable ordering alone does not guarantee byte-identical output.

## 7. Sequential readers and ZIP writers

### Sequential delivery

A reader can start a normal HTTP GET for the **entire EPUB** and process the response as it arrives. It need not issue a preliminary range request, stop at 64 KiB or wait for the transfer to finish. Render the first available pages as soon as their required resources arrive, then continue processing the same stream. A small initial range is an optional client strategy, not a publication boundary.

Path order controls when bytes arrive. It does not guarantee that a ZIP library can read an unfinished archive. Many libraries seek to the central directory at the end. A sequential client instead processes local headers and caches resources as they arrive.

For reliable forward-only processing, writers should populate local sizes and CRC-32 values, avoid data descriptors (general-purpose flag bit 3), and use a seekable output file when necessary. In particular, a stored entry with an unknown local size has no reliable end marker in arbitrary binary data. Do not scan for ZIP signatures inside images. These are interoperability recommendations, not additional ordering rules.

### Random access

Keep the normal ZIP central directory. A range-aware reader can fetch the archive tail over HTTP and request individual pages without waiting for earlier levels. Neither HTTP ranges nor a separate offset index are required for sequential delivery.

For example, request `Range: bytes=-65536` and check for a valid partial response. If the end records identify directory bytes outside that response, fetch the missing bytes. Handle longer comments and ZIP64 records where applicable. If the server returns the whole archive instead, switch to sequential processing. Use a consistent representation across requests; do not combine ranges from different revisions.

Writers should keep central entries in physical order and omit unnecessary comments and extra fields. A central entry points to a local header, not directly to its payload. Fetch through the byte before the next physical header (or the central directory for the last entry), then parse the local header and use the compressed size to locate the data. Extend the range across adjacent entries to fetch a page group. No pointer at the front of the archive needs updating after repacking.

### Reader safety

Treat partial content as untrusted. Enforce path and decompression limits, reject conflicting entries, and check the completed archive against its central directory. Do not automatically execute a book's scripts or build tools. Isolate any custom reading interface from privileged application APIs.

## 8. Verification

Validate the complete publication with [EPUBCheck](https://www.w3.org/publishing/epubcheck/). Separately verify physical order: an ordinary ZIP listing can reflect central-directory order instead of local-header order.

```python
from zipfile import ZipFile, ZIP_STORED

# Use ordered_paths from section 6.
with ZipFile('book.epub') as book:
    entries = sorted(book.infolist(), key=lambda e: e.header_offset)
    names = [e.filename for e in entries]
    assert names == ordered_paths(names)
    assert not any(e.is_dir() for e in entries)
    assert entries[0].header_offset == 0
    assert entries[0].compress_type == ZIP_STORED
    assert book.read(entries[0]) == b'application/epub+zip'
    print('Entries using data descriptors:',
          [e.filename for e in entries if e.flag_bits & 8])
```

This smoke test assumes a well-formed ZIP. It does not validate local extra fields, compare local and central metadata, or check resource assignments. For a practical streaming test, feed the reader only the prefix ending just before `u/`, then just before `w/`, then just before `x/`. Check that the text, illustrated text, and individual scanned pages respectively work without access to the archive tail.

## 9. Scope and references

This is a proposed authoring convention, not a W3C standard, a new media type, or a replacement for EPUB. The completed publication must still satisfy EPUB requirements, including those for the manifest, spine, navigation, scripting, and fallbacks. Directory placement does not exempt a publication resource from those rules. The draft introduces no required priority manifest, extra ZIP field, or reader detection marker.

- [W3C EPUB 3.3](https://www.w3.org/TR/epub-33/) — publication and container requirements.
- [W3C EPUB Reading Systems 3.3](https://www.w3.org/TR/epub-rs-33/) — reading-system behavior.
- [PKWARE ZIP File Format Specification](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT) — local headers, data descriptors, and central directory.
- [RFC 9110, section 14](https://www.rfc-editor.org/rfc/rfc9110.html#section-14) — HTTP range requests.

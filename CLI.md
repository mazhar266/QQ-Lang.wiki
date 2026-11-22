# CLI

```bash
cargo build --release
./target/release/qql 'Q:2:255'
```

By default, queries print pretty-printed JSON to stdout. The CLI exits with
`0` on success and `1` on error. Use `--cite` to print a resolved passage
with its reference. Parse output and query errors use JSON even with `--cite`.

## Options

| Option | Meaning |
| --- | --- |
| `--data <DIR>` | Data directory. Default `./sources` |
| `--source <FILE>` | Register sources from a manifest, relative to `--data`. Repeatable |
| `--parse` | Print the parsed query instead of resolving it — touches no files |
| `--compact` | Compact JSON instead of pretty-printed |
| `--numbering=SCHEME` | Select a [hadith numbering scheme](#hadith-numbering) for `CODE::` lookups. |
| `--cite[=STYLE]` | Print each passage with its reference. See [Citation styles](#citation-styles). |
| `--sources` | List registered source codes |
| `-h`, `--help` | Usage |
| `-V`, `--version` | Version |

## Quoting — read this first

Your shell strips quotes before QQL sees them. **Wrap the whole query in
single quotes:**

```bash
qql q:2:"book"      # WRONG — bash passes q:2:book → QQL_EXPECTED_NUMBER
qql 'q:2:"book"'    # right
qql "q:2:'book'"    # also right
```

The search markers `*` and `?` are glob characters, so an unquoted
`*"book"` can be rewritten by the shell. Always quote.

With `cargo run`, put `--` before the query:

```bash
cargo run -- 'Q:2:255'
```

## Examples

```bash
qql 'Q:2:255'
qql 'Q:2:1-5,255;Q:1;'
qql --data ./sources 'B:1:1-3'
qql --compact 'Q:1'
qql --sources
qql --parse 'Q:2:1-5,255;Q:1;'
qql 'q:2:"prayer"'
qql --data tests/fixtures/custom 'X:1:2'
qql 'NT:JHN:3:16'
qql 'TO:GEN:32:1'
qql 'PS:23;Q:1'
```

`qql --sources` lists the codes:

```text
Q B M AD T N IM MA NW QD SW DA RS BM AM MK SM HM PS BI OT NT TO
```

`--parse` shows how a query was understood, without reading any data:

```bash
$ qql --parse --compact 'q:1:2,3,2:3'
{"ok":true,"query":"q:1:2,3,2:3","references":[
  {"all":false,"primary":1,"ranges":[[2,2],[3,3]],"search":null,"source":"Q"},
  {"all":false,"primary":2,"ranges":[[3,3]],"search":null,"source":"Q"}]}
```

A book name shows as `path`, and carries forward like the source:

```bash
$ qql --parse --compact 'OT:GEN:1:1;3:1'
{"ok":true,"query":"OT:GEN:1:1;3:1","references":[
  {"all":false,"path":["GEN"],"primary":1,"ranges":[[1,1]],"search":null,"source":"OT"},
  {"all":false,"path":["GEN"],"primary":3,"ranges":[[1,1]],"search":null,"source":"OT"}]}
```

That is the fastest way to check whether a query means what you think.
`--parse` reads no data, so it cannot know which names are books: `Q:GEN`
parses there, and executing it fails as it always did.

## Hadith numbering

Use `--numbering` with book-wide references in Bukhari (`B`), Muslim (`M`),
Abu Dawud (`AD`), Tirmidhi (`T`), Nasa’i (`N`) and Ibn Majah (`IM`).
The flag applies per source, so a Quran reference in the same query uses its
usual numbering. Chapter lookups and searches also use their usual numbering.

| Command | What you get |
| --- | --- |
| `qql m::162 --numbering=traditional` | Every narration grouped under 162, in edition order. The labels are `162a`, `162b`, `162c` and `162`. |
| `qql m::316 --numbering=book` | Entry 316 in the whole-book edition, the same narration as `M:1:316`. |
| `qql m::162a --numbering=sunnah` | The exact Sunnah.com label `162a`, also book entry 316. |
| `qql b::402 --numbering=traditional` | Both narrations, `402` and `402b`. |
| `qql b::398 --numbering=book` | Book entry 398, which has the Sunnah.com label `402b`. |
| `qql b::402b --numbering=sunnah` | Only the narration labelled `402b`. |

Omit the flag for the default canonical lookup. For example, `qql b::402`
selects the unsuffixed `402`. To select several exact labels, use a list or
inclusive range such as `qql m::162a-162c --numbering=sunnah`. A selection
returns a shared narration once. Add `--cite` to print a quotation and reference.

## Citation styles

Use `--cite` for a plain-text quotation and reference. The APA and Chicago
styles produce in-text citations. APA uses `n.d.` because the records omit
the edition date. Markdown produces a blockquote followed by its reference.

```text
$ qql 26:193 --cite
The Trustworthy Spirit has brought it down — Quran 26:193

$ qql 26:193 --cite=apa
“The Trustworthy Spirit has brought it down” (Quran, n.d., 26:193).

$ qql 26:193 --cite=chicago
“The Trustworthy Spirit has brought it down” (Quran 26:193).

$ qql 26:193 --cite=arabic
﴿نَزَلَ بِهِ ٱلرُّوحُ ٱلْأَمِينُ﴾ [الشعراء ٢٦:١٩٣]

$ qql 26:193 --cite=markdown
> The Trustworthy Spirit has brought it down

— Quran 26:193
```

Arabic style uses the stored Arabic text. The other styles use the English
translation. If the preferred language is missing, QQL uses the available
text. Ranges and searches print one citation per result in query order.

## Optional search engines

Both are cargo features, off by default.

```bash
# ranked full text — build the indexes once
cargo run --features fulltext --bin qql-index
cargo run --features fulltext -- 'q:?"mercy"~5'

# vector similarity — indexes are committed, no build step
cargo run --features vector -- 'q:*"worship"~3'
```

For repeated use, build once and call the binary directly:

```bash
cargo build --release --features vector,fulltext
./target/release/qql 'q:?"mercy"~5'
```

## `qql-index`

Builds the tantivy indexes the `fulltext` feature reads. Only available with
that feature.

```bash
cargo run --features fulltext --bin qql-index                  # every source
cargo run --features fulltext --bin qql-index -- --source Q
cargo run --features fulltext --bin qql-index -- --data ./sources
```

Writes `<DIR>/fulltext/<CODE>/`. Rerun after changing text. `OT` and `NT`
are skipped — they search through `BI`'s index.

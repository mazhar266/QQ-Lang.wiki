# Search

Three engines. **The spelling picks the engine**, so a build flag never
changes what a query means.

| Form | Matches | Order | Needs | Index |
| --- | --- | --- | --- | --- |
| `"term"` `'term'` | folded substring | positional | nothing | none |
| `?"term"` `?'term'` | words, stemmed, BM25 | ranked | `fulltext` feature | 29 MB |
| `*"term"` `*'term'` | vector similarity | ranked | `vector` feature | 53 MB |

If a feature or its index is missing, the query is **refused** with
`QQL_UNSUPPORTED` naming the fix. It never falls back to a different engine —
answering a different question than the one asked is worse than saying no.

## Scoping

The reference in front of the term says where to look. This is the same for
all three engines:

```text
"text"            the default source — the Quran
q:"text"          the whole Quran
q:1:"text"        Surah 1
q:1:3~5:"text"    ayat 3–5 of Surah 1
b:1:"text"        Bukhari chapter 1
b:"text"          all of Bukhari
OT:GEN:"text"     the book of Genesis
BI:NT:"text"      the New Testament
NT:JHN:3:"text"   John 3
```

`~` marks a search scope so it cannot be read as the `-` of an ordinary
selector: `Q:1:3-5` *returns* three ayat, `Q:1:3~5:"x"` *searches* them.

## Arabic folding

The corpus is fully diacritized. A typed `الحمد` shares no substring with the
stored `ٱلْحَمْدُ`, so all three engines fold before comparing:

- harakat and sukun (U+064B–U+0652), superscript alef (U+0670), the Quranic
  annotation marks (U+06D6–U+06ED), tatweel (U+0640) — dropped
- alef seats `أ إ آ ٱ` → `ا`
- `ى` → `ي`, `ة` → `ه`
- invisible joiners and direction marks (U+200C–U+200F, U+061C) — dropped
- apostrophes of every kind (`'` `‘` `’` `` ` `` `ʼ` `ʻ` `ʾ` `ʿ`) — dropped, so
  `Qur'an`, `Qur’an` and `quran` are one word
- ASCII lowercased

Folding is for **comparison only**. Returned records keep every mark.

## What is searched

Every engine tries a term against a record's **`ar`**, **`en`** and — for the
Quran — **`emlaei`**, the ayah in simplified spelling. That second spelling is
carried because folding cannot bridge the two: `ٱلصَّلَوٰةَ` and `الصلاة` differ by a
letter, not a mark. So `q:"الكتاب"` finds the ayat the Uthmani text spells
`ٱلْكِتَٰب`.

Other texts a record carries are **returned, not searched**: the Hebrew and
Greek originals, and the second and third English translations of the Bible,
the Torah and the Psalms. See
[What a verse carries](Bible-and-Torah#what-a-verse-carries).

### Other spellings of a name

A **single-word** term also tries the other spellings in a short curated list:
`koran` for `quran`, `mohammed` for `muhammad`, and the Arabic names of the
prophets against the English the translations print — `musa`/`moses`,
`ibrahim`/`abraham`, `yusuf`/`joseph` and so on. A multi-word term is never
rewritten. The list is applied when the query runs, so changing it needs no
index rebuild.

## Exact — `"term"`

Always available, no index, no feature. A folded substring scan, returned in
positional order.

```text
q:1:"الحمد"       1 hit
q:2:"prayer"      14 hits
q:1:'Allah'       2 hits    either quote works
b:1:"Allah's"     7 hits    the other quote carries an apostrophe
```

Plain substring, so **no word or stem matching**:

```text
q:1:"mercy"       0 hits — "Merciful" does not contain "mercy"
q:1:"mercif"      finds it
```

Covers the text only, not metadata — `"Al-Fatihah"` finds nothing.

An unmatched search is an empty `results`, not an error.

## Full text — `?"term"`

Backed by [tantivy](https://github.com/quickwit-oss/tantivy): an inverted
index with an English stemmer and BM25 ranking.

```bash
cargo run --features fulltext --bin qql-index      # build the indexes
cargo run --features fulltext -- 'q:1:?"mercy"'
```

```text
q:1:"mercy"       0 hits
q:1:?"mercy"      2 hits    stemming reaches "Merciful"
```

The term carries tantivy's own query syntax:

```text
q:?"prayer AND charity"~3
q:?"mercy OR forgiveness"~3
q:?"prayer -charity"~3
q:?'"straight path"'~3         a phrase — note the outer single quotes
```

Every field is indexed folded, English included, and English then runs
through the `en_stem` tokenizer. Words are combined with **OR** and BM25 ranks
whatever matches most — an explicit `AND` still means AND. A plain term (no
phrase, boolean or field syntax) has its stopwords dropped and its other
spellings added first; a term carrying syntax is passed through untouched.

The indexes are committed, so a checkout searches without a build step: 21
sources, 29 MB.

## Similarity — `*"term"`

Ranked by vector similarity rather than by words.

```bash
cargo run --features vector -- 'q:*"worship"~3'
```

```text
q:*"worship"~3        109:2, 109:3, 109:4    Surah al-Kafirun
q:1:*"الحمد"          1:2
b:*"intentions"~3     9:29, 81:88, 90:3
```

The indexes are committed (`sources/vectors/*.qv`, one file per source), so
this needs no build step either. Rebuild after changing text:

```bash
python3 scripts/build-vectors.py            # all 21 indexed sources, 53 MB
python3 scripts/build-vectors.py --source Q
```

### What it actually does

The shipped embedder is a **signed hash projection** of folded tokens — whole
words plus character trigrams, hashed onto 256 dimensions, normalized and
quantized to `int8`. Each token is weighted by its inverse document
frequency, a whole word outweighs one of its trigrams three to one, and
stopwords count for nothing; the weights ride inside the `.qv` file. No model,
and embedding a query is a handful of hashes rather than a transformer. That is what makes it viable on a
low-end device.

**It is fuzzy lexical matching, not semantic.** It tolerates diacritics,
prefixes and suffixes — worth a great deal for Arabic — but it does not know
that *charity* and *zakat* are related, and a nonsense query returns weak noise
rather than nothing.

Real semantic vectors are a build-time swap: emit an index with a different
embedder id and teach `src/vector.rs` to embed queries the same way. The file
format, the scan, the scoping and the result shape are unchanged by that.

There is deliberately **no ANN index**. A scan covers one source, and the
largest — the whole Bible, 31,104 verses — is about eight million integer
operations; a graph index would add a large
dependency and a second artifact that can drift from the text, to beat
something already fast enough.

## Ranked results

The two ranked engines are the only place in QQL where output is ordered by
relevance rather than position. Their hits carry two extra fields:

```json
{ "surah": 1, "ayah": 3, "score": 12.017, "ranked": true, "ar": "…", "en": "…" }
```

`~N` caps the count; the default is 20.

```text
q:?"mercy"~5
q:*"worship"~3
```

Weak matches are dropped, so a ranked search can return fewer than the cap, or
nothing. Scores are not comparable between engines — BM25 and cosine are
different scales.

### Ranked search across books

The Bible and the Torah are indexed by their **book-wide verse number**, so a
testament, a book, a chapter or a verse range is one run of the index. `OT`
and `NT` have no index of their own: they read the Bible's as windows, which
is why `OT:?"covenant"` and `BI:OT:?"covenant"` return the same verses with
the same scores.

```text
OT:?"covenant"~3            Leviticus 26:42, Ezekiel 16:60, Exodus 23:32
NT:?"love one another"~3    John 13:34, Romans 12:10, 1 John 4:11
OT:GEN:*"Pharaoh"~3         Genesis 41:25, 47:10, 41:16
```

## Which to use

- **`"term"`** when you know the exact wording, want every occurrence, and
  want them in order. Always works.
- **`?"term"`** for ordinary keyword search: word forms, boolean and phrase
  queries, best-first. The one most users want.
- **`*"term"`** when the wording is uncertain and you want approximate
  matches — currently fuzzy-lexical, upgradeable to semantic.

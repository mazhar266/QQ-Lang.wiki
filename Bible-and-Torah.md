# The Bible, the Torah and the Psalms

New in **4.0.0**. The scriptures before the Quran — the Tawrat, the Zabur and
the rest of the Bible — resolve like any other source, mix with the Quran and
hadith in one query, and carry the language each was written in.

```text
NT:JHN:3:16            John 3:16
OT:GEN:1:1-5;Q:1       Genesis 1:1–5, then al-Fatihah
TO:GEN:32:1            the Jewish Torah, in Hebrew numbering
PS:23                  Psalm 23
BI:OT:?"covenant"~5    ranked search over the Old Testament
```

## Contents

- [The codes](#the-codes)
- [Naming a book](#naming-a-book)
- [Two editions, on purpose](#two-editions-on-purpose)
- [What a verse carries](#what-a-verse-carries)
- [Book-wide numbering](#book-wide-numbering)
- [Searching](#searching)
- [Errors](#errors)
- [The 66 books](#the-66-books)
- [Where the text comes from](#where-the-text-comes-from)

## The codes

| Code | Is | Numbering | Address | `CODE::N` |
| --- | --- | --- | --- | --- |
| `BI` | the whole Bible, 66 books | English | `BI:OT:GEN:1:1` or `BI:GEN:1:1` | 1–31104 |
| `OT` | the Old Testament, Genesis to Malachi | English | `OT:GEN:1:1` | 1–23145 |
| `NT` | the New Testament, Matthew to Revelation | English | `NT:JHN:3:16` | 1–7959 |
| `TO` | the Torah (Tawrat), Jewish edition | Hebrew | `TO:GEN:1:1` | 1–5853 |
| `PS` | the Psalms (Zabur), Jewish edition — aliases `ZABUR`, `PSALMS` | Hebrew | `PS:23:1` | 1–2527 |

`OT` and `NT` are the two halves of `BI`, not copies of it: `OT:GEN:1:1` and
`BI:OT:GEN:1:1` are the same verse, and they rank identically in search.

## Naming a book

A Bible verse needs a book as well as a chapter and verse, so these sources
take a **path** — names between the code and the numbers:

```text
OT:GEN:1:1          Genesis 1:1
NT:JHN:3:16         John 3:16
BI:NT:JHN:3:16      the same verse, through the whole Bible
BI:JHN:3:16         the testament may be left out
NT:1JN:4:8          a name may start with digits
OT:GEN              all of Genesis
OT:GEN:1            Genesis 1
BI:OT               the whole Old Testament
OT:PSA:23:1-3       ranges, lists and groups work as everywhere else
TO:BERESHIT:1:1     the Torah's books answer to their Hebrew names
```

A book is named by any of:

- its **USFM code** — `GEN`, `1SA`, `JHN`;
- **eBible's variant** — `JOH`, `MAR`, `SOL`;
- its **English name** without spaces — `GENESIS`, `1SAMUEL`, `SONGOFSONGS`;
- in the Torah, its **Hebrew name** — `BERESHIT`, `SHEMOT`, `VAYIKRA`,
  `BAMIDBAR`, `DEVARIM`.

Names are case-insensitive. The full list is [below](#the-66-books).

### The path carries forward

Like the code itself, a path is inherited by the references after it, until a
code is stated again:

```text
OT:GEN:1:1;3:1          Genesis 1:1, then Genesis 3:1
OT:GEN:1:1;NT:JHN:1:1   switching code resets the path
```

A name at the *start* of a reference is still a source code, so
`OT:GEN:1:1;EXO:3:14` asks for a source called `EXO` and fails with
`QQL_UNKNOWN_SOURCE`. Write `OT:GEN:1:1;OT:EXO:3:14`.

### Names are legal only after a code

The parser knows no book names — it only knows that a name may follow a stated
code. Each source decides what its names mean, and every source except the
Bible's refuses them with **the same error it gave before names existed**:

```text
Q:GEN:1     QQL_EXPECTED_NUMBER at byte 2
Q:1SA       QQL_INVALID_CHARACTER at byte 3
```

That was checked against the previous release on 292,284 generated queries,
with no difference in error code or byte position. No query that worked in
3.x means anything different in 4.0.

## Two editions, on purpose

The Torah and the Psalms each exist **twice**:

| | Christian edition | Jewish edition |
| --- | --- | --- |
| Torah | `OT:GEN` … `OT:DEU` | `TO` |
| Psalms | `OT:PSA` | `PS` |
| Numbering | English Bibles' | the Hebrew text's |
| `en` | King James Version | JPS 1917 |

They differ in more than translation. The Hebrew and English numberings
disagree in ten places in the Torah, where a verse or two moves across a
chapter boundary, and in almost every titled psalm, because Hebrew numbering
counts a psalm's title as a verse of its own:

```text
PS:3:1      "A Psalm of David, when he fled from Absalom his son."
PS:3:2      the prayer begins — English Bibles' Psalm 3:1
```

So the Psalter has 2527 verses in `PS` against 2461 in `OT:PSA`.

Every `TO` and `PS` record carries **`bible_ref`**: a working query for the
same passage in the Christian edition.

```text
TO:GEN:32:1     "And early in the morning Laban rose up…"     bible_ref OT:GEN:31:55
TO:EXO:7:26     "…Let My people go, that they may serve Me."   bible_ref OT:EXO:8:1
TO:NUM:25:19    "And it came to pass after the plague,"        bible_ref OT:NUM:26:1
PS:3:2                                                          bible_ref OT:PSA:3:1
```

`PS` records also carry `english_verses` — the English verse number(s) the
Hebrew verse covers: `[1]` for `PS:3:2`, and `[5, 6]` for `PS:13:6`, whose
`bible_ref` is then the range `OT:PSA:13:5-6`.

**The Ten Commandments.** JPS numbers Exodus 20 and Deuteronomy 5 by the
"lower" accents, joining commandments 6–9 into one verse. The Hebrew text `TO`
follows keeps them apart, and so does `TO`.

## What a verse carries

Every record has `source`, `collection`, `ar` and `en` like any other QQL
record. The rest:

**`OT` and `BI` (Old Testament)**

```json
{ "source": "OT", "collection": "Old Testament", "testament": "OT",
  "book": "GEN", "book_name_en": "Genesis", "book_name_ar": "اَلتَّكْوِينُ",
  "chapter": 1, "verse": 1,
  "ar": "فِي ٱلْبَدْءِ خَلَقَ ٱللهُ…", "en": "In the beginning God created…",
  "en_web": "In the beginning, God created…", "he": "בְּרֵאשִׁ֖ית בָּרָ֣א אֱלֹהִ֑ים…" }
```

**`NT` and `BI` (New Testament)** — the same, with `grc` in place of `he`:

```json
{ "source": "NT", "testament": "NT", "book": "JHN", "chapter": 3, "verse": 16,
  "grc": "Οὕτω γὰρ ἠγάπησεν ὁ Θεὸς τὸν κόσμον…", "…": "…" }
```

**`TO`**

```json
{ "source": "TO", "collection": "Torah (Tawrat)", "book": "GEN",
  "book_name_en": "Genesis", "book_name_ar": "اَلتَّكْوِينُ", "book_name_he": "Bereshit",
  "chapter": 32, "verse": 1, "bible_ref": "OT:GEN:31:55",
  "he": "…", "en": "…JPS…", "ar": "…", "en_kjv": "…", "en_web": "…" }
```

**`PS`**

```json
{ "source": "PS", "collection": "Psalms (Zabur)", "psalm": 23, "verse": 1,
  "english_verses": [1], "bible_ref": "OT:PSA:23:1",
  "he": "…", "en": "…JPS…", "ar": "…", "en_kjv": "…", "en_web": "…" }
```

| Field | Text | On |
| --- | --- | --- |
| `ar` | Smith & Van Dyck Arabic (1865) | every source |
| `en` | King James Version | `BI` `OT` `NT` |
| `en` | JPS 1917 | `TO` `PS` |
| `en_kjv` | King James Version | `TO` `PS` |
| `en_web` | World English Bible | every source |
| `he` | Hebrew Masoretic text, with its Aramaic passages | Old Testament verses, `TO`, `PS` |
| `grc` | Greek Textus Receptus — the text behind the KJV | New Testament verses |

### The original languages

The Hebrew is numbered the Hebrew way, so on `OT` verses it is **placed on the
English verse it translates**: `OT:GEN:31:55` carries what the Hebrew numbers
32:1. Each Hebrew verse lands on exactly one English verse, so three English
verses that the Masoretic text has no separate verse for carry `he: ""` —
Psalm 13:6, Isaiah 64:1 and Nehemiah 7:68. The Greek is KJV-numbered already.

An untranslated or absent text is always `""`, never a missing key — the same
convention as the rest of QQL. A few verses exist in only some translations
(the WEB omits four, Van Dyck has two of its own), and the WEB moves the
doxology of Romans from 14:24–26 to 16:25–27; each shows as `""` where absent.

## Book-wide numbering

`::N` counts verses straight through a source — and, after a book name,
through that book:

```text
OT:GEN::32      the 32nd verse of Genesis — 2:1
NT::1           the New Testament's first verse — Matthew 1:1
BI::31104       the Bible's last verse — Revelation 22:21
TO::1-10        the Torah's first ten verses
PS::2527        the last verse of the Psalms — 150:6
```

Records from this form carry `"number"` and `"numbering": "book"`, as
everywhere else.

## Searching

All three engines work, with the same scoping as any source — a testament, a
book, a chapter or a verse range:

```text
NT:JHN:3:"born again"         2 hits    John 3:3, 3:7
ps:"Selah"                    71 hits
OT:?"covenant"~3              Leviticus 26:42, Ezekiel 16:60, Exodus 23:32
NT:?"love one another"~3      John 13:34, Romans 12:10, 1 John 4:11
NT:*"love one another"~3      John 13:34, 1 John 4:7, John 15:17
BI:NT:JHN:?"light"~3          ranked, inside one book
TO:?"pharaoh"~3               the Jewish Torah's own index
```

Search covers **`ar` and `en`** — Van Dyck and the KJV in the Bible, Van Dyck
and JPS in `TO` and `PS`. The Hebrew, the Greek and the second English text
are returned but not searched.

Ranked search reads **one index for the whole Bible**, keyed by the book-wide
verse number, so a testament, a book or a chapter is a single run of it. `OT`
and `NT` read that index as windows, which is why `OT:?"covenant"` and
`BI:OT:?"covenant"` return the same verses in the same order with the same
scores. `TO` and `PS` have indexes of their own.

## Errors

The Bible's own mistakes are `QQL_REFERENCE_NOT_FOUND`, with a message that
says what to write instead:

| Query | Message |
| --- | --- |
| `OT:XYZ:1:1` | `OT:XYZ — no such book` |
| `OT:5:1` | `OT:5 — OT needs a book: address a verse as OT:GEN:1:1` |
| `NT:GEN:1:1` | `NT:GEN — Genesis is not in the New Testament` |
| `BI:NT:GEN:1:1` | `BI:NT:GEN — Genesis is not in the New Testament` |
| `TO:MAT:1:1` | `TO:MAT — Matthew is not in the Torah (Tawrat)` |
| `OT:GEN:51:1` | `OT:GEN:51 (Genesis has chapters 1..=50)` |
| `BI:OT:NT:JHN:1:1` | `too many names; address a verse as BI:OT:GEN:1:1 or BI:GEN:1:1` |

`OT:5:1` is refused rather than read as "the fifth book" — books are named,
never numbered.

## The 66 books

The Protestant canon, in order. The first column is what QQL prints as
`book`; every name in the row is accepted.

| # | Code | Book | Also |
| --- | --- | --- | --- |
| 1 | `GEN` | Genesis | `GENESIS` `BERESHIT` |
| 2 | `EXO` | Exodus | `EXODUS` `SHEMOT` |
| 3 | `LEV` | Leviticus | `LEVITICUS` `VAYIKRA` |
| 4 | `NUM` | Numbers | `NUMBERS` `BAMIDBAR` |
| 5 | `DEU` | Deuteronomy | `DEUTERONOMY` `DEVARIM` |
| 6 | `JOS` | Joshua | `JOSHUA` |
| 7 | `JDG` | Judges | `JUDGES` |
| 8 | `RUT` | Ruth | `RUTH` |
| 9 | `1SA` | 1 Samuel | `1SAMUEL` |
| 10 | `2SA` | 2 Samuel | `2SAMUEL` |
| 11 | `1KI` | 1 Kings | `1KINGS` |
| 12 | `2KI` | 2 Kings | `2KINGS` |
| 13 | `1CH` | 1 Chronicles | `1CHRONICLES` |
| 14 | `2CH` | 2 Chronicles | `2CHRONICLES` |
| 15 | `EZR` | Ezra | `EZRA` |
| 16 | `NEH` | Nehemiah | `NEHEMIAH` |
| 17 | `EST` | Esther | `ESTHER` |
| 18 | `JOB` | Job | |
| 19 | `PSA` | Psalms | `PSALMS` `PSALM` |
| 20 | `PRO` | Proverbs | `PROVERBS` |
| 21 | `ECC` | Ecclesiastes | `ECCLESIASTES` |
| 22 | `SNG` | Song of Solomon | `SOL` `SONG` `SONGOFSOLOMON` `SONGOFSONGS` |
| 23 | `ISA` | Isaiah | `ISAIAH` |
| 24 | `JER` | Jeremiah | `JEREMIAH` |
| 25 | `LAM` | Lamentations | `LAMENTATIONS` |
| 26 | `EZK` | Ezekiel | `EZE` `EZEKIEL` |
| 27 | `DAN` | Daniel | `DANIEL` |
| 28 | `HOS` | Hosea | `HOSEA` |
| 29 | `JOL` | Joel | `JOE` `JOEL` |
| 30 | `AMO` | Amos | `AMOS` |
| 31 | `OBA` | Obadiah | `OBADIAH` |
| 32 | `JON` | Jonah | `JONAH` |
| 33 | `MIC` | Micah | `MICAH` |
| 34 | `NAM` | Nahum | `NAH` `NAHUM` |
| 35 | `HAB` | Habakkuk | `HABAKKUK` |
| 36 | `ZEP` | Zephaniah | `ZEPHANIAH` |
| 37 | `HAG` | Haggai | `HAGGAI` |
| 38 | `ZEC` | Zechariah | `ZECHARIAH` |
| 39 | `MAL` | Malachi | `MALACHI` |
| 40 | `MAT` | Matthew | `MATTHEW` |
| 41 | `MRK` | Mark | `MAR` `MARK` |
| 42 | `LUK` | Luke | `LUKE` |
| 43 | `JHN` | John | `JOH` `JOHN` |
| 44 | `ACT` | Acts | `ACTS` |
| 45 | `ROM` | Romans | `ROMANS` |
| 46 | `1CO` | 1 Corinthians | `1CORINTHIANS` |
| 47 | `2CO` | 2 Corinthians | `2CORINTHIANS` |
| 48 | `GAL` | Galatians | `GALATIANS` |
| 49 | `EPH` | Ephesians | `EPHESIANS` |
| 50 | `PHP` | Philippians | `PHI` `PHILIPPIANS` |
| 51 | `COL` | Colossians | `COLOSSIANS` |
| 52 | `1TH` | 1 Thessalonians | `1THESSALONIANS` |
| 53 | `2TH` | 2 Thessalonians | `2THESSALONIANS` |
| 54 | `1TI` | 1 Timothy | `1TIMOTHY` |
| 55 | `2TI` | 2 Timothy | `2TIMOTHY` |
| 56 | `TIT` | Titus | `TITUS` |
| 57 | `PHM` | Philemon | `PHILEMON` |
| 58 | `HEB` | Hebrews | `HEBREWS` |
| 59 | `JAS` | James | `JAM` `JAMES` |
| 60 | `1PE` | 1 Peter | `1PETER` |
| 61 | `2PE` | 2 Peter | `2PETER` |
| 62 | `1JN` | 1 John | `1JO` `1JOHN` |
| 63 | `2JN` | 2 John | `2JO` `2JOHN` |
| 64 | `3JN` | 3 John | `3JO` `3JOHN` |
| 65 | `JUD` | Jude | `JUDE` |
| 66 | `REV` | Revelation | `REVELATION` |

`OT` takes books 1–39, `NT` books 40–66, `TO` books 1–5.

## Where the text comes from

All six texts are public domain, from [eBible.org](https://ebible.org)'s USFM
exports:

| eBible id | Text | Used as |
| --- | --- | --- |
| `arb-vd` | Smith & Van Dyck Arabic, 1865 | `ar` everywhere |
| `eng-kjv2006` | King James Version | `en` in the Bible, `en_kjv` in `TO` and `PS` |
| `eng-web` | World English Bible | `en_web` |
| `engjps` | JPS 1917 | `en` in `TO` and `PS` |
| `hbo` | Hebrew Masoretic text | `he` |
| `grctr` | Greek Textus Receptus | `grc` |

The data is generated and committed — `sources/bible/` (26 MB),
`sources/torah/` (6 MB) and `sources/psalms/` (2 MB) — so a checkout needs no
download. To rebuild, unzip the USFM exports into a directory and run:

```bash
python3 scripts/build-bible.py  --from DIR
python3 scripts/build-torah.py  --from DIR
python3 scripts/build-psalms.py --from DIR
```

Each script **refuses to write** unless its texts pair verse for verse — the
Hebrew and English numberings are reconciled from the Hebrew verse markers
JPS prints inline, and checked against names (Moses, Aaron, Pharaoh, Jacob,
*Selah*, David) that must fall in the same verse in every text. Every
disagreement between the texts is an explicit, named rule in the script, not
a silent fix-up.

After a rebuild, refresh only the affected indexes:

```bash
python3 scripts/build-vectors.py --source BI
cargo run --features fulltext --bin qql-index -- --source BI
```

`OT` and `NT` have no index of their own; they read `BI`'s.

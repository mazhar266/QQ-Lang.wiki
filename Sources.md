# Sources

A source is one collection QQL can resolve against. Each has a short code, and
the code decides how the numbers in a reference are read.

## Built in

| Code | Collection | `primary` is | Range |
| --- | --- | --- | --- |
| `Q` | Quran | Surah | 1–114 |
| `B` | Sahih al-Bukhari | chapter (kitab) | 1–97 |
| `M` | Sahih Muslim | chapter | 1–56 |
| `AD` | Sunan Abi Dawud | chapter | 1–43 |
| `T` | Jami' at-Tirmidhi | chapter | 1–49 |
| `N` | Sunan an-Nasa'i | chapter | 1–51 |
| `IM` | Sunan Ibn Majah | chapter | 1–37 |
| `HM` | Hisnul Muslim (alias `HISN`) | chapter | 1–132 |

Codes are case-insensitive. `qql --sources` prints the registered list,
including any [custom sources](Custom-Sources).

## Two ways to address an item

**Within a chapter** — `SOURCE:primary:n` counts from 1 inside `primary`:

```text
Q:2:255      Surah 2, ayah 255
B:1:1        the first hadith of chapter 1
HM:27:1      the first supplication of chapter 27
```

**Across the whole book** — `SOURCE::n`, the canonical citation numbers
('Abd al-Baqi for Bukhari, Dar-us-Salam for Muslim, sunnah.com reference
numbers for the rest):

```text
Q::100       the 100th ayah of the mushaf   (= 2:93)
B::6403      what every hadith site cites as Bukhari 6403
HM::75       the 75th supplication          (in chapter 27)
```

Bounds: 6236 ayat, canonical 1–7563 for Bukhari, 267 supplications in Hisnul
Muslim. The hadith numbers resolve through committed maps
(`sources/canonical/*.json`) validated against the text; front matter and
lettered variants are holes — an error alone, skipped inside a range.

Records from the flat form carry `"numbering": "book"` so the two schemes can
never be confused in a mixed response.

## What a record looks like

Every record carries `source`, `collection`, `ar` and `en`. The rest is
source-specific rather than forced into one shape.

**Quran**

```json
{ "source": "Q", "collection": "Quran", "surah": 2, "surah_name_ar": "البقرة",
  "surah_name_en": "Al-Baqarah", "ayah": 255, "ar": "…", "en": "…" }
```

**Hadith**

```json
{ "source": "B", "collection": "Sahih al-Bukhari", "chapter": 1,
  "chapter_name_ar": "كتاب بدء الوحى", "chapter_name_en": "Revelation",
  "number": 1, "narrator": "Narrated 'Umar bin Al-Khattab:", "ar": "…", "en": "…" }
```

**Hisnul Muslim**

```json
{ "source": "HM", "collection": "Hisnul Muslim", "chapter": 27,
  "chapter_title": "Words of remembrance for morning and evening",
  "number": 1, "repeat": 1, "note": "…", "audio": "…", "ar": "…", "en": "…" }
```

`repeat` is how many times to say it. `note` is usually a transliteration but
sometimes a recitation instruction — upstream stores both under one key, so it
is exposed under a neutral name.

## Where the text comes from

Read straight from `sources/` in each project's own layout. There is no
build-time transform and no second copy.

| Source | Path | Notes |
| --- | --- | --- |
| Quran | `sources/quran/chapters/{1..114}.json` | generated, committed — see below |
| Hadith | `sources/hadith-json/db/by_chapter/the_9_books/{book}/{chapter}.json` | submodule |
| Hisnul Muslim | `sources/Hisn-Muslim-Json/husn_en.json` | submodule, one file |

Files load on first use and stay cached for the life of the context, so
`Q:2:255` reads about 50 KB rather than the whole mushaf.

### Why the Quran text is generated

`sources/quran/` is built by `scripts/build-quran.py` and committed. The
Arabic comes from **Tanzil's Uthmani text**, because the `quran-json-arabic`
package spells three combining marks with codepoints that mean something else
(U+0657 where an open fathatan belongs, and so on) — enough to make 2:286 read
*isru* instead of *isran* in any font that follows Unicode. Names, translation
and transliteration still come from that project.

Rebuilding needs it, but only then:

```bash
git clone --depth 1 https://github.com/asim/quran-json-arabic /tmp/qja
python3 scripts/build-quran.py --meta /tmp/qja/dist/chapters/en
```

### Data quirks QQL absorbs

Upstream data is authoritative and never rewritten, but it is not uniform:

- Hisnul Muslim chapters are stored **out of order** — array position 0 is
  chapter 27 — so they are looked up by id, not position.
- That file also has a UTF-8 BOM, two objects with duplicate keys, and one
  misspelled field.
- Sunan an-Nasa'i has a chapter numbered `35.2`, so chapter ids are not always
  integers.
- Some collections have an `introduction.json` beside the numbered chapters.
  QQL addresses chapters by number, so those are unreachable — by a reference
  and by a search alike.

## Text handling

Arabic passes through **byte-for-byte**. No Unicode normalization: not
tashkeel, not Quranic marks, not zero-width characters. Invalid UTF-8 is
rejected rather than lossily replaced.

Search folds Arabic marks for *comparison only* — see [Search](Search).

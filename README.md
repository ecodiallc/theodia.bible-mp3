# theodia.bible-mp3

MP3 Bible audio for [Theodia](https://theodia.app). This repository is the **catalog**: `index.json` lists every audio set, and the audio itself lives in one repository per set, so a client downloads (or clones) only the set it wants.

**A Bible can have more than one audio set.** Each package in `index.json` carries `bible` (the text Bible code it reads — e.g. `KJV`), `setId` (a stable per-set id — e.g. `kjv-american`, `kjv-softmusic`), `setName` (the label to show the user) and `repo` (the repository that holds the set's archives). KJV has two: `kjv-american` and `kjv-softmusic`.

| Repository | Set (`setId`) | Bible | Audio | Archives | Size |
| --- | --- | --- | --- | --- | --- |
| [`theodia.bible-mp3.kjv-american`](https://github.com/ecodiallc/theodia.bible-mp3.kjv-american) | `kjv-american` — KJV (American accent) | KJV | verse MP3s | 68 zips | 1.80 GiB |
| [`theodia.bible-mp3.asv-american`](https://github.com/ecodiallc/theodia.bible-mp3.asv-american) | `asv-american` — ASV (American accent) | ASV | verse MP3s | 69 zips | 1.81 GiB |
| [`theodia.bible-mp3.bsb-american`](https://github.com/ecodiallc/theodia.bible-mp3.bsb-american) | `bsb-american` — BSB (American accent) | BSB | verse MP3s | 68 zips | 1.67 GiB |
| [`theodia.bible-mp3.leb-american`](https://github.com/ecodiallc/theodia.bible-mp3.leb-american) | `leb-american` — LEB (American accent) | LEB | verse MP3s | 69 zips | 1.84 GiB |
| [`theodia.bible-mp3.net-american`](https://github.com/ecodiallc/theodia.bible-mp3.net-american) | `net-american` — NET (American accent) | NET | verse MP3s | 66 zips | 770.40 MiB |
| [`theodia.bible-mp3.ult-american`](https://github.com/ecodiallc/theodia.bible-mp3.ult-american) | `ult-american` — ULT (American accent) | ULT | verse MP3s | 68 zips | 1.78 GiB |
| [`theodia.bible-mp3.ust-american`](https://github.com/ecodiallc/theodia.bible-mp3.ust-american) | `ust-american` — UST (American accent) | UST | verse MP3s | 71 zips | 2.19 GiB |
| [`theodia.bible-mp3.web-american`](https://github.com/ecodiallc/theodia.bible-mp3.web-american) | `web-american` — WEB (American accent) | WEB | verse MP3s | 68 zips | 1.77 GiB |
| [`theodia.bible-mp3.hausatb-ohcb`](https://github.com/ecodiallc/theodia.bible-mp3.hausatb-ohcb) | `hausatb-ohcb` — Hausa (Aquifer OHCB) | HAUSATB | chapter MP3s + verse timing (matches `hausacb`) | 91 zips | 2.08 GiB |
| [`theodia.bible-mp3.kjv-softmusic`](https://github.com/ecodiallc/theodia.bible-mp3.kjv-softmusic) | `kjv-softmusic` — KJV (soft music) | KJV | chapter MP3s | 66 zips | 732.87 MiB |

## Layout

This repository holds only the catalog:

```
index.json     the catalog: one package per audio set (code, name, locale, repo, files)
README.md      this file
```

Each audio set lives in its own repository, named `theodia.bible-mp3.<setId>`
(linked in the table above). A set repository holds the same `<SET>/` folder the
single repository held — `NN_Book.zip` archives, the edition `README.md`, and for
the Hausa set `timing/<book>.json` — plus its own one-package `index.json` and a
`README.md`.

`index.json` is the machine-readable catalog the app reads (`version`,
`updatedAt`, `packages[]`). Each package carries `id` (`mp3-<setId>`),
`type: "audio-bible"`, `path` (the folder name inside the set repository),
`name`, `description`, `locale` (`"en"` or `"ha"`), `version`, `bible` (the text
Bible code — `KJV`, `HAUSATB`), **`setId`** and **`setName`** (several sets can
share one `bible`), **`repo`** (the repository holding the set's archives),
`code`, `voice`, `accent`, `granularity` (`"verse"`, `"chapter-alignment"` or
`"chapter"`), `license`, `size` (bytes of the zips), `archiveCount` and `files`
(every zip path, relative to the set repository root — `<SET>/NN_Book.zip`).

For example, `mp3-kjv-american` has `repo: "theodia.bible-mp3.kjv-american"`,
`path: "KJV/"`, `files: ["KJV/01_Genesis.zip", …]`; so
`https://raw.githubusercontent.com/ecodiallc/theodia.bible-mp3.kjv-american/main/KJV/01_Genesis.zip`
is one archive.

Extracting the zips of one edition into a single directory gives one folder per
chapter and one file per verse:

```
<book>_<chapter>/<EDITION>_<book>_<chapter>_<verse>.mp3
```

For example, Genesis 1:1 is `1_1/KJV_1_1_1.mp3`; Psalm 119:1 is in
`19_Psalms_119-150.zip` as `19_119/KJV_19_119_1.mp3`.

`<book>` is the canonical 1–66 Protestant book number (Genesis 1 … Revelation
66), the same numbering Theodia uses.

Each archive is under GitHub's 100 MB file limit (most are 20–60 MB; the long
books are split by chapter range). Every American-accent MP3 is a 24 kHz mono
MP3, VBR `-qscale:a 2` (~32–66 kbps). The Hausa recording is 48 kHz mono, ~48
kbps; the KJV soft-music set is 22.05 kHz mono, ~24 kbps (chapter-level).

## How the audio was produced

Synthetic text-to-speech, not human narration: `phonon:40m-en` (voice `Easton`)
via Ollama, encoded with `ffmpeg` (`libmp3lame`). The upstream generation
scripts are in `accordbible/data/scripts/audio`. The eight American-accent sets
are a mirror of the eight `accordbible/MP3-AmericanAccent-<EDITION>`
repositories, each edition's zips and README copied unchanged. The Hausa set
(Aquifer OHCB) and the KJV soft-music set each document their own source in
their repository README.

## Licence

The American-accent audio is **© 2026 AccordBible Team, licensed CC BY-NC-SA 4.0**
(Attribution-NonCommercial-ShareAlike 4.0) — <https://accord.bible>. The
English-accent MP3s were created by their rights holder and donated to the
AccordBible project, so the rights holder (not a third party) is the one making
them available to Theodia users — including in the paid Theodia app. The licence
line stays as AccordBible publishes it; attribution is required.

The **Hausa** audio (`hausatb-ohcb`) is **© 2020 Biblica, Inc. and Davar
Partners International, CC BY-SA 4.0**, via Aquifer
(<https://cdn.aquifer.bible/audio/hau/OHCB/>). Attribution is required: "Hausa
Bible audio © Biblica, Inc. and Davar Partners International, CC BY-SA 4.0, via
Aquifer." Commercial use is permitted.

The **KJV soft-music** set (`kjv-softmusic`) is **not** under the operator's
grant: the MP3s' ID3 tags say *artist: King James Version - Stephen Johnston*,
*album_artist: No Commercial Use Permitted*, *comment: Hosted by AudioTreasure.com
- with permission*. **No commercial use is permitted** — check with
firefighters.org / AudioTreasure.com before offering it in the paid app.

## Adding more sets later

A Bible may have **more than one audio set** (KJV has two: `kjv-american` and
`kjv-softmusic`). Each package in `index.json` names the text Bible it reads
(`bible`) and its own stable `setId`/`setName`; the app offers a picker when a
Bible has several installed sets and remembers the chosen one.

A new set is a **new repository** `ecodiallc/theodia.bible-mp3.<setId>` holding
a `<SET>/` folder of `NN_Book.zip` archives and a README, plus a one-package
`index.json`; then one new package in this catalog's `index.json` (with `repo`,
`bible`, `setId`, `setName`, `files`). Recordings that do not have one MP3 per
verse (a chapter MP3 with a verse-timing JSON — like `hausatb-ohcb` — or a
chapter MP3 with no timing — like `kjv-softmusic`) set `granularity` to
`chapter-alignment` or `chapter` so the app knows whether verse sync is possible
or the text must be hidden.

## Related

- Theodia app: <https://theodia.app>
- Theodia's design doc for using this catalog: `notes/bible-mp3-design.md` in the
  TheodiaApp repository.

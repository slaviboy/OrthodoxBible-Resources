# Orthodox Bible — content

The content of the **Orthodox Bible** Android app: Bible editions, patristic commentary and Gustave Doré's Bible
engravings. The app does not carry this content inside it; it downloads what the reader asks for from this
repository's [releases](https://github.com/slaviboy/OrthodoxBible-Resources/releases), in ZIP batches, and accepts a
batch only when its size and SHA-256 are exactly those of the index it ships (`release.json`).

## What is here

| Folder | Content |
|---|---|
| `bibles/` | Twenty-three Bible editions as verified packs (`.obpack`: a ZIP with `pack-manifest.json` holding each file's SHA-256, `edition.json`, `books.json`, `verses.jsonl`, `headings.jsonl`, `footnotes.jsonl`) |
| `commentary/` | St. John Chrysostom, *Homilies on the Gospel of St. Matthew* (`.obcomm`) |
| `illustrations/dore/images/` | 237 of Gustave Doré's 241 Bible engravings, WebP, 1080 px wide |
| `illustrations/dore/thumbs/` | The same plates, 360 px wide |
| `illustrations/dore/provenance/` | One record per plate: the Wikimedia Commons file, its original's URL, size and SHA-1, the rendition used and its SHA-256, the licence as Commons states it, the crop and the processing, and each image's SHA-256 |
| `release.json` | The index of the current release: every batch's name, size, SHA-256, kind and files |

## Release `content-v5`

| Batch | Holds | Size |
|---|---|---|
| `bible-bg-synodal.zip` | Библия (Синодално издание) | 2.0 MB |
| `bible-ru-synodal.zip` | Синодальный перевод (1876), 77 книг | 2.1 MB |
| `bible-cu-elizabeth.zip` | Елизаветинская Библия (1757), церковнославянский | 1.9 MB |
| `bible-grc-patriarchal-1904.zip` | Η Καινή Διαθήκη – Πατριαρχικό Κείμενο (1904) | 0.5 MB |
| `bible-grc-lxx-omn.zip` | Η Παλαιά Διαθήκη κατά τους Ο΄ | 1.7 MB |
| `bible-ro-synodal-1914.zip` | Biblia Sfântului Sinod (ediția 1914), with the deuterocanonical books | 1.7 MB |
| `bible-grc-lxx-brenton.zip` | Η Παλαιά Διαθήκη κατά τους Ο΄ (Brenton's Greek text, 1851) | 1.8 MB |
| `bible-en-webbe.zip` | World English Bible, British Edition, with Deuterocanon | 2.0 MB |
| `bible-en-brenton.zip` | The Septuagint in English (Brenton, 1851) | 1.6 MB |
| `bible-sr-danicic-karadzic.zip` | Свето писмо (Даничић–Караџић, 1868), Serbian | 1.7 MB |
| `bible-fr-darby.zip` … `bible-pl-gdanska.zip` | Thirteen historical translations in further languages (below) | 1.5–2.3 MB each |
| `commentary-chrysostom-matthew.zip` | St. John Chrysostom, Homilies on Matthew | 0.9 MB |
| `illustrations-1.zip` | Plates 1–80 (Genesis – 1 Samuel) | 52 MB |
| `illustrations-2.zip` | Plates 81–160 (1 Samuel – 2 Maccabees) | 55 MB |
| `illustrations-3.zip` | Plates 161–241 (New Testament) | 44 MB |

Each plate is in its batch twice: `<id>_1080.webp` and `<id>_360.webp`. A ZIP holds plain file names only, stored
uncompressed (the files inside are compressed already), in a fixed order with fixed times, so building it again gives
the same bytes. A release is never changed once an app version names it; new content gets a new tag.

`content-v5` adds three editions: the Romanian Orthodox Church's Synodal Bible of 1914 (a historical edition of the
Church, not its current Synodal Bible), Brenton's Greek Septuagint, and the Serbian Daničić–Karadžić translation of
1868 (not the Serbian Orthodox Church's Synodal Bible of 2014). Every edition's metadata now records its own standing
and legal status, its Church where it has one, its translators, the textual traditions of its Old and New
Testaments, and the source file it was built from with that file's SHA-256 and retrieval date. That rebuilt every
pack without changing a word of any text, and the commentary's rights record gained its legal status. `content-v3`
added the thirteen historical translations; `content-v2` the complete Russian Synodal translation and the Church
Slavonic Bible. `content-v1`, `content-v2` and `content-v3` stay published for the app versions that name them. `content-v4` was withdrawn before any app version named it.

## Editions by standing

Each edition records its standing and its legal status on its own, never one status for a whole language, and the
app shows both on the edition's page.

| Standing | Editions |
|---|---|
| Official text of an Orthodox Church | Библия (Синодално издание); Синодальный перевод (1876); Елизаветинская Библия (1757); Η Καινή Διαθήκη – Πατριαρχικό Κείμενο (1904); Η Παλαιά Διαθήκη κατά τους Ο΄ |
| Historical edition of an Orthodox Church, not its current text | Biblia Sfântului Sinod (ediția 1914) |
| Another edition suited to Orthodox reading, not published by a Church | World English Bible with Deuterocanon; Brenton's English Septuagint; Brenton's Greek Septuagint |
| Historical translation, not approved by an Orthodox Church | Свето писмо (Даничић–Караџић, 1868) and the thirteen editions below |

| Legal status | Meaning |
|---|---|
| `PUBLIC_DOMAIN_CONFIRMED` | The source states that the text is in the public domain, and its age agrees |
| `OPEN_LICENSE` | Published under an open licence; the batch follows its terms |
| `REDISTRIBUTION_EXPLICITLY_PERMITTED` | The rights holder's own notice permits the use, on the conditions it states |
| `PERMISSION_REQUIRED` | Protected by its publisher; listed in the app without its text until permission is granted |
| `RIGHTS_UNVERIFIED` | No digital copy with verified rights has been found; listed without its text |

Only the first three are ever published here.

## Historical translations

Public-domain Bibles in further languages. None is an official text of an Orthodox Church and none is approved by
one; the app says so wherever editions are listed. Each is `PUBLIC_DOMAIN_CONFIRMED`.

| Batch | Edition | Source | Status |
|---|---|---|---|
| `bible-sr-danicic-karadzic.zip` | Свето писмо: Vuk Karadžić's New Testament (1847) and Đura Daničić's Old Testament (1865), 1868, Serbian; 66 books | eBible.org `srp1868` | Public domain |
| `bible-fr-darby.zip` | La Sainte Bible (J. N. Darby, 1885), French | eBible.org `frajnd` | Public domain |
| `bible-it-diodati.zip` | La Sacra Bibbia (Diodati, 1885 revision), Italian | eBible.org `ita1885` | Public domain |
| `bible-es-rv1909.zip` | Santa Biblia – Reina-Valera 1909, Spanish | eBible.org `spaRV1909` | Public domain |
| `bible-de-luther-1912.zip` | Lutherbibel 1912, German | eBible.org `deu1912` | Public domain |
| `bible-de-luther-1545.zip` | Lutherbibel 1545, German | CrossWire via getBible.net `luther1545` | Public domain |
| `bible-ar-vandyck.zip` | Van Dyck Bible (1865), Arabic | eBible.org `arb-vd` | Public domain |
| `bible-cs-kralicka.zip` | Bible kralická (1613), Czech | eBible.org `ces1613` | Public domain |
| `bible-da-1931.zip` | Bibelen (OT 1931, NT 1907), Danish | CrossWire via getBible.net `danish` | Public domain |
| `bible-nl-statenvertaling.zip` | Statenvertaling with the apocrypha (1637), Dutch | CrossWire via getBible.net `statenvertalinga` | Public domain |
| `bible-fi-1776.zip` | Biblia (1776), Finnish | CrossWire via getBible.net `finnish1776` | Public domain |
| `bible-hu-karoli.zip` | Károli Biblia (revised), Hungarian | CrossWire via getBible.net `karoli` | Public domain |
| `bible-nb-1930.zip` | Bibelen 1930 (Det Norske Bibelselskap), Norwegian | CrossWire via getBible.net `bibelselskap` | Public domain |
| `bible-pl-gdanska.zip` | Biblia Gdańska (1881), Polish | CrossWire via getBible.net `polgdanska` | Public domain |

## Rights and attribution

### Bible texts

| Edition | Status | Attribution |
|---|---|---|
| Библия (Синодално издание) | `REDISTRIBUTION_EXPLICITLY_PERMITTED`: **not public domain.** © Светият Синод на Българската православна църква – Българска патриаршия. Used with exact attribution under the Synod's notice (below). | Библия (Синодално издание). Източник: Българска патриаршия – https://www.bg-patriarshia.bg |
| Синодальный перевод (1876), 77 книг | `PUBLIC_DOMAIN_CONFIRMED`: public domain, the translation of 1876; the digital text of the Russian Bible Society in CrossWire's RusSynodal module 1.9.1 ("Distribution License: Public Domain"), taken from getBible.net | Синодальный перевод (1876). Цифровая версия: Российское библейское общество / CrossWire (RusSynodal), общественное достояние; через getBible.net. |
| Елизаветинская Библия (1757) | `PUBLIC_DOMAIN_CONFIRMED`: public domain, printed 1751 and 1756–1757; rusbible.ru's digital text in CrossWire's CSlElizabeth module 1.5.2 ("Distribution License: Public Domain"), taken from getBible.net. In civil script; 3 Maccabees, 3 Ezra and Psalm 71:20 are missing from the source | Елизаветинская Библия (1757). Цифровая версия: rusbible.ru / CrossWire (CSlElizabeth), общественное достояние; через getBible.net. |
| Η Καινή Διαθήκη – Πατριαρχικό Κείμενο (1904) | `PUBLIC_DOMAIN_CONFIRMED`: public domain (eBible.org) | Η Καινή Διαθήκη, Πατριαρχικό Κείμενο (1904). Ψηφιακή έκδοση: eBible.org, κοινό κτήμα. |
| Η Παλαιά Διαθήκη κατά τους Ο΄ | `PUBLIC_DOMAIN_CONFIRMED`: public domain, ℗ Orthodox Media Network, published as is (eBible.org) | Η Παλαιά Διαθήκη κατά τους Ο΄. Ψηφιακή έκδοση: Orthodox Media Network (eBible.org), κοινό κτήμα. |
| World English Bible, British Edition, with Deuterocanon | `PUBLIC_DOMAIN_CONFIRMED`: public domain; "World English Bible" is a trademark, so the text is published unaltered | World English Bible, British Edition (public domain), eBible.org. |
| The Septuagint in English (Brenton, 1851) | `PUBLIC_DOMAIN_CONFIRMED`: public domain (eBible.org) | Brenton's English Septuagint (1851), public domain, eBible.org. |
| Biblia Sfântului Sinod (ediția 1914) | `OPEN_LICENSE`: the text of 1914 is in the public domain; the transcription is Romanian Wikisource's, licensed CC BY-SA 4.0, taken from only.bible's verse table, which leaves out the edition's subheadings and footnotes. This batch is shared under CC BY-SA 4.0. Changes: converted into the pack format and runs of whitespace made single; no word changed | Biblia, ediția Sfântului Sinod, București, 1914. Transcriere: Wikisource în limba română (CC BY-SA 4.0); fișier: only.bible. |
| Η Παλαιά Διαθήκη κατά τους Ο΄ (Brenton, 1851) | `PUBLIC_DOMAIN_CONFIRMED`: public domain (eBible.org `grcbrent`) | Η Παλαιά Διαθήκη κατά τους Ο΄, Brenton (1851), κοινό κτήμα, eBible.org. |
| Свето писмо (Даничић–Караџић, 1868) | `PUBLIC_DOMAIN_CONFIRMED`: public domain (eBible.org `srp1868`) | Свето писмо, превод Даничић–Караџић (1868), јавно власништво, eBible.org. |

The Bulgarian Patriarchate's notice ("Ползване на материали", https://bg-patriarshia.bg):

> Св. Синод на БПЦ благославя използването и цитирането на материали, но при точно позоваване на източника
> Българска Патриаршия (https://www.bg-patriarshia.bg) при съблюдаване на всички авторски права.

Anyone reusing that text must follow the notice; it gives no other licence. Every text is the source's own wording:
only markup was removed, entities decoded and runs of whitespace made single, never a word changed.

### Commentary

St. John Chrysostom, *Homilies on the Gospel of St. Matthew*, tr. Sir George Prevost, rev. M. B. Riddle (Nicene and
Post-Nicene Fathers, Series I, Vol. X, 1888). Digital text: Wikisource. `PUBLIC_DOMAIN_CONFIRMED` (PD-old). Four homilies (LIII,
LIV, LVIII, LXXIX) are absent from the Wikisource transcription; notes in brackets are the editors'.

### Engravings

Gustave Doré (1832–1883), engravings for the Bible (1866), **public domain**. The scans come from Wikimedia Commons,
each plate's file named in its provenance record:

- Plates 1–160 (Old Testament and Deuterocanon): the Commons set *Doré's English Bible*.
- Plates 161–241 (New Testament): *Nowy Testament Pana naszego Jezusa Chrystusa* (1892), scanned by Polona, the
  digital library of the National Library of Poland.

Processing: each New Testament engraving is cropped out of its page scan (no caption, page number or page edge kept);
every plate is converted to neutral grey with 0.5 % auto-contrast and saved as WebP (quality 82). Plates 173, 182,
192 and 227 (*Jesus Healing the Man Possessed*, *The Daughter of Herod Receiving the Head of John the Baptist*,
*Jesus Blessing the Little Children*, *The Death of Ananias*) are not included: no scan of usable quality was found
on Commons.

The plates' titles and descriptions in English, Bulgarian, Russian and Greek are part of the app.

# Glossary of the Bahasa Indonesia edition

Started from the glossary of `health-accessibility` (QGIS Intermediate), whose conventions this tutorial keeps. The
terms of fire monitoring below were read from the 18 translated chapters when this folder was set up (2026-12-19):
for each English term, the Indonesian the chapters use, and where they do not agree, an open point at the end.

## Conventions

- Prose numbers: decimal comma, thousands dot (48,1%; 181.386 deteksi; 153.330 km²; 113,3° BT), also for a value the
  reader types into a QGIS field. Versions keep dots (QGIS 4.4.0, CC BY 4.0). Code, quoted map text and values quoted
  from a QGIS screen stay as they are.
- Alt text: a number QGIS prints in a field, table or panel is quoted as the screen shows it (Distance m 750.000000);
  a number the alt text states itself uses the Indonesian format.
- The reader is *Anda*.
- Chapter = Bab, section = bagian, Part = Bagian, ledger Lnn stays as it is ("ledger", a space, the row ID).
- Chapter titles: `Bab N: ` + `title.id` of the chapter in `tutorial.yml`, in the front matter and the heading.
- QGIS menu, tool, dialog and option names stay in English and in bold, as the reader sees them on screen. On first
  use in a chapter one short gloss may follow.
- Quoted QGIS messages stay in English ("Could not add feature with geometry type LineString to layer of type
  Polygon"). Text quoted from an Indonesian source stays as it is (SiPongi, BMKG).
- Section names: Tujuan pembelajaran, Sebelum menjalankan, Lihat dulu sebelum lanjut, Satu langkah tambahan di
  Windows, Checkpoint, Pemecahan masalah (Gejala, Penyebab, Solusi), Selanjutnya. "Check:" in a heading =
  "Pemeriksaan:".
- Glance: "about 60 minutes" = "sekitar 60 menit", "advanced" = "lanjut" (Tingkat: lanjut); the title says
  *QGIS Tingkat Lanjut*, since *lanjutan* reads as "continuation". The QGIS **Advanced parameters** stay *parameter
  lanjutan*.
- Compass directions in prose: BT/BB for longitude, LU/LS for latitude (114° BT).
- Times in prose with a dot, as EYD writes them: pukul 00.32 WIB, 17.32 UTC, 13.30 waktu matahari setempat, also in
  tables of the chapter's own results (18 Des 04.16), with seconds too (pukul 14.50.59). A time QGIS shows or a data
  value carries stays as printed: a datetime in ISO form (2019-07-01 00:00, `17:56Z`), a field shown as 2019-09-12
  17:32 (UTC), and every time in code, backticks or alt text quoting the screen.
- Expressions, field names, layer names, function names and their arguments stay in English, in backticks, exactly
  as the reader types them. Model step descriptions (`One row per event`, `A polygon for every event`) stay in English:
  they are names the reader types and that the pictures show.
- Credits that a provider words stay in English ("Copernicus Sentinel data 2019", "Copernicus Climate Change
  Service").
- EYD: *bahasa Indonesia*, *bahasa Inggris* with a small b in running text; no space before % (48,1%); *di mana*
  only as a question word or in *di mana pun / di mana saja*, never as a conjunction (use *ketika*, *bila*, *tempat*).
- A sentence does not begin with a numeral: put *Sebanyak* in front of it.
- Literal calques to avoid (review of 2026-12-19): *membawa* for carry (a field, a copy, a name, a definition) =
  *memuat / menyertakan / memiliki* (wind that carries smoke stays *angin membawa asap*); *sepakat* for two
  measurements or routes that agree = *hasilnya sama / sejalan*, *tidak sejalan*; *berjalan dari* for a range =
  *mencakup (rentang) dari*, for a line = *membentang dari*; *dengan tangan* = *secara manual*; *keep* (a temporary
  layer) = *dibiarkan*, never *disimpan*; skewed data = *menceng*; *zoom out* = *diperkecil*; a duration in prose in
  *detik*, not *s*; *browser* = *peramban*; *cirrus* = *sirus*; *label* is Indonesian: *labelnya*, no hyphen.
- Words settled in the earlier tutorials: *file* (not berkas), *filter* (not saringan), *tile* (not ubin), *galat*
  for an error, *algoritme* (KBBI), *khatulistiwa* (not ekuator); a run (of a tool, model or script) = *proses*, not
  "kali jalan"; keep (features, rows) = *mempertahankan*, never *menyimpan* (= save).
- No em dashes: use " - " or ":".

## Terms

| English | Indonesian |
|---|---|
| layer, feature | layer, fitur |
| field (of a table) | field |
| attribute table | tabel atribut |
| project | proyek |
| expression | ekspresi |
| join | join |
| coordinate reference system | sistem referensi koordinat (CRS) |
| pixel | piksel |
| spatial index | indeks spasial |
| time zone | zona waktu |
| model, Model Designer | model, **Model Designer** |
| a model inside a model | model di dalam model |
| step (of a model, script or chain) | langkah |
| input, output | input, output |
| script | skrip; quoted messages keep "script" |
| check (the check of a chapter) | pemeriksaan |
| QGIS Advanced: Automated Fire Season Monitoring | QGIS Tingkat Lanjut: Pemantauan Musim Kebakaran Otomatis |
| QGIS Intermediate: Health Accessibility | QGIS Menengah: Aksesibilitas Kesehatan |

### Fire season monitoring (this tutorial)

| English | Indonesian |
|---|---|
| hotspot | titik panas |
| detection | deteksi |
| fire event | kejadian kebakaran; then kejadian |
| fire season | musim kebakaran |
| satellite pass (day, night) | lintasan (lintasan siang, lintasan malam) |
| confidence class | kelas kepercayaan |
| noise (of ST-DBSCAN) | noise |
| cluster | klaster; QGIS names stay (**Minimum cluster size**) |
| time window | jendela waktu |
| outline (of an event) | garis luar; hull stays hull |
| peat | gambut |
| burn scar | bekas terbakar (the title of Chapter 9) |
| burned area, mapped (Chapter 9) | luas terbakar |
| burned area, reported by SiPongi | luas kebakaran SiPongi (also in `tutorial.yml`) |
| burned-land mask | mask lahan terbakar |
| imagery (in general) | citra |
| scene (a Sentinel-2 product) | scene |
| band | band |
| cloud | awan |
| wind, rain | angin, hujan |
| mesh, mesh layer | mesh, mesh layer |
| dasarian (BMKG ten-day period) | dasarian |
| smoke | asap |
| downwind | searah angin |
| chain (of steps run every day) | rantai |
| bulletin | buletin; file names stay (`bulletin_2019-09-14.pdf`) |
| tile, tiles | tile |
| pyramids (of a raster) | piramida; the button **Build overviews (pyramids)** stays |
| QGIS Basics: Mapping a Kabupaten | Dasar QGIS: Memetakan Kabupaten; in a reference, "Bab 5 Dasar QGIS" |
| vector tiles | tile vektor; the tool names stay (**Write Vector Tiles (MBTiles)**) |
| size A, B, C (Chapter 17) | ukuran A, B, C |
| start QGIS (start-up time) | memulai QGIS |

## Settled on 2026-12-19

The open points found when this folder was set up, applied through `i18n/id/` and `tutorial.yml`:

- *bekas terbakar* for a burn scar everywhere, as the title of Chapter 9: 5 places in Chapters 1, 6 and 8 that said
  *bekas kebakaran*.
- *proses* for a run: 4 places in Chapters 12 and 13 that said *kali jalan*.
- `tutorial.yml`: *file* for *berkas* in the summaries of Chapters 10, 14 and 17; *luas kebakaran SiPongi* in the
  summary of Chapter 1; *tile vektor* in the summary of Chapter 16.
- Times in prose with a dot (see Conventions): 43 times in Chapters 1, 3, 4, 10 and 14 changed from a
  colon.

## Review of 2026-12-19

A reviewer's 42 suggestions on Chapters 1 to 18 and `README.id.md`, all applied through `i18n/id/` (one reworded:
Chapter 5 says *memberi hasil DBSCAN biasa*, the English being "gives DBSCAN back"), plus the same calques where they
were left in Chapters 1, 4, 9, 14 and 18. Part I is *Data dalam skala besar* in `tutorial.yml` and the READMEs, as in
Chapter 1. Alt text states its own scale in the Indonesian format (1:339.780), as Chapter 17 does.

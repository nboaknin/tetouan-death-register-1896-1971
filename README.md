# Tétouan Jewish Community Death Register (*Libro de Metim*, 1896–1971): Machine-Digitized Community Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25468174.svg)](https://doi.org/10.5281/zenodo.25468174)

> *Versión en español: [README.es.md](README.es.md)*

An open, machine-assisted transcription and structured dataset of the **Tétouan Jewish Community Death Register (*Libro de Metim*)**, maintained by the **Hebra Kadisha of Tétouan** (Morocco) from **26 Elul 5656 (September 4, 1896)** through **10 Tishrei 5731 (October 10, 1970)** (the 76th Hebrew year spanned by the register, 5656–5731, commonly cited in the literature as 1896–1971).

## Source & Archival Attribution

- **Original manuscript:** *Registro de Metim* (*Libro de Metim*), Hebra Kadisha de Tetuán, covering Elul 5656 to Tishrei 5731 (76 pages: 1 title page + 75 two-column ledger pages, numbered columns 1–146).
- **Digital scan source:** Published online by **Cementerio Judío de Tetuán** ([Documentos](https://www.cementeriojudiotetuan.org/index.php?file=Page&name=DOCUMENTOS) · direct PDF: [Sintitulo.pdf](https://www.cementeriojudiotetuan.org/Doc/Sintitulo.pdf)), courtesy of **Rav. Barúj Garzón Serfaty**.
- **Script & languages:** Moroccan Sephardic Hebrew cursive (*solitreo*) written in a mix of Hebrew and Haketía (Moroccan Judeo-Spanish in Hebrew letters), inside a Spanish commercial accounting ledger (*Debe* / *Haber*).
- **Scan redistribution policy:** Original manuscript scans are **not** mirrored in this repository. Every row in the dataset links directly to its corresponding page in the source PDF (`source_pdf_url`).

## Dataset Summary

| Metric | Value |
|---|---|
| Source PDF pages | 76 (1 title page + 75 data pages, 2 columns per page = 150 columns) |
| Total transcribed entries | **3,054** |
| Chronological span | **26 Elul 5656 (1896-09-04)** to **10 Tishrei 5731 (1970-10-10)** |
| Entries with computed Gregorian date | **2,957 / 3,054** (96.8%) |
| Confidence breakdown | `h` (high): 16 · `m` (medium): 199 · `l` (low): 2,839 |

### Chronological Scan-Order Note (2011 PDF)
In the 2011 scanned PDF (`Sintitulo.pdf`), **PDF page 16** (ledger columns 31–32, Hebrew years 5672–5673) and **PDF page 17** (ledger columns 29–30, Hebrew years 5671–5672) were swapped during assembly. This dataset restores true chronological ledger order (`page 15 → page 17 → page 16 → page 18`) while preserving the exact `pdf_page` number on every row so citations and links always open the exact scan page.

## Files Included (`data/`)

| File | Format | Description |
|---|---|---|
| `data/tetouan_deaths_1896_1971_master.csv` | UTF-8 CSV | Master table of all **3,054** transcribed death entries in chronological order |
| `data/tetouan_deaths_1896_1971_master.json` | UTF-8 JSON | Identical master table in JSON format |
| `data/tetouan_deaths_1896_1971_pages_index.csv` | UTF-8 CSV | Page-level index (75 data pages) mapping chronological sequence, PDF page, ledger column numbers, Hebrew years, and row counts |
| `data/tetouan_deaths_1896_1971_pages_index.json` | UTF-8 JSON | Identical page-level index in JSON format |

## Data Dictionary (`tetouan_deaths_1896_1971_master.*`)

| Column | Description |
|---|---|
| `entry_id` | Sequential row identifier (1–3054) in chronological ledger order |
| `pdf_page` | Page number (2–76) in `Sintitulo.pdf` |
| `ledger_col` | Sequential ledger column number (1–150, right-to-left) |
| `col_side` | Column position on the page (`1` = right column, `2` = left column) |
| `hebrew_year` | 4-digit Hebrew year (5656–5731), propagated chronologically across year headings and Tishrei rollovers |
| `hebrew_month` | Standardized Latin Hebrew month name (`Tishrei` through `Elul`, including `Adar I` / `Adar II`) |
| `hebrew_day` | Day of the Hebrew month (1–30) as recorded at the right margin of the entry (blank if illegible or cropped) |
| `gregorian_date` | Exact ISO Gregorian date (`YYYY-MM-DD`) computed via standard Hebrew-to-Gregorian calendar conversion (calibrated: `26 Elul 5656 = 1896-09-04`, `10 Tishrei 5731 = 1970-10-10`) |
| `full_line_hebrew` | Machine transcription of the original Hebrew / Haketía solitreo line (`[?]` marks unreadable words or letters) |
| `deceased_given_latin` | Standardized Sephardic/Moroccan Latin transliteration of the deceased's given name (when recorded) |
| `deceased_surname_latin` | Standardized Sephardic/Moroccan Latin transliteration of the surname |
| `relation_type` | Relationship recorded on the line (`self`, `wife_of`, `widow_of`, `son_of`, `daughter_of`, `child_of`, `mother_of`, `other`) |
| `related_person_latin` | Father's, husband's, or other named relative's name in Latin transliteration |
| `gender` | Inferred gender (`M`, `F`, or `U` for unknown) |
| `confidence` | Paleographic confidence rating: `h` (high), `m` (medium), `l` (low) |
| `qa_status` | Transcription/QA pass tier (`opus_4q`, `opus_high_qa_confirmed`, `opus_high_qa_probable`, `opus_high_qa_uncertain`) |
| `notes` | Brief paleographic or structural notes (e.g., `same_day` entries sharing the preceding day number) |
| `source_pdf_url` | Direct link to the corresponding page in `Sintitulo.pdf` |

## Methodology & Paleographic Limitations

1. **High-resolution quadrant cropping:** Each 300 DPI page of `Sintitulo.pdf` was rendered to PNG, cropped to remove the blank upper margin, and split into four overlapping native-resolution quadrants (top-right, bottom-right, top-left, bottom-left) so no handwriting was downscaled.
2. **Two-pass AI vision transcription + targeted high-effort QA:** All 75 data pages were transcribed first with `claude-sonnet-5-5` and then in full with `claude-opus-5-5`, followed by targeted high-effort `claude-opus-5-5` verification on ambiguous and priority entries.
3. **Honest paleographic caveats:**
   - The original 2011 PDF consists of 1-bit monochrome (JBIG2) scans of dense Moroccan *solitreo* handwriting written by multiple scribes over 75 years. Many lines are faint, ink-bled, or heavily cursive; accordingly, the majority of lines are honestly flagged with `confidence = l` and `[?]` markers rather than guessed.
   - Common Haketía abbreviations appear throughout: `מוחיר / מוז'יר` (*mujer de*, wife of), `ביודה` (*viuda de*, widow of), `איחו / איחה` (*hijo / hija de*, son / daughter of), `קריאטורה` (*criatura de*, infant/child of), `ן'` (*Ben-*).
   - **Always verify against the original scan** (via `source_pdf_url`) before drawing genealogical or historical conclusions. Researchers should also consult Jacob Bentolila's scholarly study *El Registro de Defunciones: Semblanza de la comunidad judía de Tetuán* (Ben-Zvi Institute, 2022).

## License & Citation

- **Transcription & structured data:** Dedicated to the public domain under **CC0 1.0 Universal** (see [LICENSE](LICENSE)).
- **Original scans:** All rights remain with the Hebra Kadisha of Tétouan and `cementeriojudiotetuan.org`.
- **Citation:** See [CITATION.cff](CITATION.cff) or use GitHub's *Cite this repository* button. DOI: [10.5281/zenodo.25468174](https://doi.org/10.5281/zenodo.25468174)

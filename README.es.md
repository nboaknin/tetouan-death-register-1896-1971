# Registro de Defunciones de la Comunidad Judía de Tetuán (*Libro de Metim*, 1896–1971): Conjunto de Datos Comunitario Digitalizado

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25468174.svg)](https://doi.org/10.5281/zenodo.25468174)

> *English version: [README.md](README.md)*

Transcripción abierta asistida por inteligencia artificial y conjunto de datos estructurados del **Registro de Defunciones de la Comunidad Judía de Tetuán (*Libro de Metim*)**, llevado por la **Hebra Kadisha de Tetuán** (Marruecos) desde el **26 de Elul de 5656 (4 de septiembre de 1896)** hasta el **10 de Tishrei de 5731 (10 de octubre de 1970)** (76 años hebreos, 5656–5731, citado habitualmente como 1896–1971).

## Fuente y Atribución Archivística

- **Manuscrito original:** *Registro de Metim* (*Libro de Metim*), Hebra Kadisha de Tetuán, de Elul 5656 a Tishrei 5731 (76 páginas: 1 portada + 75 páginas de libro contable a dos columnas, columnas 1–146).
- **Fuente digital:** Publicado en línea por **Cementerio Judío de Tetuán** ([Documentos](https://www.cementeriojudiotetuan.org/index.php?file=Page&name=DOCUMENTOS) · PDF directo: [Sintitulo.pdf](https://www.cementeriojudiotetuan.org/Doc/Sintitulo.pdf)), cortesía del **Rav. Barúj Garzón Serfaty**.
- **Escritura e idiomas:** Cursiva hebrea sefardí marroquí (*solitreo*) en una mezcla de hebreo y haketía (judeoespañol marroquí en caracteres hebreos), sobre un libro de contabilidad español (*Debe* / *Haber*).
- **Política sobre imágenes:** Este repositorio **no** redistribuye las imágenes originales del PDF. Cada fila enlaza directamente a la página correspondiente del PDF fuente (`source_pdf_url`).

## Resumen del Conjunto de Datos

| Métrica | Valor |
|---|---|
| Páginas del PDF fuente | 76 (1 portada + 75 páginas de datos, 2 columnas por página = 150 columnas) |
| Total de asientos transcritos | **3.054** |
| Cobertura cronológica | **26 Elul 5656 (1896-09-04)** a **10 Tishrei 5731 (1970-10-10)** |
| Asientos con fecha gregoriana calculada | **2.957 / 3.054** (96,8 %) |
| Distribución de confianza | `h` (alta): 16 · `m` (media): 199 · `l` (baja): 2.839 |

### Nota sobre el orden de escaneo del PDF de 2011
En el PDF escaneado de 2011 (`Sintitulo.pdf`), la **página 16** (columnas 31–32, años 5672–5673) y la **página 17** (columnas 29–30, años 5671–5672) aparecen intercambiadas. Este conjunto de datos restablece el orden cronológico real (`página 15 → página 17 → página 16 → página 18`) conservando siempre el número exacto de `pdf_page` en cada fila.

## Archivos Incluidos (`data/`)

- `data/tetouan_deaths_1896_1971_master.csv` y `.json` — Tabla maestra con los **3.054** asientos ordenados cronológicamente (hebreo original, transliteración latina, fecha hebrea, fecha gregoriana ISO, parentesco, nivel de confianza y enlace directo a la página del PDF).
- `data/tetouan_deaths_1896_1971_pages_index.csv` y `.json` — Índice de las 75 páginas de datos con correspondencia entre orden cronológico, página del PDF, columnas y años hebreos.

## Limitaciones Paleográficas

El PDF original de 2011 está escaneado en blanco y negro de 1 bit (JBIG2) y contiene escritura *solitreo* marroquí densa de múltiples escribanos a lo largo de 75 años. Muchas líneas presentan tinta corrida o desvaída; por honestidad académica, la mayoría de las líneas se marcan con `confidence = l` y marcadores `[?]` en lugar de adivinar letras ilegibles. **Verifique siempre cada asiento contra el escaneo original** antes de extraer conclusiones genealógicas o históricas.

## Licencia y Citación

- **Transcripciones y datos estructurados:** Dominio público bajo **CC0 1.0 Universal** (ver [LICENSE](LICENSE)).
- **Escaneos originales:** Todos los derechos pertenecen a la Hebra Kadisha de Tetuán y a `cementeriojudiotetuan.org`.
- **Citación:** Ver [CITATION.cff](CITATION.cff). DOI: [10.5281/zenodo.25468174](https://doi.org/10.5281/zenodo.25468174)

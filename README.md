# ICE facility, office and jurisdiction references

Directories of detention facilities and immigration-enforcement offices, plus ERO areas of responsibility (AORs) and county assignments, assembled by the Deportation Data Project. Use them to locate listed facilities and offices or attach documented ERO jurisdictions to county data. The four tables contain 881 facility records, 275 office records, 26 AOR records and 3,231 county assignments. They combine source vintages and are not a historical panel; the geography tables include a nongeographic headquarters placeholder.

## Start querying

Count facility directory records by state. These are directory records, not people detained or a historical facility panel.

Choose R or Python. Install datapond once: use `install.packages("datapond")` in R, or run `python -m pip install datapond` in a terminal.

### R

```r
library(datapond)
con <- dp_connect("ice-reference")
tryCatch({
  DBI::dbExecute(con, "SET threads=1")
  DBI::dbExecute(con, "SET memory_limit='128MiB'")
  DBI::dbExecute(con, "SET max_temp_directory_size='0B'")
  print(DBI::dbGetQuery(con, "SELECT state,count(*) AS facilities FROM facilities GROUP BY state ORDER BY facilities DESC,state LIMIT 5"))
}, finally = dp_disconnect(con))
```

### Python

```python
import datapond
con = datapond.connect('ice-reference')
try:
    con.execute("SET threads=1")
    con.execute("SET memory_limit='128MiB'")
    con.execute("SET max_temp_directory_size='0B'")
    print(con.execute("""SELECT state,count(*) AS facilities FROM facilities GROUP BY state ORDER BY facilities DESC,state LIMIT 5""").fetchall())
finally:
    con.close()
```

Queries run on your computer and read the byte ranges they need. A small result can still require a large scan. These examples limit DuckDB to one thread and a 128 MiB buffer pool with disk spill disabled; that is not a limit on the entire R or Python process. Larger analyses may need more memory or a local download with enough disk space.

<a id="coverage-fields-and-sources"></a>
<a id="additional-dataset-notes"></a>

## Tables, fields and joins

Frozen Datapond snapshot: 4 data tables, 4,413 stored source rows.
The dataset identifier is available in the live Datapond catalog.
Row totals mix table units and are not unique people, events or places.

| Table | Rows | Unit | What the dates mean |
|---|---:|---|---|
| `facilities` | 881 | One detention-facility directory record; not a detention event or historical facility panel | reference snapshot, not historical panel |
| `offices` | 275 | One office directory record across ERO, HSI and other listed agencies; not an ERO-only jurisdiction | reference snapshot, not historical panel |
| `aor` | 26 | One ERO area-of-responsibility record; 25 geographic areas plus one nongeographic HQ placeholder | reference snapshot, not historical panel |
| `county_aor` | 3,231 | One county-to-ERO-area assignment record; 3,230 county records plus one nongeographic HQ placeholder | reference snapshot, not historical panel |

See the [data dictionary](https://huggingface.co/datasets/Nason/ice-reference-database/resolve/ec3c83e296543f3a013555d505bb576b1685de43/DICTIONARY.md) for column definitions.

The facility table preserves four NULL detention_facility_code values and 75 missing coordinate pairs. Use _source_row as a pinned-file row reference, not a cross-release entity key. Preserve leading zeros in ZIP/FIPS/GEOID. Office fields are office_type, latitude and longitude; six obsolete population-summary fields from older facility documentation are absent from this payload.

Office names alone are not unique; the current `(agency, office_type, office_name, address_full)` combination is unique. Each geography table has one empty MULTIPOLYGON for HQ and no SQL-NULL geometry.

`aor` means area of responsibility. The office directory includes multiple agency labels (ERO, HSI and others); only the AOR and county-AOR tables describe ERO jurisdictions.

[DICTIONARY.md](DICTIONARY.md) records types, exact NULL counts, units and what the dates mean.

Original source flags and text are not coerced into new numeric categories.

<a id="source-scope-and-limitations"></a>

## Scope and interpretation

Facility scope starts with locations used since January 2025 plus newly listed sites; it is not a complete historical directory. Source observation vintages vary. The facility repository commit is December 18, 2026, retrieved December 20, 2026; its facilities-latest.parquet last changed December 9, 2026 and incorporates ICE website listings through December 9, 2026 (a December 15, 2026 website snapshot exists upstream as a separate file and is not yet folded into facilities-latest). The office repository data commit is April 21, 2026; later office-repository commits changed tooling only, and the four pinned office/AOR data files are byte-identical at the current upstream head. Neither commit date is a universal observation date.

AOR and county-AOR geometry is retained as WKB with NAD83 EPSG:4269 metadata, despite older codebook prose naming EPSG:4326. No coordinates are transformed or relabelled. Each geography table retains its nongeographic HQ placeholder; exclude it explicitly when analyzing geographic coverage. Do not silently drop source rows merely because a county or office name is NULL.

The office directory includes ERO, HSI and other agencies. Its AOR geography tables describe ERO responsibility only, not HSI territories or a historical boundary panel. The source office lists are described as September 2025 and county geometry derives from Census 2024 boundaries. Harlingen's FY2022 split and other source boundary caveats matter for time-specific joins. Facility codes need release/year coverage checks before LEFT JOINs to detention events. Office-name variants require an explicit reviewed crosswalk; no fuzzy link or legal-venue inference is supplied.

<a id="advanced-access-local-queries"></a>
<a id="snapshot-files"></a>

## Other ways to connect

[Download the database](https://huggingface.co/datasets/Nason/ice-reference-database/resolve/main/ice-reference.duckdb), [browse its files](https://huggingface.co/datasets/Nason/ice-reference-database/tree/main), or inspect the [reproducible source](https://github.com/ian-nason/ice-reference-database).

The first-use examples above use the live catalog. Local examples work with the downloaded snapshot.

### Local DuckDB queries

```python
import duckdb
con = duckdb.connect('ice-reference.duckdb', read_only=True,
                     config={'memory_limit':'128MiB','threads':'1'})
try:
    print(con.sql('SELECT state, count(*) AS facilities FROM facilities GROUP BY state ORDER BY facilities DESC, state LIMIT 5').fetchall())
finally:
    con.close()
```

```r
library(DBI)
con <- dbConnect(duckdb::duckdb(), dbdir='ice-reference.duckdb', read_only=TRUE)
tryCatch({
  dbExecute(con, "SET memory_limit='128MiB'")
  dbExecute(con, 'SET threads=1')
  print(dbGetQuery(con, "SELECT state, count(*) AS facilities FROM facilities GROUP BY state ORDER BY facilities DESC, state LIMIT 5"))
}, finally=dbDisconnect(con, shutdown=TRUE))
```

### Additional catalog connection examples

The first query above is the recommended package start. These retained alternatives run the same question through the live catalog.

```python
import datapond
con = datapond.connect("ice-reference")
try:
    print(con.sql("SELECT state, count(*) AS facilities FROM facilities GROUP BY state ORDER BY facilities DESC, state LIMIT 5").fetchall())
finally:
    con.close()
```

```r
library(datapond)
con <- dp_connect("ice-reference")
tryCatch(print(DBI::dbGetQuery(con, "SELECT state, count(*) AS facilities FROM facilities GROUP BY state ORDER BY facilities DESC, state LIMIT 5")), finally=DBI::dbDisconnect(con, shutdown=TRUE))
```

## Sources and maintenance

### Sources, license and provenance

Source: [Deportation Data Project (public records and FOIA)](https://deportationdata.org/data/processed/ice.html). License: CC0-1.0 data.

Every source byte hash, immutable URL and repository commit is in
[source-lock.json](source-lock.json). Every row is retained; `_source_row` is added
as an ordinal within the pinned member. Geometry, when present, is stored as WKB
in `geometry_wkb`, with all original metadata in `_geometry_metadata`. `_provenance`,
`_metadata` and `_columns` document the build.

Publisher: [Deportation Data Project](https://deportationdata.org/data/processed/ice.html).
Data license: CC0-1.0, as labelled by the publisher; see the retained license notes.
Cite government data collated by the Deportation Data Project and the pinned source
commit. Repository commit dates do not promise current observations or automatic refreshes.

Source documentation: [facilities](https://deportationdata.org/docs/ice/codebook-facilities.html) and [offices/AORs](https://deportationdata.org/docs/ice/codebook-offices.html). Actual pinned schemas and CRS override the older codebook discrepancies described above.

Snapshot SHA-256 `8a66093737a7fdee5a27590401566a10c99d04455fda48d3e80d783efc2a9dad` (25,964,544 bytes); the previous release snapshot was `c0c6f79bea8ad54e84c29103a7d854b68a381d931e104e2a3ccc03c1c80d70a5` (26,226,688 bytes) at Hugging Face revision `301dc3e65fb5115afaf633121fe8ea56cddf56e4`. The registry PR pins immutable Hugging Face revisions; a later `main` may refer to a newer snapshot.

### Reproduce and refresh

Use Python 3.11 or newer in a dedicated environment. Install the exact tested dependencies with `python -m pip install -r requirements.txt` (or use the pinned uv source in pyproject.toml), then:

```sh
python acquire_sources.py
python build_database.py --validate-only --report fresh-validation.json
python build_database.py --output fresh-ice-reference.duckdb
```

Downloads are pinned, bounded and SHA-verified; existing source files are checked
and reused. The importer preserves all source fields and compares every stored
row with the input using symmetric EXCEPT ALL. It uses one thread, 128 MiB DuckDB
memory, no spill, a 128 MiB working-file cap
and a 512 MiB physical free-space reserve. A watchdog interrupts work when a budget
is crossed. Builds are private until complete; hard-link publication refuses an
existing final database, manifest or orphan WAL path. Synchronous checks enforce the working-file cap and physical reserve after close and before publication; hash checks remain enabled under optimized Python. Failed/private files remain for inspection, with no cleanup
of unrelated work. Peak process memory can exceed DuckDB's buffer limit.

To refresh, review the publisher's changed files and definitions, update pins and
expected schemas/counts, run full source checks and Python/R smoke tests, and audit
both data and documentation. No scheduled or unattended refresh is configured.

Validation commands: `python -m unittest -v test_safety.py` and `python run_smoke.py --python /path/to/python --rscript /path/to/Rscript --r-library /path/to/R/library`. The latter needs the released Python and R datapond packages and an already installed HTTPFS extension. It uses only localhost and this database. See VALIDATION.md for the executed versions and results.

Public Datapond identifier `ice-reference` is available in the live catalog.
The smoke scripts use an isolated localhost registry, never a global registry edit.

The retained build smoke scripts use an isolated registry with the same database.

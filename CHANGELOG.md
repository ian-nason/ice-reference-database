# Changelog

## 2026-12-20 refresh

- Facilities source repinned from deportationdata/ice-detention-facilities commit
  `a311796374555f100435ae7578cac2a945eea5b1` (October 20, 2026) to commit
  `fbf77bccb938f49041697e1c0fe207e29a663ee3` (December 18, 2026, retrieved December 20, 2026).
  `data/facilities-latest.parquet` grew from 878 to 881 rows: three facility records were
  added (Appleton Detention Facility, Appleton MN; Henderson County Detention Center,
  Henderson KY; Winton ICE Processing Center, Winton NC), each with a NULL
  detention_facility_code and geocoded coordinates. No prior row changed or was removed;
  `_source_row` ordinals after each insertion point shift accordingly and remain
  per-release references only. NULL detention_facility_code count is now 4;
  core-based-statistical-area NULLs 166 to 168; combined-statistical-area NULLs 356 to 358.
  Schema unchanged. The pinned file incorporates ICE website listings through
  December 9, 2026; the upstream December 15, 2026 website snapshot is a separate file
  not yet folded into facilities-latest.
- Office, AOR and county-AOR sources are unchanged: the four pinned
  deportationdata/ice-offices data files at commit
  `1915d7a7a5bf0c16a395102fc8140ad6cd8bc83e` are byte-identical at the current upstream
  head (`835971c0a205deebaa0e814401c83efd34dd520e`, tooling-only changes); the stored
  `offices`, `aor` and `county_aor` tables are row-identical to the previous release,
  including geometry WKB and ordinals.
- Rebuilt snapshot: 4 tables, 4,413 stored source rows; `ice-reference.duckdb`
  SHA-256 `8a66093737a7fdee5a27590401566a10c99d04455fda48d3e80d783efc2a9dad`
  (25,964,544 bytes). Previous release snapshot
  `c0c6f79bea8ad54e84c29103a7d854b68a381d931e104e2a3ccc03c1c80d70a5` remains available
  at Hugging Face revision `301dc3e65fb5115afaf633121fe8ea56cddf56e4`.

## 2026-11-03

Initial audited public release: 878 facility, 275 office, 26 AOR and 3,231 county-AOR
records (4,410 rows).

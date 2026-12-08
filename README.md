# archive-sources

The raw source files behind the open datasets of [Lanka Data Layer](https://github.com/prabhavalabs/lanka-data-layer): the exact bytes fetched from each publisher, kept so that every number can be traced to its source and re-derived. It holds only files whose licence clearly allows redistribution (CC0, public domain, ODbL, CC BY and CC BY-SA, OGL, CDLA-Permissive, MIT, and Sri Lankan official texts excluded from copyright by the Intellectual Property Act s. 8(b)); files with unclear, restricted, non-commercial or no-derivatives terms are not published here.

Maintained by `lanka sources mirror`. **The files are also kept on the Lanka Data Layer server until they are verified here**; after that the server may delete its copy and read it back from this repository.

## Layout

| Path | What |
|---|---|
| Release `<source id>` | One asset per file, named `<first 12 hex of the SHA-256>-<original name>.<ext>`. A release never holds more than 950 assets; a larger source continues in `<source id>-2`, `-3`, … |
| `metadata/<source id>.jsonl` | One line per file: the upstream URL, SHA-256, size, media type, edition, fetch time, licence, and the GitHub release, asset and `url` |
| `NOTICE.md` | The licence, attribution and terms of every source |
| `.github/workflows/verify.yml` | A weekly check of every asset against the metadata |

A file's link has the form `https://github.com/lanka-data-layer/archive-sources/releases/download/<release>/<asset>`. It redirects to a time-limited download URL; keep the stable link.

## Verifying a file

GitHub computes a SHA-256 `digest` for every release asset. `lanka sources mirror` records a file as archived only after that digest and the size matched its own checksum, and `verify.yml` repeats the comparison every week for every file; a mismatch or a missing asset fails the workflow.

```bash
jq -c 'select(.source_id == "geonames") | {sha256, url}' metadata/geonames.jsonl
curl -sL -o f.bin "<url>" && shasum -a 256 f.bin
```

## Statistics

Last mirrored: 2026-12-08 20:18 UTC.

| Source | Licence | Files | Size |
|---|---|---:|---:|
| [esa-worldcover](metadata/esa-worldcover.jsonl) | cc-by-4.0 | 5 | 143.2 MiB |
| [faostat](metadata/faostat.jsonl) | cc-by-4.0 | 3 | 36.6 MiB |
| [geonames](metadata/geonames.jsonl) | cc-by-4.0 | 7 | 200.4 KiB |
| [hdx-cod-ab-lka](metadata/hdx-cod-ab-lka.jsonl) | cc-by-igo-3.0 | 5 | 169.2 MiB |
| [hdx-cod-ps-lka](metadata/hdx-cod-ps-lka.jsonl) | cc-by-igo-3.0 | 3 | 18.9 KiB |
| [ilostat](metadata/ilostat.jsonl) | cc-by-4.0 | 3 | 1021.9 KiB |
| [jrc-flood-hazard](metadata/jrc-flood-hazard.jsonl) | cc-by-4.0 | 12 | 20.0 MiB |
| [nuuuwan-lk-metro](metadata/nuuuwan-lk-metro.jsonl) | mit | 2 | 17.0 KiB |
| [osm-geofabrik](metadata/osm-geofabrik.jsonl) | odbl-1.0 | 3 | 414.0 MiB |
| [ourairports](metadata/ourairports.jsonl) | public-domain | 2 | 24.3 MiB |
| [overture-maps](metadata/overture-maps.jsonl) | cdla-permissive-2.0+odbl | 1 | 80.1 MiB |
| [wfp-vam](metadata/wfp-vam.jsonl) | cc-by-igo-3.0 | 1 | 4.2 MiB |
| [worldbank-sldu](metadata/worldbank-sldu.jsonl) | cc-by-igo-3.0 | 2 | 7.8 MiB |
| [worldbank-wdi](metadata/worldbank-wdi.jsonl) | cc-by-4.0 | 27 | 401.2 KiB |
| [worldclim](metadata/worldclim.jsonl) | cc-by-4.0 | 3 | 5.9 MiB |
| [worldpop](metadata/worldpop.jsonl) | cc-by-4.0 | 2 | 17.8 MiB |
| **Total** | | **81** | **924.7 MiB** |

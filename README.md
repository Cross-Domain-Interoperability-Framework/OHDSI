# OHDSI gaiaCatalog → CDIF harvest

Harvests schema.org dataset metadata from the OHDSI **gaiaCatalog** datastore
([OHDSI/gaiaCatalog `/datastore/data`](https://github.com/OHDSI/gaiaCatalog/tree/main/datastore/data),
published by the University of Miami **Geospatial Digital Special Collections /
GDSC**) and converts it to **CDIF Core + Discovery** JSON-LD.

## Layout

| Folder | Contents |
|--------|----------|
| `OHDSIMetadata/` | Source `meta_json-ld_{table_id}.json` files as fetched from gaiaCatalog (16 datasets) |
| `cdifMetadata/`  | Converted `cdif_{table_id}.json` — CDIF Discovery + Core conformant |
| `harvest_ohdsi_to_cdif.py` | The converter |

Run:

```bash
python harvest_ohdsi_to_cdif.py     # OHDSIMetadata/ -> cdifMetadata/
```

## What the converter does

The source documents are schema.org `Dataset` records authored with the default
vocabulary set to `https://schema.org/` (unprefixed tokens). CDIF needs explicit
`schema:` prefixes on `http://schema.org/` terms, `@type` as arrays, an explicit
`schema:identifier`, and a `schema:subjectOf` CatalogRecord carrying
`dcterms:conformsTo`. Key mappings:

- **Namespaces** — `https://schema.org/` default vocab → explicit `schema:`
  (`http://`) prefixes; `@type` normalized to arrays.
- **Identifier** — synthesized `schema:identifier` (PropertyValue) from the
  source `@id` (the stable GDSC detail URL) + `table_id`.
- **CatalogRecord** — a `schema:subjectOf` node (`schema:Dataset` +
  `schema:additionalType: dcat:CatalogRecord`) with `schema:about` (→ the
  dataset), a harvest/transformation **note** (`schema:description`),
  `schema:sdDatePublished`, and **`dcterms:conformsTo`** →
  `https://w3id.org/cdif/core/1.1` + `https://w3id.org/cdif/discovery/1.1`.
- **License** — carried through; when the source states none, the OGC nil value
  `http://www.opengis.net/def/nil/OGC/0/missing` is emitted so the CDIF
  license-or-conditionsOfAccess requirement is met.
- **spatialCoverage** — GeoNames `Place` refs kept; source bbox `GeoShape.polygon`
  rings converted to `schema:box` (`minLat minLon maxLat maxLon`), which the CDIF
  discovery SHACL accepts (polygon is not accepted).
- **measurementTechnique** — the verbose enumerated `DefinedTermSet` collapsed to
  the selected `DefinedTerm` (name + termCode).
- **additionalProperty** — a `schema:name` is derived from the `propertyID` URI
  (required by SHACL).
- **variableMeasured** — kept as `schema:PropertyValue` (discovery level, not
  `cdi:InstanceVariable`); stray whitespace in names/descriptions stripped and
  empty entries dropped.
- **isBasedOn** — reduced to pure `{@id}` references (upstream lineage links).
- **`about` (ETL events)** — the source's ETL pseudo-code events are placeholder
  stubs (`"TODO"`, `"nan"`) and are **not** carried over (noted in the record).

The output is **not** claimed as data_description or provenance: variables are
plain PropertyValues, and no structured provenance activity is present.

## Validation status (16/16)

Validated with the tools in `../validation`:

- **JSON Schema** (`CDIFDiscoverySchema.json`, via `tools/FrameAndValidate.py`):
  **16/16 pass**.
- **SHACL** (`ShaclValidation/CDIF-Discovery-Shapes.ttl`): **0 violations**.
  Remaining Warnings/Info are advisory source-data-completeness recommendations
  (non-URI `propertyID`s, missing variable descriptions, short names) — the same
  profile as the validation repo's own passing corpus.

```bash
# from ../validation
python tools/FrameAndValidate.py <file> -v --schema CDIFDiscoverySchema.json --frame CDIF-frame-2026.jsonld
python ShaclValidation/ShaclJSONLDContext.py <file> ShaclValidation/CDIF-Discovery-Shapes.ttl
```

## Note on nested datasets

`tz_2022_nbs` in the source is a **container** directory whose actual dataset is
the nested `tz_2022_nbs_districts`; that nested record is the one harvested.

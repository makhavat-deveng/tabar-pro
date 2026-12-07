# Engineering reference tables

The owner of a table controls its data, provenance and applicability. Place each UTF-8 CSV and its UTF-8 JSON companion beside each other. The source directories below become ordinary named packages in the installed distribution.

| Domain selector | Owner directory under `src/tabar_pro/` | Resource path relative to that owner |
|---|---|---|
| `standard_2800` | `06_standard_2800` | `data/<reference>/<edition>/<table>.{csv,meta.json}` |
| `loading_code` | `05_loading_code` | `data/<reference>/<edition>/<table>.{csv,meta.json}` |
| `concrete_code` | `07_concrete_code` | `data/inbr_part_9/<edition>/<table>.{csv,meta.json}` or `data/aba/<edition>/<table>.{csv,meta.json}` |
| `steel_code` | `08_steel_code` | `data/<reference>/<edition>/<table>.{csv,meta.json}` |
| `shared` | `09_reference_tables` | `data/<reference>/<edition>/<table>.{csv,meta.json}` |

Reserve shared storage for independently maintained data used by multiple domains, such as a geographic catalog with its own source and release. A reference-specific geographic classification belongs with that reference. Hierarchical datasets may use JSON and a separate domain-specific schema and reader. The service documented here loads flat tables and their metadata.

## Metadata schema version 1

| Fields | Contract |
|---|---|
| `schema_version` | Required integer `1`. |
| `table_id`, `title`, `domain`, `reference_id`, `reference_document`, `edition` | Required text. Table ID equals the filename stem. Domain, reference ID and edition match the selected resource location. Identifiers use ASCII letters, digits, underscores, hyphens or dots and start with a letter or digit. The qualified identity includes domain, reference and edition. |
| `publication`, `clause`, `source_document`, `source_location`, `review_record` | Text when known. Record the publication details, verified clause/table, source title or stable locator, printed page or equivalent location, and the review decision with reviewer and evidence. |
| `data_version`, `verification_status` | Required text version and one of `review_pending`, `verified`, `synthetic`. Verified requires source document, source location and a review record. The status records a documented review. The loader validates evidence fields structurally. |
| `applicability`, `notes` | Optional text retained for review and for the consumer's applicability decision. |
| `missing_value` | Required exact marker, typically an empty string. Numeric and Boolean tokens are disallowed as missing markers. A required cell with the marker causes a validation error. Optional values are returned as `None`. |
| `columns` | A nonempty object mapping CSV header names to definitions. Each definition declares `type` and Boolean `required`. Types are `text`, `integer`, `decimal` and `boolean`. Booleans are written `true` or `false`. Numeric fields declare `quantity_kind` with a unit understood by the central units service. A dimensionless scalar may omit `unit`. |
| `lookup`, `key_columns` | Required `"exact"` and an ordered nonempty list of distinct required columns without conversion. Every tuple must be unique. |
| `interpolation`, `extrapolation` | Optional Booleans. A declared permission requires a source document and location. Absent fields supply no permission. The loader performs exact lookups for all tables. |

One table version carries one review status. If only a subset has been verified, mark the whole version `review_pending` or publish the verified subset with its own scope and evidence. Missing optional values remain missing for every review status. To keep changes auditable, carry the qualified table identity, data version, selected key and source citation with downstream results.

## CSV, loading and lookup

Use a header row with one occurrence of each included column. A required header must be present. Optional headers can be omitted and return `None` throughout. Each record must contain one cell per included header. Quote commas and line breaks with standard CSV quoting. Use a decimal point with optional sign and exponent for decimal fields. Integer fields accept signed digit strings. Include unrounded values as printed or supplied by the reference, with any justified transcription conventions recorded in the notes.

```python
from pathlib import Path
from tabar_pro.reference_tables import load_table

# Synthetic example when run from the checkout.
table = load_table(
    "shared", "synthetic", "1", "dimensions",
    data_root=Path("tests/reference_tables/fixtures/data"),
)
row = table.lookup("nominal", 1)
offset = row.values["offset"]  # Source 3600.0000000000000 mm, canonical 3.6 m.
```

In production, omit `data_root` to resolve resources from the installed owning package. Selections use the edition and reference requested by the caller. A missing pair or unavailable edition raises `TableError`, with the qualified table ID, filename and row/column where available. Rows retain the starting physical CSV line. Unknown keys return `None`. Supply key values in metadata order with the declared types, including `Decimal` for decimal keys and `int` for integer keys.

Dimensional cells retain the original token, exact numeric source value, unit and quantity kind in `TableQuantity`. The canonical value uses the existing SI float conversion boundary without presentation rounding. Values outside that boundary fail validation. Unsupported units, incompatible dimensions, missing required values and ambiguous keys raise errors before the table becomes usable. Downstream rules can use these errors, unresolved applicability, unverified data or missing row/value to report cannot evaluate. An exact match establishes that a row exists in the selected dataset. Applying a code provision remains the responsibility of the engineering check.

## Add and verify a table

1. Obtain the authoritative document and exact edition, applicable amendments, printed table/clause and page or stable locator. Confirm the transcription, column units, field meanings, applicability, missing conventions and unique lookup key against that source.
2. Create the CSV and companion metadata in the owning domain. Increment the data version when changing the transcription or its interpretation. Record independent verification evidence before setting `verified`.
3. Add tests with known rows, boundary/missing cases, reference/edition selection and SI reference values. Rebuild the distribution and test loading with the default installed-package path. Setuptools includes `data/*/*/*.csv` and `data/*/*/*.meta.json` for each owner. Reinstall a strict editable checkout when adding package resources so its link tree includes them.
4. Apply the table only within a verified rule for its designated reference, edition and applicability. The fixture in `tests/reference_tables/fixtures/data/synthetic/1/` contains synthetic values for ingestion tests. The verified document, transcription and an independent numeric check are still needed before publishing the first engineering dataset.

# Handoff

The workspace is not a Git repository, so Git status and diff are unavailable.

## Current checkpoint

- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest --collect-only -q` collected 10 tests before the E2K changes: 6 in `tests/units/test_dimensions.py`, 2 in `test_conversion.py`, and 2 in `test_quantity.py`. `test_dimensions.py` is present and collected. `test_registry.py` is absent and was not collected. Registry coverage comes from conversion tests and does not cover every registered symbol or duplicate registration.
- Changed `src/tabar_pro/units/02_registry.py` to register kgf using the existing standard-gravity constant. Added the reader, immutable data representation and metadata extraction in `src/tabar_pro/model_identification/01_e2k_reader.py`, `02_model_data.py`, `03_model_info.py`, and package exports in `__init__.py`.
- Added `tests/model_identification/test_e2k_reader.py` and sanitized `tests/model_identification/fixtures/minimal.e2k`.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/model_identification` — 8 passed.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` — 18 passed.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -c 'from tabar_pro.model_identification import read_e2k; x = read_e2k("E2K_Sample_File.e2k"); print(x.program, x.version, x.force_unit, x.length_unit, x.temperature_unit, bool(x.title), bool(x.model_name))'` — `ETABS 22.7.0 kgf m °C True True`.

## Scope and next action

The reader recognizes the sample's PROGRAM/VERSION, UNITS, TITLE2 and PROJECTINFO MODELNAME syntax in their observed sections. PROGRAM and UNITS are required, optional metadata is None when absent. Only KGF, M and C unit tokens are supported. Celsius is identified as an offset unit and is not convertible through the multiplicative registry. The file is decoded as Latin-1 to preserve bytes and recognize ASCII declarations; non-ASCII metadata may require an explicit encoding policy. Other ETABS versions and declaration variants are unverified. No geometry or engineering compliance is evaluated.

Next, establish the export encoding and obtain further representative declarations before expanding the reader. Add dedicated registry coverage when working on the units subsystem.

## Registry and E2K unit boundary checkpoint

- Added `tests/units/test_registry.py` covering all currently registered symbols and scales, unknown and ambiguous symbols, invalid definitions, duplicate symbols, and public kgf conversion. Updated `tests/model_identification/test_e2k_reader.py` to check that declared °C cannot be used in conversions or to construct a canonical quantity.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/units/test_registry.py tests/model_identification/test_e2k_reader.py` — 65 passed.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` — 75 passed.
- kgf is convertible through the public units interface. The registered reference scale is 1 kgf = 9.80665 N. No unit definitions were added in this checkpoint.
- The reader reports °C as declared, but the units registry rejects it for conversion and canonical quantity construction. Offset temperature conversion remains unimplemented. The export encoding remains unverified; the reader currently decodes with Latin-1 and non-ASCII metadata may be misinterpreted.
- Next action: establish the actual export encoding and requirements for offset-temperature conversion before implementing either capability.

## Canonical storage contract and proposed catalog

- Normalized model data and calculation results, when persistence is implemented, must use unrounded canonical SI values: m, kg, s, K for absolute temperature, rad, N, N·m, Pa, and N/m as applicable. Preserve original values and units for traceability. Normalize through the central conversion service exactly once; never reinterpret canonical values as display units. Unit profiles apply only to presentation and exported reports or tables.
- Unsupported conversion must preserve raw input and a diagnostic, omit the canonical value, and prevent dependent checks from reporting compliance. Celsius conversion remains unsupported. The original E2K and each managed archival copy must remain byte-for-byte unchanged.
- The proposed first catalog milestone archives source files and catalogs revisions only. It does not persist normalized model data or results. No normalized persistence or reopen path exists yet, so the 3600 mm storage/reopen test is pending until such persistence is introduced. The existing quantity test verifies 3600 mm normalizes to 3.6 m in memory.
- `src/tabar_pro/units/03_conversion.py` now owns the SI normalization operation; `04_quantity.py` delegates to it while preserving source value and unit. Unsupported units continue to raise explicit errors at this boundary. No diagnostic persistence or engineering-check workflow exists yet.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/units tests/model_identification` — 75 passed.
- `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` — 75 passed.
- Proposed catalog layout is `<library>/catalog.sqlite3` and `<library>/revisions/<model-uuid>/<revision-uuid>.e2k`. Assign stable model UUID and unique local display number on registration. Display names are editable and non-unique. Require explicit new-model or specified-model new-revision choice. Each revision receives a UUID and per-model sequence, fingerprint, import diagnostics, and unchanged managed source. Reopen by revision identity and verify its fingerprint. Successful parsing does not establish readiness for engineering checks. Duplicate content must be reported and registration explicitly chosen. Test duplicate imports, failed saves, revision history, and reopening after the original moves.
- The new persistence layer remains pending the user's requested approval. Next action after approval is implementation and testing of that archival milestone, with crash and save-failure recovery addressed explicitly.

## E2K model identification milestone

`tabar_pro.model_identification.identify_model(path)` now runs the structured in-memory workflow in `18_identify_model.py`. The existing `read_e2k(path)` remains the strict metadata entry point. The workspace contains two byte-identical copies of the ETABS 22.7.0 sample. There is no TaBar Pro project configuration or workspace AGENTS.md. The supplied Pirak Group instructions and the sibling Seismic Load project's `src/standard_2800/05_seismic_design_category.py` provided the formatting reference.

| Supported section | Identified records and fields |
|---|---|
| PROGRAM INFORMATION, CONTROLS, PROJECT INFORMATION | PROGRAM/VERSION, UNITS, TITLE2, PROJECTINFO MODELNAME. Observed unit tokens are KGF, M and C. |
| STORIES - IN SEQUENCE FROM TOP | STORY name, height or elevation, master designation, and similarity references to declared master stories. |
| POINT COORDINATES | Named POINT records with two plan coordinates. |
| LINE CONNECTIVITIES | Observed BEAM and COLUMN variants, point endpoint names, and the original trailing integer from the record. The integer has no assigned engineering meaning. |

`01_e2k_reader.read_source` reads the file once and `scan_sections` retains source lines. `04_stories.identify_stories` and `09_joints.identify_points` read the original numeric tokens. `02_model_data.identify_length` validates each numeric token and calls the public `units.normalize(value, registry_unit, kind="length")`. The central service uses the registry and dimension checks, then returns the canonical value and symbol. `IdentifiedQuantity` stores both canonical fields on success and preserves the exact numeric token and original declared unit token. The raw token `M` therefore accompanies canonical unit `m`. A valid zero has canonical value `0.0`. An unavailable result has both canonical fields set to `None`. The tests cover public conversion of 1kgf to 9.80665N and 3600mm to 3.6m at the central normalization boundary. The E2K fixture declares metres.

Diagnostics are returned in `IdentifiedModel.diagnostics` with a code, message, section, and source context when available. Conflicting record identifiers are excluded from the supported inventory. `10_frame_members.identify_frames` marks absent or ambiguous endpoint references unresolved. A resolved reference confirms point identity. The caller still needs to check its coordinates and other required engineering data. Missing sections, an absent terminator, and unsupported populated sections are reported. The result contains no engineering compliance assessment.

Celsius is retained as a declaration and produces an unsupported conversion diagnostic. The workflow has no verified temperature value records or offset conversion, so it produces no canonical temperature values. Latin-1 decoding preserves source bytes and is accompanied by a warning if non-ASCII bytes occur. The export code page and correct interpretation of non-ASCII identifiers remain unverified. The recognized syntax covers the supplied sample. Other sections and variants, including grids, materials, section properties, diaphragms, areas, assignments, loads, and analysis or design settings, require their own verified field semantics and fixtures. Next, obtain a verified sample and reference for frame-section assignments and the observed trailing connectivity codes before linking connectivity to section properties or assembling three-dimensional members.

Changed files:

- `src/tabar_pro/model_identification/` files `01_e2k_reader.py`, `02_model_data.py`, `03_model_info.py`, `04_stories.py`, `09_joints.py`, `10_frame_members.py`, `18_identify_model.py`, and `__init__.py`.
- `src/tabar_pro/units/` files `03_conversion.py`, `05_interfaces.py`, and `__init__.py`.
- `tests/model_identification/test_identify_model.py`, `tests/model_identification/fixtures/identification.e2k`, and `HANDOFF.md`.

Verification:

- Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 75 passed.
- Targeted `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/model_identification tests/units` returned 83 passed.
- Final `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 83 passed.
- The supplied sample returned 7 stories, 24 plan points, and 39 frame connectivity records with resolved endpoints. Diagnostics comprised 32 unsupported sections, one unsupported temperature conversion and one encoding warning.
- `sha256sum E2K_Sample_File.e2k` returned `6aa334953140823de296039db4e1a779a2af5b313eb06e986ee01e7220995de4` before and after identification.

## Frame placement, joint geometry, and section references

`identify_model(path)` now returns `frame_sections` and `frame_placements` alongside the existing records. The supplied ETABS 22.7.0 export contains **7 stories, 24 plan points, 39 connectivity records, and 189 verified frame placements with 3D joint geometry**. The placements comprise 125 beams and 64 columns. All 189 section references resolve to one of 19 primary definitions. These counts describe story-specific joint geometry and section identities. Section dimensions, insertion points, end offsets, materials, and analysis properties still require their own interpretation.

| Interpretation | Evidence and supported scope |
|---|---|
| Story elevations | The sample labels its stories top to bottom and gives HEIGHT records above the terminal ELEV. The [CSI Story Data Form](https://docs.csiamerica.com/help-files/etabs/Menus/File/New_Model/Story_Data_Form.htm) defines HEIGHT as the distance to the level below and describes elevations calculated from the explicit base. Start with the canonical bottom ELEV and sum positive canonical interstory heights upward. A missing or ambiguous record interrupts that chain. |
| Frame and story identity | The sample's LINE ASSIGNS block at lines 369–558 repeats LINE identifiers across named STORY records. The observed assignment begins with the frame label, story, and SECTION field. The [CSI tutorial's Beam Information example](https://docs.csiamerica.com/manuals/etabs/Introductory%20Tutorial.pdf#page=105) shows a frame's story, label and section property. |
| Endpoint mapping | The sample's LINE records include the BEAM 0 and COLUMN 1 forms at lines 190 and 202. The [ETABS 22 round-trip importer](https://github.com/GiorgioBurbanelli89/hekatan-struct-lineal/blob/main/examples/src/shared/e2kParser.ts) documents the second point as J on the assigned story and the first as I the trailing number of stories below it. The [CSI ETABS 20 Column Bays report, table 1.5](https://comms.southsudanngoforum.org/uploads/short-url/ewO6QKjlQnaU0EjJFzYrS91znuk.pdf#page=15) corroborates the I-end-below convention. This implementation accepts only the two variants observed in the supplied export and requires explicitly identified two-coordinate points. |
| Section definitions | The sample's FRAME SECTIONS block at lines 96–118 contains named primary MATERIAL/SHAPE declarations and separate MMOD/WMOD records. LINEASSIGN SECTION names refer to the primary declarations. Modifier records do not establish a section identity. Definition fields beyond MATERIAL and SHAPE stay in the source record. |

`04_stories.derive_story_levels` derives canonical story elevations. `07_sections.identify_sections` indexes primary definitions. `10_frame_members.identify_frame_placements` groups assignments by frame and story, resolves references, and calls `_assemble_geometry` using existing canonical coordinates without another conversion. `FrameGeometry.connectivity.source` traces the LINE record. Each `FrameEndpoint` carries the POINT record, the STORY record, its linked lower elevation chain, and its `coordinates_m`. `FramePlacement.sources` retains all associated assignment declarations.

`FramePlacement.geometry` and `section_status` can be inspected independently. Missing, conflicting, malformed, unsupported, or unresolved section references leave usable joint geometry available. A point or elevation failure can leave a valid section assignment available. An invalid frame or story key leaves the placement unresolved while retaining any uniquely identified section definition. Unknown trailing tokens remain in `FrameConnectivity.trailing_token` and the source record. Geometry is unavailable for those variants, unsupported point forms, or incomplete endpoint pairs. No encoding or temperature-conversion changes were made in this slice.

Changed files are `src/tabar_pro/model_identification/02_model_data.py`, `04_stories.py`, `07_sections.py`, `10_frame_members.py`, `18_identify_model.py`, `tests/model_identification/test_identify_model.py`, `tests/model_identification/test_frame_placements.py`, `tests/model_identification/fixtures/frame_placements.e2k`, and `HANDOFF.md`.

- Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 83 passed.
- Targeted `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/model_identification` returned 33 passed.
- Full suite `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 99 passed.
- `sha256sum E2K_Sample_File.e2k 00_ETABS/Main/E2k/E2K_Sample_File.e2k` reported `6aa334953140823de296039db4e1a779a2af5b313eb06e986ee01e7220995de4` for both copies before and after implementation. Git status is unavailable in this workspace.

Next, obtain paired ETABS joint and frame connectivity table exports for a controlled model that includes a sloped or multi-story member and point elevation offsets. Match the I/J joint IDs and coordinates against its E2K before supporting additional connectivity codes or three-coordinate POINT records.

## Cross-file identification and offset diagnostics

The available originals comprise one seven-story model family. Every original text file declares ETABS 22.7.0 and `KGF M C`. The two E2K copies are byte-identical. All four ETABS text backups have identical ordered STORY, POINT, and LINE fields after whitespace normalization. The PERIOD backups differ in LINEASSIGN fields, but all placements resolve to the same frame, story, section name and joint coordinates. These are repeatability checks across source copies and backups of one building. The three-story fixture and the two-story variant derived from it exercise different labels, plan coordinates, heights, and base elevations as software tests.

| Source read by `identify_model(path)` | Stories / points | Source LINE records | Placements | Complete / unavailable joint geometry | Sections resolved / missing / invalid / unresolved |
|---|---:|---:|---:|---:|---:|
| `E2K_Sample_File.e2k` | 7 / 24 | 39 | 189 | 189 / 0 | 189 / 0 / 0 / 0 |
| `00_ETABS/Main/E2k/E2K_Sample_File.e2k` | 7 / 24 | 39 | 189 | 189 / 0 | 189 / 0 / 0 / 0 |
| `00_ETABS/Main/PROJECT_MODEL_V13.$et` | 7 / 24 | 39 | 189 | 189 / 0 | 189 / 0 / 0 / 0 |
| `00_ETABS/PROJECT_MODEL_V13.$et` | 7 / 24 | 39 | 189 | 189 / 0 | 189 / 0 / 0 / 0 |
| `00_ETABS/PERIOD_V13.$et` | 7 / 24 | 39 | 189 | 189 / 0 | 189 / 0 / 0 / 0 |
| `00_ETABS/New folder/PERIOD_V13.$et` | 7 / 24 | 39 | 189 | 189 / 0 | 189 / 0 / 0 / 0 |
| Fixture `frame_placements.e2k` | 3 / 2 | 2 | 3 | 3 / 0 | 3 / 0 / 0 / 0 |
| Fixture `identification.e2k` | 3 / 2 | 2 | 0 | 0 / 0 | 0 / 0 / 0 / 0 |
| Fixture `minimal.e2k` | 0 / 0 | 0 | 0 | 0 / 0 | 0 / 0 / 0 / 0 |

Each original has 125 complete beam placements and 64 complete column placements. Each reports 30 unsupported populated sections covering grids, materials, areas, point assignments, loads, and analysis or design settings. Each also reports an unsupported Celsius conversion and an unverified encoding warning. The three-story placement fixture reports the Celsius diagnostic. The standalone identification fixture has two connectivities without LINEASSIGN records. The metadata-only fixture also reports three missing geometry record sections. The audit checked source bytes before and after identification. Both E2K files retain SHA-256 `6aa334953140823de296039db4e1a779a2af5b313eb06e986ee01e7220995de4`.

### Reference comparison

Inspected the Access catalog in `00_ETABS/Main/E2k/Output.accdb` with a temporary read-only MDB Tools extraction. Its Program Control table identifies ETABS 22.7.0 and `kgf, m, C`. Its tables cover story and diaphragm response, modal results, and tributary area. It contains neither joint-coordinate nor frame-connectivity tables. The two `.OUT` files are analysis logs. Native ETABS model binaries provide no self-contained tabular reference in this workspace. The Access file retains SHA-256 `305b445a667c05ac696e9607e0a80f94739cd24067258c4ce3e52ef6af5d1219`.

Independent ETABS endpoint comparison was unavailable. Matched, unmatched, ambiguous, and mismatched counts and a coordinate comparison tolerance are therefore unavailable. Prior references support the current BEAM 0 and COLUMN 1 interpretations. The sample geometry counts above report parser results within that scope.

### Offset handling and verification

- `09_joints.py` and `02_model_data.py` retain a third POINT field as `extra_coordinate_token` with a source-linked diagnostic. Existing X and Y normalization remains available. A dependent frame's geometry stays unavailable even for a third field of zero. `10_frame_members.py` reports explicit OFFSETXI/YI/ZI/XJ/YJ/ZJ tokens on any LINEASSIGN record for the placement. Geometry stays unavailable for such placements while section resolution continues independently. The reference shows these fields can occur on their own LINEASSIGN. [ETABS 22 round-trip parser](https://github.com/GiorgioBurbanelli89/hekatan-struct-lineal/blob/main/examples/src/shared/e2kParser.ts)
- Explicit LENGTHOFFI/J fields receive separate diagnostics. Coordinates in this API describe the connected joints. An end length offset affects the clear member length, which this slice does not compute. [CSI joint offsets](https://docs.csiamerica.com/help-files/etabs/Menus/Assign/Shell/Insertion_Point.htm) · [CSI end length offsets](https://docs.csiamerica.com/help-files/etabs/Menus/Assign/Frame/End_Length_Offset.htm)
- All originals use two-coordinate POINT records, BEAM 0, and COLUMN 1. No original contains the explicit offset fields above. The offset tests use deliberately modified fixtures to exercise rejection and traceability. Other connectivity variants, braces, point elevation offset semantics, insertion-point transformations, and section engineering properties remain unsupported.
- Changed `src/tabar_pro/model_identification/02_model_data.py`, `09_joints.py`, `10_frame_members.py`, `tests/model_identification/test_frame_placements.py`, and `HANDOFF.md`.
- Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 99 passed.
- Targeted `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/model_identification` returned 39 passed.
- Final `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 105 passed.

Next, supply an E2K plus matching ETABS joint coordinate and frame object connectivity tables from the same save. Include units, coordinate precision, story labels, frame label or unique name, end-I and end-J joint IDs, and global XYZ. For offset validation, also include the insertion-point and end-length offset assignment tables. A geometrically distinct building or a controlled sloped-member example would extend the evidence beyond this model family.

## Reference re-audit and regression coverage

The six original files in the cross-file table above were rerun through `identify_model(path)`. Each file reproduced 7 stories, 24 plan points, 39 source LINE records, 189 story-specific frame placements, 189 complete supported joint geometries (125 beams and 64 columns), and 189 resolved section identities. There were zero unavailable placements and zero missing, invalid, or unresolved section references in these inputs. Each run again returned 30 unsupported-section diagnostics, one Celsius conversion limitation, and one encoding warning. Hashes before and after each read matched. The two E2K copies are byte-identical. The four text backups describe the same geometry and section assignments across the supported fields. The additional native model binaries have no distinct, usable E2K and matching endpoint table exports in this workspace.

### Limited reference cross-check

Read `00_ETABS/Main/E2k/Output.accdb` again using the temporary MDB Tools extraction. `Program Control` reports ETABS 22.7.0 and `kgf, m, C`. The Access catalog does not identify the save or revision corresponding to the E2K. The result table `Diaphragm Center Of Mass Displacements` contains `Story`, `Diaphragm`, `Point`, `X`, `Y`, and `Z`, as well as displacement result fields. Its 994 rows yield one D1 elevation across the reported load cases per exact story label. Deduplicated by story and distinct diaphragm/Z pair, its seven values corroborate the derived story elevations. The matching version, units, story labels, diaphragm label, and elevations establish consistency. A same-save reference is still required. [CSI ETABS analysis results documentation](https://docs.csiamerica.com/help-files/etabs/Menus/Analyze/Set_Load_Cases_to_Run.htm)

| Story | E2K STORY line | Access D1 Z (m) | Absolute difference (m) |
|---|---:|---:|---:|
| BASE | 19 | -0.3 | 0 |
| S1 | 18 | 3.2 | 0 |
| S2 | 17 | 6.800000000000001 | 0 |
| S3 | 16 | 10.4 | 0 |
| S4 | 15 | 14 | 0 |
| ROOF | 14 | 17.6 | 0 |
| SARPELEH | 13 | 20.8 | 0 |

Used the parser's SI story levels from the public endpoint results and normalized the Access Z strings with `tabar_pro.units.normalize(value, "m", kind="length")` using the reported Access units. The absolute tolerance was 1e-12m for this cross-check of serialized, high-precision metre values, to cover floating-point roundoff. All seven matched exactly after parsing. There were zero missing, extra, ambiguous, or mismatched story values.

The Access Point numbers label diaphragm result locations. For example, its ROOF D1 Point 2 has different X and Y values from E2K POINT 2. The Access file has neither joint object coordinates nor frame object connectivity, so no independent end-I/end-J, XYZ, or frame reconciliation counts can be reported. The story-only tolerance is not a tolerance for a future coordinate export.

### Tests and next evidence

Updated `tests/model_identification/test_frame_placements.py` to compare every copy and backup to the root E2K by story and frame name, including ordered end-I and end-J point labels, endpoint stories, SI coordinates, and section reference. Added fixture tests for a joint offset on the same record as SECTION and for an unsupported BRACE connectivity record. The tests confirm that geometry stays unavailable for those placements while known section definitions and source data remain available. Additional connectivity and offset interpretations remain unverified.

- Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 105 passed.
- Targeted `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/model_identification` returned 45 passed.
- Full suite `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 111 passed.
- Both E2K copies and the Access file retained their documented SHA-256 hashes.

For the independent frame comparison, use the same saved ETABS model to export **ETABS .e2k Text File** and **ETABS Tables to Excel** or **ETABS Tables to Access**. Include Program Control with version and units, joint object coordinates with story, plan label, unique joint ID, and undeformed global X/Y/Z at full export precision, and frame object connectivity with story, frame label and unique name, and ordered end-I/end-J unique joint IDs. Include the identity mapping tables if the connectivity and coordinate tables omit labels or story. Include insertion-point and end-length offset assignments for any offset cases, and give the saved revision and export units. A separate building or controlled sloped/multi-story example with the same table set is needed to expand coverage beyond this model family. [CSI Export](https://docs.csiamerica.com/help-files/etabs/Menus/File/Export/Export.htm) · [CSI Labels and Unique Names](https://docs.csiamerica.com/help-files/etabs/Keyboard_Commands_and_Special_Features/Labels_and_Unique_Names.htm) · [CSI Joint Geometry](https://docs.csiamerica.com/help-files/etabs/Keyboard_Commands_and_Special_Features/Information_Forms/Joint_Object_Information_Form_Geometry_Tab.htm)

## Pre-implementation module inventory

Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 111 passed. The workspace has no Git metadata or applicable on-disk AGENTS.md or project dependency configuration. Conventions come from the supplied Pirak Group instructions and the sibling Seismic Load formatting reference. The two E2K copies and four text backups are one ETABS 22.7.0 model family. The Access catalog provides diaphragm results and version/units context. Paired joint and frame tables remain unavailable.

| Module | Before this stage | Evidence or blocker |
|---|---|---|
| 01_e2k_reader.py | Public read_e2k, shared reader and record matcher. Reader and workflow tests. | Verified section framing and ASCII syntax. Export code page unverified. |
| 02_model_data.py | Public workflow result data and identify_length. Quantity and workflow tests. | Central SI normalization, source locations, and incomplete results. |
| 03_model_info.py | identify_metadata and extract_model_info used by both entry points. Reader and workflow tests. | PROGRAM, UNITS, TITLE2, MODELNAME and the observed KGF/M/C tokens. |
| 04_stories.py | identify_stories and derive_story_levels, called by identify_model. Workflow and frame tests. | STORY order, HEIGHT and bottom ELEV. |
| 05_grids.py | Empty, no callers or tests. | GRIDSYSTEM and GRID with Cartesian axis ordinates. |
| 06_materials.py | Empty, no callers or tests. | MATERIAL primary TYPE and property continuations. Need evidence for each property before interpreting it. |
| 07_sections.py | identify_sections called by identify_model. Frame tests. | FRAMESECTION identity/material/shape. Rectangular D/B and shell declarations are visible in the sample. |
| 08_diaphragms.py | Empty, no callers or tests. | DIAPHRAGM NAME and POINTASSIGN with DIAPH. |
| 09_joints.py | identify_points called by identify_model. Workflow and frame tests. | Two-coordinate POINT and raw extra field. No paired joint coordinate table. |
| 10_frame_members.py | identify_frames and identify_frame_placements called by identify_model. Frame tests. | BEAM 0, COLUMN 1 and LINEASSIGN SECTION. No paired ordered endpoint table. |
| 11_area_members.py | Empty, no callers or tests. | AREA FLOOR point lists and AREAASSIGN SECTION. Geometry needs endpoint/elevation evidence. |
| 12_load_patterns.py | Empty, no callers or tests. | LOADPATTERN TYPE and SELFWEIGHT. SEISMIC option continuations. |
| 13_load_assignments.py | Empty, no callers or tests. | LINELOAD/AREALOAD target, pattern, direction and FVAL for uniform force. Trapezoidal placement needs separate evidence. |
| 14_analysis_settings.py | Empty, no callers or tests. | ACTIVEDOF and iterative PDELTA records. Mesh and mass-source details need scoped validation. |
| 15_load_cases.py | Empty, no callers or tests. | LOADCASE type and linear static LOADPAT/SF. Other variants need separate evidence. |
| 16_load_combinations.py | Empty, no callers or tests. | COMBO TYPE and LOADCASE/SF. No nested-combination record observed. |
| 17_design_settings.py | Empty, no callers or tests. | Preference CODE fields and frame/story concrete overwrites. Option meanings beyond this slice need documentation. |
| 18_identify_model.py | Public workflow called by tests. | Reads once, normalizes and joins verified records, and reports remaining sections. |

## Expanded E2K identification

All 18 numbered modules now participate directly or indirectly in the public `identify_model(path)` workflow. The new functions cover the observed record forms listed below. Each scope remains bounded to the fields with evidence. The package initializer continues exporting `identify_model` and `read_e2k`, with no new package-level entry points.

| File | Status and workflow connection | Functions, record forms, and limits | Regression coverage |
|---|---|---|---|
| 01_e2k_reader.py | Extended shared reader | `match_forms` retains rejected records in diagnostics, and `unique_matches` deduplicates or excludes competing definitions. Original metadata reader remains available. Non-ASCII decoding is unverified. | Reader legacy tests and expanded workflow conflicts |
| 02_model_data.py | Extended result and quantity validation | `IdentifiedModel` adds the inventories below and `unparsed_records`. `identify_quantity` links tokens, source units and lines to canonical values through the central units service. `check_references` and `identify_factor` retain independent outcomes. | Expanded positive and partial result tests |
| 03_model_info.py | Existing metadata stage | PROGRAM/version, explicit UNITS, TITLE2, MODELNAME. KGF/M/C were observed. C still has no absolute-temperature conversion. | Existing strict-reader and missing-unit tests |
| 04_stories.py | Existing vertical reference stage | `identify_stories`, `derive_story_levels` use HEIGHT and terminal ELEV, with master story checks. | Existing fixture and frame geometry tests |
| 05_grids.py | New definition stage | `identify_grids` returns Cartesian GRIDSYSTEM bubble size and GRID local X/Y ordinates, keyed by system and line. Transformations and non-Cartesian forms need evidence. | `test_additional_sections.py` values, invalid ordinates and missing system |
| 06_materials.py | New definition stage | `identify_materials` returns declared TYPE, observed E, U and WEIGHTPERVOLUME. Other material continuations are raw; no strength, thermal, or nonlinear interpretation. | Modulus and weight conversions, source trace, invalid E |
| 07_sections.py | Extended definition stage | `identify_sections` adds rectangular concrete D and B and material lookup. `identify_shell_sections` returns slab/deck/wall identities and observed simple thin slab/wall thickness and material references. IPE profiles and deck properties remain identity-only. | Frame and shell geometry/identity separation and missing material |
| 08_diaphragms.py | New assignment stage | `identify_diaphragms` reads RIGID definitions and POINTASSIGN DIAPH, including the observed restraint prefix. Checks point/story/diaphragm names. Area-assigned and semi-rigid syntax remain unverified. | Assignment and missing diaphragm |
| 09_joints.py | Existing point stage | `identify_points` returns plan coordinates. Extra coordinate token stays raw. | Existing extra-field and geometry blocking tests |
| 10_frame_members.py | Extended placement reference status | `identify_frames`, `identify_frame_placements` preserve BEAM 0, COLUMN 1 and LINEASSIGN SECTION behavior, adding explicit target resolution for dependent loads and overwrites. Other codes and joint offsets remain unsupported. | Existing 3D regression plus unresolved-target test |
| 11_area_members.py | New topology and placement stage | `identify_areas`, `identify_area_placements` handle FLOOR count and ordered point IDs and AREAASSIGN SECTION. Keeps trailing tokens, reports geometry unverified, checks area/story/section independently. | Topology, unresolved point, unresolved shell section |
| 12_load_patterns.py | New definition stage | `identify_load_patterns` reads LOADPATTERN TYPE/SELFWEIGHT. Automated SEISMIC continuations remain raw. | Zero multiplier, bad scalar, conflicts |
| 13_load_assignments.py | New assignment stage | `identify_load_assignments` resolves targets and patterns, normalizes UNIFF GRAV on frame/shell, and TRAPF GRAV with FSTART/FEND and relative RDSTART/RDEND. Checks valid relative intervals and retains source direction; other distributions/directions stay raw. | N/m and Pa checks, missing target and units, relative trapezoid |
| 14_analysis_settings.py | New options stage | `identify_analysis_settings` reads ACTIVEDOF and iterative PDELTA METHOD/TOL/LOAD FACTOR. Other methods, mesh and mass source remain raw. | DOFs, tolerance and factor; zero tolerance rejection |
| 15_load_cases.py | New definition and reference stage | `identify_load_cases` preserves TYPE and resolves Linear Static LOADPAT/SF terms. Modal definition identity is retained; eigen parameters and spectrum functions remain raw. | Linear static factor and missing pattern |
| 16_load_combinations.py | New definition and reference stage | `identify_load_combinations` resolves Linear Add LOADCASE/SF terms and diagnoses conflicting names. Nested grammar is unverified, so no recursive combination evaluation or cycle analysis is performed. | Signed factor and missing case |
| 17_design_settings.py | New design declaration stage | `identify_design_settings` reads CODE in six observed preference sections and CONCRETEDATA TYPE on frame/story. Other options and overwrite properties remain raw. | Code and overwrite, missing frame/story target |
| 18_identify_model.py | Extended public orchestration | Reads once and identifies metadata, geometry and named definitions, then joins placements, loads, options, cases, combinations and design settings. Unhandled sections remain accessible in `unparsed_records`. | Expanded public fixture and sample inventory |

### Evidence and unit handling

- The ETABS 22.7.0 export supplies the exact supported record forms. The grid ordinates are local to their declared Cartesian systems. The central registry normalizes lengths to m, elasticity and shell pressure to Pa, distributed line loads to N/m, and weight density to N/m³. It also validates dimensionless factors and relative distances using the registered scalar unit. The units changes add `kgf/m`, `kgf/m²`, `kgf/m³`, `N/m³`, and the force-per-volume dimension. Scale factors reuse the existing standard-gravity value. Compound source labels reflect the raw KGF/M tokens. Unknown force units leave magnitudes unavailable without erasing valid metre-based geometry. [CSI grid data](https://docs.csiamerica.com/help-files/etabs/Menus/Edit/Edit_Stories_and_Grid_Systems/Grid_System_Data_Form.htm) · [CSI material data](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Material_Properties/Material_Property_Data_Form.htm)
- The rectangular D/B fields and simple slab/wall thickness forms match the sample's property records. Section identity, valid dimensional fields, and material lookup are distinct. Floor AREA point lists are retained and no elevation or area is derived from trailing tokens. Joint diaphragm assignments match the observed POINTASSIGN DIAPH records. [CSI frame section data](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Section_Properties/Frame_Sections/Frame_Section_Property_Data_Form.htm) · [CSI wall property data](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Section_Properties/Wall_Section/Wall_Property_Data_Form.htm) · [CSI diaphragms](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Diaphragms.htm)
- CSI documents self-weight multipliers, relative distributed load distances measured from end I, dimensionless pattern case factors, and case contributions to combinations. The independent ETABS text parser corroborates UNIFF, TRAPF and AREALOAD field meanings. The workflow preserves load direction and signed input magnitude without deriving analytical load effects. [CSI load patterns](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Load_Patterns/Load_Patterns.htm) · [CSI distributed frame loads](https://docs.csiamerica.com/help-files/etabs/Menus/Assign/Frame_Loads/Distributed_Load.htm) · [CSI shell load intensities](https://docs.csiamerica.com/manuals/etabs/Analysis%20Reference.pdf#page=229) · [ETABS 22 parser reference](https://github.com/GiorgioBurbanelli89/hekatan-struct-lineal/blob/main/examples/src/shared/e2kParser.ts) · [CSI linear static cases](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Load_Cases/Linear_Static.htm) · [CSI load combinations](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Load_Combinations/Load_Combination_Data_Form.htm)
- Source ACTIVEDOF, iterative PDELTA and CODE fields are exposed as declarations. Parsing does not verify solver execution, design options beyond the supported tokens, or structural compliance. [CSI active DOFs](https://docs.csiamerica.com/help-files/etabs/Menus/Analyze/Set_Analysis_Options/Set_Active_Degrees_of_Freedom.htm) · [CSI P-Delta options](https://docs.csiamerica.com/help-files/etabs/Menus/Define/Preset_P_Delta_Options.htm) · [CSI design preferences](https://docs.csiamerica.com/help-files/etabs/Menus/Design/View_Revise_Preferences.htm)

### Model audit and tests

The six original text files are copies and backups of one building, as listed in the cross-file table above. Every file again provided 7 stories, 24 points, 39 frame connectivity records, 189 complete frame placements (125 beams and 64 columns), and 189 resolved frame section references. Each also provided 1 grid system, 14 grid lines, 19 frame sections, 4 shell sections, 1 diaphragm and 124 point assignments, 11 area connectivity records and 40 resolved area section assignments, 14 load patterns, 245 applied loads (21 trapezoidal), 15 case identities, 128 combinations, and 195 design declarations. The two E2K copies and main text backup have nine materials and 144 unsupported-record diagnostics. The root text backup and two PERIOD backups have eight materials and 142 unsupported-record diagnostics. The omitted material is the tendon A416Gr270. Other diagnostics per file were 11 unverified area geometries, 8 unparsed populated sections, 5 missing section-property interpretations, 1 Celsius conversion limitation and 1 encoding warning. Original file hashes remained unchanged.

No new reference export was found. Prior comparison of seven story elevations with the Access diaphragm Z results matched exactly, with the save relationship unconfirmed. The Access catalog still has no ordered frame connectivity or joint-coordinate tables and retains its prior SHA-256. The synthetic fixtures exercise variable model data but are not independent ETABS models.

- Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 111 passed.
- Targeted `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/model_identification/test_additional_sections.py tests/units/test_registry.py` returned 79 passed.
- Final `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 134 passed.

Next, obtain the matching joint-coordinate and ordered frame-connectivity tables with story and joint IDs, global undeformed XYZ, units, and export precision. For area geometry, obtain same-save area connectivity with ordered joint IDs and elevations. For broader material, section, and load case/property support, obtain same-save definition tables with field units and examples of each form. A distinct building and verified encoding will extend the evidence beyond this sample family.

## User-defined project inputs

The application had no project-input model, Access reader, or engineering-check runner. The workspace provides the E2K identification API, canonical units service, and an empty application inspection module that this milestone uses. The baseline full suite contained 134 passing tests. This stage uses the project's existing immutable data-class convention and introduces no dependency.

| File | Implementation |
|---|---|
| `src/tabar_pro/project_inputs/01_models.py` | Project inputs, explicit field provenance and confirmation, source references, standards, and result selections. `Length` calls the central `normalize` service with kind length. |
| `src/tabar_pro/project_inputs/02_readiness.py` | Caller-defined requirements, source-bound result catalogs, and `ready` or `cannot_evaluate` outcomes with actionable input issues. |
| `src/tabar_pro/project_inputs/__init__.py` | Public exports for the project data and readiness types. |
| `src/tabar_pro/application/inspect_model.py` | `inspect_project_model` explicitly invokes the existing `identify_model` API, retains E2K diagnostics and source data, and compares user geometry with independent E2K descriptors. |
| `src/tabar_pro/model_identification/02_model_data.py` and `18_identify_model.py` | Expose the parser's existing canonical story levels in original top-to-bottom order on the public model result. |
| `tests/project_inputs/test_project_inputs.py` | Project input validation, readiness, source pairing, explicit E2K inspection, discrepancy and source immutability tests. |

A nonempty project name is required for creation. Block, description, identifier, province/city and any coordinates, occupancy, importance, soil and its basis, lateral systems, geometry, offsets to boundaries or neighboring buildings, reference editions, case/combo selections, and file references are optional at project creation. A location, when supplied, requires both province and city. Geographic coordinates require a named datum. Two lateral systems may be entered with distinct direction labels. Conditional readiness checks use `CheckRequirements` to require specific fields, selected editions, result names and optional components, available source data, or independently verified file pairing. Distances allow explicit zero. Heights and story counts must be positive when supplied. Sourced values carry user, E2K, Access, derived, suggested, or unknown origin, an optional explanation, and a separate confirmation flag. Proposed editions are exposed for selection and carry no confirmation. Part 9 and ABA keep separate keys. No importance, hazard, site class, or structural coefficient is inferred.

The input package can be imported and used without importing or running the E2K parser. File paths are validated for their expected extensions during input creation. Explicit inspection opens the E2K and propagates file access errors. The adapter derives height as highest identified level minus explicit base, and counts identified levels above the base, from the complete canonical story chain already returned by the parser. These are descriptive values. The sample returns 21.1m and six levels above base, independent of user-confirmed quantities. No user input is overwritten. Disagreements are retained as field issues, and block only checks that require those fields. Heights compare exactly by default. A caller can supply a nonnegative metre tolerance to reflect export precision. An incomplete chain leaves the model descriptors unavailable.

`SourceFiles.user_same_save` retains the user statement independently of unknown, supported, verified, or mismatch evidence. `PairEvidence` requires a reference and binds the outcome to both selected paths. Refresh the evidence and catalogs when either file's contents are replaced. E2K catalogs contain actual declared case/combination identities. Access has a public `ResultCatalog` boundary for an external reader, with path, source kind, and separate case and combination names. This stage does not open Access files. Tests pass synthetic catalogs to exercise that boundary only. Access-dependent checks relating both files require independently verified pairing. A supported metadata match or user statement alone cannot satisfy that requirement. The future reader needs to supply source-bound measured results as well as check-specific result data. Readiness reports whether the declared prerequisites are present. The future engineering evaluator is responsible for calculation and pass/fail decisions.

Verification:

- Baseline `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 134 passed.
- Targeted `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/project_inputs` returned 19 passed.
- Full suite `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 153 passed.
- `sha256sum E2K_Sample_File.e2k '00_ETABS/Main/E2k/Output.accdb'` matched the prior hashes documented above.

Next, add a real Access reader against a same-save ETABS export with verified identity, units and result tables. Confirm each applicable reference edition and define check-specific input, geometry and result requirements before adding engineering calculations.

## Numbered package layout and installation

```text
src/tabar_pro/
├── __init__.py
├── 01_units/
├── 02_project_inputs/
├── 03_model_identification/
├── 04_access_results/
├── 06_standard_2800/
├── 05_loading_code/
├── 07_concrete_code/
├── 08_steel_code/
├── application/
├── interfaces/
└── reporting/
```

Moved `units`, `project_inputs`, and `model_identification` into the first three numbered directories. Their existing source files, internal numbered modules, public names, and callers were preserved. The `application`, `interfaces`, and `reporting` packages retain their existing locations. The five added packages contain boundary documentation for Access ingestion and Standard 2800, loading, concrete, and steel checks. Concrete support will use the explicitly selected INBR Part 9 or ABA reference and edition. Applicable checks will require a reference and edition and use the established cannot-evaluate outcome when required evidence is missing, unsupported, or conflicting.

`pyproject.toml` declares a setuptools package-directory mapping. The source archive contains the original numbered directories. The installed wheel contains one copy of each package under its regular name, such as `tabar_pro.units`, `tabar_pro.project_inputs`, or `tabar_pro.model_identification`. Python and IDE tooling use those installed names. The distribution version `0.0.0` is development packaging metadata. [Setuptools package directory mapping](https://setuptools.pypa.io/en/latest/userguide/package_discovery.html)

From the workspace root, activate the intended development interpreter, clear any previous `PYTHONPATH=src` setting, and install the checkout in strict editable mode.

```sh
python -m pip install -e . --config-settings editable_mode=strict
python -m pytest -q
```

Select that interpreter in the IDE. The strict editable install exposes the conventional package tree through a plain path entry. The Pyright execution environment in `pyproject.toml` uses the selected interpreter's install tree and keeps the raw `src` directory out of extra search paths. Reinstall the editable checkout after adding, moving, or renaming Python modules. Keep the build link tree available while the editable install is active. On a filesystem that cannot create the required file links, use a regular wheel install. [Setuptools editable installs](https://setuptools.pypa.io/en/latest/userguide/development_mode.html#strict-editable-installs) · [Pyright execution environments](https://github.com/microsoft/pyright/blob/main/docs/configuration.md#execution-environment-options)

### Verification

The checkout is outside a Git repository. The prior source-only baseline and post-change verification were run on Python 3.12.3. A disposable directory held both the build copy and the test virtual environment. The wheel was rebuilt from the generated source distribution. Archive inspection confirmed eight numbered package paths in the source archive and twelve canonical package initializers in the wheel. `tests/test_package_layout.py` checks that numeric aliases are absent, registry exception and model class identities are shared, and the E2K fixture works through the installed public workflow.

Commands used below refer to `tabar_verify_root=/tmp/tabar-layout.uz829MK4` and `tabar_test_python="$tabar_verify_root/venv/bin/python"`.

| Check | Command | Result |
|---|---|---|
| Before the move | `PYTHONPATH=src /home/mostafa-akhavat/python-env/bin/python -m pytest -q` | 153 passed |
| Build archive and wheel | `env -u PYTHONPATH /home/mostafa-akhavat/python-env/bin/python -m build --no-isolation --outdir "$tabar_verify_root/final-dist" "$tabar_verify_root/final-checkout"` | Both built |
| Install wheel | `env -u PYTHONPATH "$tabar_test_python" -m pip --disable-pip-version-check install --no-deps "$tabar_verify_root/final-dist/tabar_pro-0.0.0-py3-none-any.whl"` | Installed |
| Wheel test collection | `env -u PYTHONPATH "$tabar_test_python" -m pytest --collect-only -q` | 162 collected |
| Wheel integration tests | `env -u PYTHONPATH "$tabar_test_python" -m pytest -q tests/test_package_layout.py tests/model_identification tests/project_inputs` | 92 passed |
| Wheel suite | `env -u PYTHONPATH "$tabar_test_python" -m pytest -q` | 162 passed |
| Install strict editable | `env -u PYTHONPATH "$tabar_test_python" -m pip --disable-pip-version-check install --no-build-isolation --no-deps --config-settings editable_mode=strict -e "$tabar_verify_root/final-checkout"` | Installed |
| Editable suite | `env -u PYTHONPATH "$tabar_test_python" -m pytest -q` | 162 passed |
| Static import smoke test from the build checkout | `env -u PYTHONPATH npx --yes --package=pyright@1.1.414 pyright --project pyproject.toml --pythonpath "$tabar_test_python" ide_imports.py` | 0 errors, 0 warnings |

The E2K and Access source hashes still match the recorded values. Next, implement Access ingestion in the documented package boundary using a same-save ETABS table export, then connect the verified result catalog to the existing project readiness interface.

## UI/UX design reference

The future Persian engineering review interface, result traceability, revision comparison, reporting vision, and proposed first UI sequence are documented in [TaBar Pro UI vision](docs/ui/TA_BAR_PRO_UI_VISION.md). The document distinguishes the existing backend from future interface, Access, checking, revision, and report capabilities.

## First desktop workspace checkpoint

Added the PySide6 desktop shell in src/tabar_pro/interfaces/gui/main.py and the application adapter in src/tabar_pro/application/gui_viewmodel.py. The tabar-pro entry point and optional gui dependency are declared in pyproject.toml. Install with python -m pip install -e '.[gui]' --config-settings editable_mode=strict, then run tabar-pro.

The shell opens and reloads E2K files through inspect_project_model, shows story, frame and section tables, source details, readiness issues, diagnostics and CSV export. Access, checks, revisions and reports show pending states. The workspace displays SI values only and does not claim independent verification.

Remaining UI work includes project information entry, filtering, summary cards, complete endpoint source trace, richer diagnostic navigation, Persian localization of backend messages, and a model viewer. Full GUI interaction and visual layout were not tested on a physical display.

- /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/application/test_gui_viewmodel.py — 1 passed.
- /home/mostafa-akhavat/python-env/bin/python -m pytest -q — 163 passed.
- QT_QPA_PLATFORM=offscreen with MainWindow.load_file on the existing fixture — 3 story rows, 3 member rows, 2 section rows and 3 diagnostics.

## Capability architecture review

The repository assessment, proposed contracts, evidence gaps, story-drift workflow and prioritized sequence are in [TaBar Pro capability roadmap](docs/architecture/TABAR_PRO_CAPABILITY_ROADMAP.md). Access ingestion, persistent revisions, independent checks, issue tracking and report exports remain unimplemented.

## Product roadmap review · 7 December 2026

The [product roadmap](docs/architecture/TABAR_PRO_PRODUCT_ROADMAP.md) records the full one-page marketing brief review, the two external PDF locations and fingerprints, and the five milestones assessed against commit `e9a6d0e`. Start with a source-linked E2K review summary. The revision demo needs two controlled saves with a documented section and load change. Each milestone lists its existing code, next action, acceptance criteria and evidence gaps.

## Quick E2K Review

- `src/tabar_pro/application/gui_viewmodel.py` adds `ReviewSummary` to the workspace. It adapts the existing `inspect_project_model` → `identify_model` result. Counts cover supported story records, plan points, frame connectivity records and story-specific placements, including a separate count of unresolved frame/story targets. Available joint geometry and resolved section references are counted independently. Model name, title, program, version and original unit tokens are shown when the backend makes them available.
- `src/tabar_pro/interfaces/gui/main.py` opens the Persian Quick Review tab after a successful load. The summary groups source diagnostics and the dock preserves individual codes, section, record, line and any retained source values or text. Select a finding to inspect its evidence. Exact section and line matches can open the existing story, member or section row. Other findings display the details supplied by the backend. A dash denotes unavailable information. Zero remains a numeric value. The project readiness rail remains separate from the file summary and its counts.
- `tests/application/test_gui_viewmodel.py` covers sample inventory, independent placement counts, zero and unavailable values, grouping and source trace. `tests/application/test_desktop_review.py` covers the offscreen summary, finding activation, reload and existing CSV behavior.

The bundled ETABS 22.7.0 sample declares `KGF M C` and identifies 7 story records including the base, 24 plan points, 39 frame connectivity records and 189 placements. All 189 have available joint geometry and resolved section references. The review reports 172 source diagnostics, comprising 154 unsupported records or sections and 18 identification limitations. Totals count diagnostic entries. One entry can cover a populated unsupported section.

The review covers the existing parser's supported records. Some findings have no retained source snippet or identifiable table row. The summary displays the selected path in the workspace and leaves the roadmap's content-bound fingerprint for future work. Export encoding and Celsius conversion remain limited by the backend. Desktop interaction was exercised offscreen. Engineering checks, Access ingestion and revision persistence remain pending.

Validation in the installed development environment:

- Baseline `env -u PYTHONPATH QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 176 passed.
- Targeted `env -u PYTHONPATH QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/application tests/model_identification` initially returned 74 passed and 1 failed because the new regression altered two references through their shared section name. After changing only the intended assignment, it returned 75 passed.
- Final `env -u PYTHONPATH QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 179 passed.
- `env -u PYTHONPATH /home/mostafa-akhavat/python-env/bin/python -c 'from tabar_pro.application.gui_viewmodel import load_workspace; print(load_workspace("E2K_Sample_File.e2k").summary)'` reported the counts above.
- `sha256sum E2K_Sample_File.e2k` returned `6aa334953140823de296039db4e1a779a2af5b313eb06e986ee01e7220995de4` before and after the review.

## Quick E2K Review diagnostic audit and source fingerprints

The [sample diagnostic audit](docs/architecture/TABAR_PRO_E2K_DIAGNOSTIC_AUDIT.md) records source sections, forms, counts, representative lines, engineering impact and the evidence needed for support. Current results reproduce 172 diagnostics. The 154 unsupported notices comprise 146 individual records and 8 whole-section notices covering 49 source records. The 18 limitations comprise 11 unverified area geometries, 5 identity-only section definitions, 1 Celsius conversion limitation and 1 encoding warning. The sample retains 7 stories, 24 plan points, 39 frame records and 189 placements. All 189 have joint geometry and resolved section references within the supported slice.

- `src/tabar_pro/03_model_identification/01_e2k_reader.py` captures raw bytes once for structured identification and computes SHA-256 before decoding. It preserves the reader's Latin-1 and newline handling.
- `src/tabar_pro/03_model_identification/02_model_data.py` and `18_identify_model.py` retain the byte digest on the model and attach the captured source line to diagnostics that carry a line number. A raw offending token and its containing line are available independently.
- `src/tabar_pro/application/gui_viewmodel.py` and `src/tabar_pro/interfaces/gui/main.py` display the digest and expose full diagnostic source lines even when the current inventory has no matching row. Navigation still uses exact section and line matches. File-level findings may lack a specific source location.
- `tests/model_identification/test_identify_model.py` verifies the digest stays bound to the original snapshot when the source path changes after the read, and that LF and CRLF bytes yield different fingerprints with equivalent parsed records. `tests/application/test_desktop_review.py` covers fingerprint display and source-line fallback when there is no point table.

SHA-256 identifies the captured bytes and can confirm a subsequent byte-for-byte match. Its input includes line endings and encoding. E2K and Access fingerprints identify their respective files. Same-save or same-run correspondence still needs controlled export provenance and independent corroboration. Access ingestion, model registration, revision persistence and engineering checks remain outside this implementation.

Validation in the installed development interpreter:

- Baseline `env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 179 passed.
- Targeted `env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/application tests/model_identification` returned 76 passed.
- Final `env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q` returned 180 passed.
- `env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 /home/mostafa-akhavat/python-env/bin/python -c 'from collections import Counter; from tabar_pro.model_identification import identify_model; from tabar_pro.application.gui_viewmodel import load_workspace; p="E2K_Sample_File.e2k"; m=identify_model(p); print(Counter(d.code for d in m.diagnostics)); print(load_workspace(p).summary)'` confirmed the count, inventory and digest above.
- `sha256sum E2K_Sample_File.e2k` returned `6aa334953140823de296039db4e1a779a2af5b313eb06e986ee01e7220995de4` before and after the audit, matching the digest in Quick Review.

Next, validate a controlled E2K revision pair with one section-assignment change and one applied-load change. Acquire a corresponding same-save E2K and Access result export for the planned story-drift workflow. The existing pairing, encoding, geometry and provision gaps are documented in the audit.

## Engineering reference table infrastructure

- Added `src/tabar_pro/09_reference_tables/__init__.py` and `01_table_loader.py`, exposed through `tabar_pro.reference_tables`. Call `load_table(domain, reference, edition, table)` for a packaged table and `ReferenceTable.lookup(*key)` for exact lookup. The loader validates identity, metadata, typed headers and cells, required values, unique keys and units. It retains source precision, canonical SI, source row and verification provenance. Table or edition errors identify the requested resource.
- `pyproject.toml` maps the numbered package to its ordinary import name and includes CSV and companion metadata from each owning package. The four code domains keep their own tables. The shared route uses `09_reference_tables/data`. Concrete paths keep INBR Part 9 and ABA independent.
- Added `tests/reference_tables/test_reference_tables.py` and the two synthetic files under `tests/reference_tables/fixtures/data/synthetic/1/`. The example distinguishes zero and missing values and normalizes the exact source token `3600.0000000000000` mm to `3.6` m using the central units package. No suitable authoritative table was available in the repository. Production archives contain no synthetic table.
- The [developer contract](docs/architecture/TABAR_PRO_REFERENCE_TABLES.md) specifies the metadata fields, resource layout, authoring workflow and validation rules. The first real table requires an authoritative document and edition, verified clause/table and source locator, confirmed units and applicability, reviewed transcription, and independently checked reference entries. Engineering rules and any interpolation implementation remain pending.

Validation used Python 3.12 and the existing test environment. The work directory was `/tmp/tabar-reference.ZTiVzhim`. The `checkout` and `resource-checkout` directories were disposable copies of `src` and `pyproject.toml`. Only the latter contained fixture pairs staged under all five owners, with each metadata domain adjusted for its resource path.

```sh
verify_root=/tmp/tabar-reference.ZTiVzhim
env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q

env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 /home/mostafa-akhavat/python-env/bin/python -m build --no-isolation --outdir "$verify_root/final-dist" "$verify_root/checkout"
env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 /home/mostafa-akhavat/python-env/bin/python -m pip install --no-index --no-deps --target "$verify_root/final-installed" "$verify_root/final-dist/tabar_pro-0.0.0-py3-none-any.whl"
PYTHONPATH="$verify_root/final-installed" PYTHONDONTWRITEBYTECODE=1 QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q tests/reference_tables tests/test_package_layout.py
PYTHONPATH="$verify_root/final-installed" PYTHONDONTWRITEBYTECODE=1 QT_QPA_PLATFORM=offscreen /home/mostafa-akhavat/python-env/bin/python -m pytest -q

env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 /home/mostafa-akhavat/python-env/bin/python -m build --no-isolation --outdir "$verify_root/final-resource-dist" "$verify_root/resource-checkout"
env -u PYTHONPATH PYTHONDONTWRITEBYTECODE=1 /home/mostafa-akhavat/python-env/bin/python -m pip install --no-index --no-deps --target "$verify_root/final-resource-installed" "$verify_root/final-resource-dist/tabar_pro-0.0.0-py3-none-any.whl"
PYTHONPATH="$verify_root/final-resource-installed" PYTHONDONTWRITEBYTECODE=1 /home/mostafa-akhavat/python-env/bin/python -c 'from pathlib import Path; import tabar_pro.reference_tables as rt; assert "final-resource-installed" in Path(rt.__file__).parts; domains = ("standard_2800", "loading_code", "concrete_code", "steel_code", "shared"); assert all(rt.load_table(d, "synthetic", "1", "dimensions").lookup("nominal", 1).values["offset"].canonical_value == 3.6 for d in domains); print("Packaged resources verified for all five domains")'
```

The baseline passed 180 tests. The first installed smoke run exposed a missing JSON import. After correction and rebuilding, the targeted suite passed 28 tests and the full suite passed 199. Both build commands produced a source archive and a wheel. The installed resource check loaded data from all five owners without an override path. Archive inspection counted ten synthetic resource files in each fixture archive and zero in the production archives. Setuptools emitted package-discovery warnings for the nested data directories in the temporary fixture build, but the configured resources were present and loadable from the resulting wheel. `git diff --check` passed.

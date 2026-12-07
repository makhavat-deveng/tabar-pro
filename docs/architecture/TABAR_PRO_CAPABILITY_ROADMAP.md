# TaBar Pro capability review and roadmap

## Decision and scope

Build the next capabilities in three increments. First establish content-bound project, revision, source and analysis-run identity. Next add a read-only, evidence-backed Access result slice and source matching. Then introduce a traceable check outcome contract and implement one verified story-drift review when applicable provisions and data are available. Produce model-quality findings throughout these increments.

This is an architecture proposal. There is no persistent project or revision library, production Access reader, engineering check engine, revision comparator, issue workflow, or report generator. Parsing and input readiness are separate from engineering compliance.

## Repository evidence

Paths below refer to the source tree. Installed canonical imports are mapped in pyproject.toml.

| Capability | Actual implementation and evidence | Status |
|---|---|---|
| Units | src/tabar_pro/01_units/03_conversion.py normalize and convert, 02_registry.py get_unit, tests/units | Implemented for registered multiplicative units. Celsius absolute conversion is unavailable. |
| Project inputs | 02_project_inputs/01_models.py ProjectInputs, SourcedValue, Length, StandardSelection, SourceFiles, PairEvidence; tests/project_inputs/test_project_inputs.py | In-memory inputs and separate user confirmation and pairing evidence. PairEvidence binds paths, so replacing a file at the same path can stale the evidence. |
| Check prerequisites | 02_project_inputs/02_readiness.py CheckRequirements, InputIssue, ResultCatalog, assess_readiness, CheckReadiness; application/inspect_model.py ProjectInspection.assess | Declared-input readiness exists. Ready indicates declared prerequisites are present. It is not an applicability determination or engineering outcome. ResultCatalog stores names rather than analysis result rows. |
| E2K identification | 03_model_identification/01_e2k_reader.py read_source, scan_sections and match_forms; 18_identify_model.py identify_model; 02_model_data.py IdentifiedModel, SourceLine and Diagnostic | Partial in-memory parser. Diagnostics carry section, line and optional record/field/token. The enclosing model identifies its source. The actual export encoding is unverified. |
| Geometry and model records | 03_model_identification/04_stories.py derive_story_levels, 09_joints.py identify_points, 10_frame_members.py identify_frame_placements; 02_model_data.py FrameEndpoint, FrameGeometry and FramePlacement | Observed two-coordinate points and BEAM 0/COLUMN 1 forms. Area elevation tokens, other connectivity forms and joint-offset transformations remain unsupported. A resolved section identity does not establish complete engineering properties. |
| Additional E2K sections | 03_model_identification/05_grids.py through 17_design_settings.py; tests/model_identification/test_additional_sections.py | Partial grids, materials, sections, diaphragms, area references, loads, cases, combinations and settings. Uninterpreted records and diagnostics remain accessible. |
| Access | 04_access_results/__init__.py and 02_project_inputs/02_readiness.py ResultCatalog | Boundary only. No application Access reader or verified source/run/result identity. |
| Engineering checks | 05_loading_code/__init__.py, 06_standard_2800/__init__.py, 07_concrete_code/__init__.py, 08_steel_code/__init__.py | Package boundaries only. No shared check result or implemented engineering checks. StandardSelection keeps Part 9 and ABA separate. |
| Desktop interface | application/gui_viewmodel.py load_workspace and Workspace, interfaces/gui/main.py MainWindow, tests/application/test_gui_viewmodel.py | Early desktop slice for E2K tables and diagnostics. No model viewer, project form, Access import or completed check workspace. The UI vision's implementation-status paragraph predates this shell. |
| Revision and reporting | reporting/model_inventory.py and interfaces/cli.py are empty; docs/ui/TA_BAR_PRO_UI_VISION.md describes future UX | Planned only. No archive, revision comparator, persistence, issue registry or report generator. |

The latest recorded run in HANDOFF.md reports 163 tests passed, including the headless ViewModel test. Tests were not rerun for this documentation-only review. The workspace is not a Git repository, so Git working-tree status is unavailable.

## Fixtures and verification

- E2K_Sample_File.e2k and 00_ETABS/Main/E2k/E2K_Sample_File.e2k are identical. Four .$et files in 00_ETABS are backups of the same seven-story model family. All declare ETABS 22.7.0 and KGF/M/C. The parser reports 7 stories, 24 points, 39 connectivity records and 189 story-specific placements for this model.
- tests/model_identification/fixtures/frame_placements.e2k, identification.e2k and minimal.e2k are sanitized or synthetic regression inputs. They do not independently validate ETABS geometry or engineering outcomes.
- 00_ETABS/Main/E2k/Output.accdb contains ETABS 22.7.0 metadata and response tables including Story Drifts and Diaphragm Center Of Mass Displacements. Matching joint-coordinate and ordered frame-connectivity tables are absent. The relationship to the E2K save is unproven. The handoff records a seven-story elevation consistency comparison, not same-save or frame-endpoint verification.
- A second independently validated building, matched same-save E2K/Access pair and independently verified story-drift design calculation are unavailable.

## Proposed capabilities

### A. Model quality review — P1

**User value** is an actionable review of broken references, missing inputs, unsupported records, source mismatches and actual analysis warnings.

**Current basis** is Diagnostic with optional source context, IdentifiedModel with unparsed records, InputIssue and CheckReadiness. The GUI maps a subset of diagnostics to rows. These structures have no persistent finding identity.

**Smallest contract** is a finding with category, severity, message, dataset fingerprint, optional revision and object reference, and E2K section/line or Access table/row locator. Preserve a source diagnostic when no object resolves, and record unavailable locations explicitly. Distinguish quality findings, check readiness and engineering outcomes. Show analysis warnings only from a documented source actually read.

**Fixtures and acceptance**. Existing E2K fixtures cover broken references and unsupported records. Matching Access warning tables are missing. A test must report an unresolved frame endpoint with frame label, story, source fingerprint and location while an unrelated valid frame remains usable. Missing identity remains explicit.

**Risk and timing**. Labels may collide across sections and stories. Design typed object/source locators and fingerprints now. Severity taxonomy and triage UI can follow the first importer.

### B. Traceable independent engineering checks — P1

**User value** is a reproducible explanation of each result.

**Current basis** is StandardSelection, CheckRequirements and assess_readiness. Numbered code domains have package boundaries only.

**Smallest contract** comprises check identity and implementation version; selected standard, edition and verified clause; scope and object; required inputs and evidence; source and canonical units; method, assumptions and intermediate values; governing result and case/combination; and final outcome. Store applicability separately as applicable, not applicable or unknown. Store execution separately as not run, completed, blocked or error. Completed applicable checks may return pass or fail. Missing, conflicting, unsupported or unverified required inputs yield cannot evaluate with a reason. Not applicable is an applicability state and is never a pass. Imported ETABS design results retain their own source identity and may be cited as evidence; a TaBar check has its own independent execution identity.

**Fixtures and acceptance**. Existing tests support readiness and unit validation. A same-save Access fixture, verified edition-specific provision and independent numerical examples are missing. Contract tests must trace a completed result to evidence and ensure missing units, ambiguous inputs and conflicting sources cannot produce pass or fail. Applicability, execution and outcome are tested separately.

**Risk and timing**. Generic machinery must not invent formulas or erase uncertainty. Define evidence and result identities now. Domain calculations require verified provisions and reference tests.

### C. Source and result identity — P1

**User value** is confidence that values, model revisions and analysis runs belong together.

**Current basis** is SourceFiles, PairEvidence, ResultCatalog and the in-memory E2K model. There are no persistent project UUIDs, revisions, fingerprints, imported Access rows or analysis-run identities.

**Smallest contract** assigns stable project and model UUIDs, a unique local display number at registration, and a separate revision UUID. Names and file paths are mutable display or locator information. Each revision references immutable managed bytes for each file, SHA-256, import timestamp, parser version and diagnostics. Preserve user same-save assertion, metadata support, independent verification, mismatch and unknown separately. Bind any verification to both fingerprints and comparison method. Keep a source-native run ID when available; otherwise mark run identity unknown.

A result observation must preserve source dataset/table/row, revision and known run, native object IDs and verified object reference, case or combination, step, station, coordinate basis and axes, sign convention, source and canonical units, numeric precision and explicit unavailable metadata. Simultaneous force components share one observation identity. Envelope type and provenance remain attached; an envelope must not be represented as a simultaneous force vector.

**Fixtures and acceptance**. Same-save E2K, Program Control, ordered I/J frame and joint coordinate tables, identifier mappings, run/case/step metadata and result records are missing. Replacing bytes at the same path must invalidate earlier pairing evidence. Distinct steps and stations remain distinct, and simultaneous components remain grouped. Validate conversion against independent reference values and preserve source bytes.

**Risk and timing**. SQLite and filesystem publication need a crash, retry and concurrency recovery protocol. Set identity and immutability rules now. The user previously requested approval before introducing persistence. Schema variants and absent run IDs remain explicit.

### D. Revision comparison and issue follow-up — P2 after identity

**User value** is a defensible comparison and continuity of review decisions.

**Current basis** is the UI vision and native labels in partial E2K records. There is no archive or comparator.

**Smallest contract** archives unchanged source bytes by revision. Compare supported, successfully identified objects, properties, assignments and results with added, removed, changed, unchanged or unresolved states and both source references. Match exact verified native IDs within scope first. Preserve original IDs. Do not silently equate renamed objects by label or geometry. Represent candidate correspondences and evidence, reviewer decisions, and one-to-many or many-to-one model-object/analysis-element mappings. Unsupported fields make comparisons unknown.

Maintain immutable historical check executions and dependency references. A relevant change in source fingerprint, project input, edition, mapping or result marks dependent executions for reevaluation without overwriting their history. An issue record needs an issue ID, originating finding, revision/object references, status, reviewer, review time, rationale, closure reason and evidence. A rename or split requires reviewed correspondence before automatically following an issue.

**Fixtures and acceptance**. Controlled revisions with rename, deletion, section or load change, object/element mappings and corresponding exports are unavailable. A synthetic regression must show a section change invalidates a dependent check, leaves unrelated checks current, preserves historical output and flags ambiguous rename candidates. Failed archive publication must preserve prior revisions and leave no complete catalog row pointing at missing bytes.

**Risk and timing**. Native IDs can be reused or regenerated. Incomplete dependency declarations can miss stale results. Design conservative matching and dependency keys now; advanced similarity and review UI can wait.

### E. Specialist handoff and reporting — P3 after identity

**User value** is an auditable transfer of geometry and forces to future base-plate, connection and foundation tools, and traceable reports.

**Current basis** is an empty reporting/model_inventory.py and a CSV export of visible GUI table cells in interfaces/gui/main.py MainWindow.export_csv. The latter is not a specialist transfer contract.

**Smallest contract** is a versioned export manifest with schema version, producer and version, project/revision and source fingerprints, known analysis run, target object and original IDs, object-to-element mapping and status, reference origin, global/local axes and transforms, geometry, canonical SI and original units, case/combination, step and station, sign convention, simultaneous force/moment components and shared observation ID, code/edition where applicable, evidence and limitations. Label envelopes and preserve their provenance. Missing axes, sign, units, case, station or mapping blocks a claim of complete transfer.

**Fixtures and acceptance**. Independently verified ETABS tables and recipient tool import examples are unavailable. A synthetic schema test must preserve component grouping through serialization and mark missing axis/sign or envelope provenance incomplete. Excel and report outputs should carry the same evidence IDs and unresolved warnings. BIM exchange requires a verified coordinate/object mapping and agreed target schema.

**Risk and timing**. Axis and sign errors can reverse an engineering action. Define the versioned contract after source/result identity. Specific Excel, Word, BIM and external-tool integrations can wait.

## First usable workflow — story drift review

1. Explicitly register a project, model and revision. Archive E2K and Access bytes with fingerprints. Show the user same-save statement separately from metadata and independent verification. Current fixtures leave correspondence unknown.
2. Identify supported E2K stories and diagnostics. A future read-only Access adapter reads a documented Story Drifts table and retains raw rows, units, direction, output case, step and relevant location. The available Access file contains a Story Drifts table, but its same-save relationship and usable result contract need verification.
3. Match each result to a story by explicit source identifiers and retain missing or ambiguous rows. Normalize only when the source quantity and units are established. Display evidence and unavailable fields.
4. The user selects the standard and edition, case or combination, and direction. Assess applicability and readiness independently. Missing pairing, data or verified provisions yields cannot evaluate with a reason. Pass or fail requires an applicable verified calculation and independent numerical reference.
5. Register a second revision with a changed story input or drift data. Preserve archives and historical executions. Show supported changes and uncertain matches, then mark dependent checks for reevaluation. Preserve issue review history.

**Acceptance** requires a same-save controlled model and table fixture reconciling all story rows, reporting unmatched rows, and verifying normalized results. A confirmed provision and independent calculation must validate pass/fail. A controlled second revision must change a dependency and mark its previous execution stale. Until then the available workflow is identification, diagnostics and explicit cannot-evaluate reporting.

## Immediate implementation sequence

1. Specify and test project/revision/source identity, fingerprints, pairing evidence and import recovery. Likely files are 02_project_inputs/01_models.py, 02_readiness.py, application/inspect_model.py, a narrowly scoped catalog package and integration tests. Approval is required before adding the new persistence layer under the user's earlier instruction.
2. Define source-bound Access result records and a read-only adapter in 04_access_results/ from real tables and same-save fixtures. Integrate through application/inspect_model.py and ResultCatalog. Test unknown, mismatch and ambiguous joins. Frame endpoint and analysis-run evidence are missing.
3. Define quality findings and a check execution contract at the application/domain boundary, reusing Diagnostic, InputIssue, CheckRequirements and StandardSelection where their semantics fit. Keep calculation implementations in their numbered code domains. Verify traceability, applicability, cannot-evaluate and stale dependencies before implementing a rule. Story-drift pass/fail is blocked by a confirmed edition, verified provision and independent numerical example.

## Open constraints

- The GUI should display source quality, prerequisite readiness, imported ETABS design results and independent check outcomes as distinct concepts. The UI vision needs a later status refresh to acknowledge the current prototype.
- Until content binding exists, replacing bytes at a path requires manually refreshing pairing evidence and catalogs.
- Actual ETABS export encoding is unverified. Do not automatically match non-ASCII IDs until it is established.
- Celsius-to-kelvin conversion is unsupported. Preserve raw temperatures and explicit unavailability.
- This review implements no database, history, Access reader, engineering check, report generator or specialist export.

# Quick E2K Review diagnostic audit

The input for this audit is [E2K_Sample_File.e2k](../../E2K_Sample_File.e2k), an ETABS 22.7.0 export declaring KGF, M and C. Counts come from the current `tabar_pro.model_identification.identify_model(path)` result and were checked against the desktop adapter. Line numbers refer to the original export. Examples below are source excerpts with spacing condensed. The identification scope and previous fixture work are recorded in [HANDOFF.md](../../HANDOFF.md).

## Reconciled count

| Review category | Diagnostic code | Entries | Meaning in this sample |
|---|---|---:|---|
| Unsupported | `unsupported_record` | 146 | Individual records in otherwise handled sections |
| Unsupported | `unsupported` | 8 | One per populated unsupported section, covering 49 records |
| Limitation | `unverified_geometry` | 11 | Identified floor topology with uninterpreted endpoint-level tokens |
| Limitation | `unavailable_properties` | 5 | Three IPE frame definitions and two deck definitions with identity-only support |
| Limitation | `unsupported_conversion` | 1 | Celsius declaration retained and absolute-temperature conversion unavailable |
| Limitation | `unverified_encoding` | 1 | High bytes present and export code page unverified |
| **Total** | | **172** | **154 unsupported and 18 limitations** |

The sample produced zero source diagnostics in the missing, unresolved reference, conflict, invalid, duplicate and other groups. Those groups describe the supported parsing scope. They do not establish completeness of the ETABS model. Project input readiness has its own display. The current inventory is 7 stories including base, 24 plan points, 39 frame connectivity records and 189 story-specific placements. All 189 have joint geometry and resolved section references. Those counts establish neither complete section properties nor engineering compliance.

## Entire unsupported sections

Each section below accounts for one of the eight section-level notices. Counts in parentheses are source records.

| Section | Forms, counts and representative source lines | Effect and required evidence |
|---|---|---|
| REBAR DEFINITIONS | `REBARDEFINITION … AREA 0.000113 DIA 0.012` (9, starts line 86). Label contains high bytes. | Reinforcement sizes and identity are required for affected concrete checks. Obtain same-save rebar sizes, explicit units and confirmed label decoding. |
| CONCRETE SECTIONS | `CONCRETESECTION "B30" … TYPE "Beam" COVERTOP 0.07` (9 beams, line 121). `CONCRETESECTION "C5060-04" … TYPE "Column" PATTERN "R-3-4"` (7 columns, line 123). | Reinforcement, cover and design mode can change without a frame section name changing. Obtain matching beam and column reinforcement tables, bar mappings and field definitions. |
| TENDON SECTIONS | `TENDONSECTION "Tendon1" … STRANDAREA 9.870948E-05` (1, line 139). | Outside the first section/load revision slice. Required for tendon property comparison or applicable prestressing checks. Obtain tendon properties and assignments with units and controlled examples. |
| LINK PROPERTIES | `LINKPROP "NLPR1" TYPE "DAMPER - EXPONENTIAL"` (1, line 152) and `LINKPROP "NLPR1" DOF "U1"` (1, line 153). | Analysis behavior if assigned. Treat as outside the initial review slice until link definitions, DOF settings and object assignments are available together. |
| PANEL ZONE PROPERTIES | `PANELZONE "PZone1" PZENDOFFSETSRIGID "Yes" …` (1, line 156) and `PANELZONE "PZone1" PZDOUBLER 0` (1, line 157). | Joint modeling and design if assigned. Obtain matching property/assignment tables and a controlled joint example with units. |
| PIER/SPANDREL NAMES | `PIERNAME "P1"` (1, line 160) and `SPANDRELNAME "S1"` (1, line 161). | Wall/result identity requires object assignments and matching results. Names alone cannot establish wall membership. Defer to wall review. |
| MASS SOURCE | `MASSSOURCE "MsSrc1" … INCLUDELOADS "Yes"` (1, line 887) and `MASSSOURCELOAD "MsSrc1" "DL" 1` (6, lines 888–893). | Critical for seismic mass and modal review. Obtain same-save mass source options, active source per analysis case, constituent loads/multipliers and assembled story masses. A definition alone does not establish participating mass. |
| FUNCTIONS | `FUNCTION "SOIL3" FUNCTYPE "SPECTRUM" DAMPRATIO 0.05 …` (2, line 896) and `FUNCTION "SOIL3" TIMEVAL "0 1 …"` (8, line 897). | Spectrum input comparison only. Obtain paired function tables, definitions and units for both axes, case assignments, scaling and direction. Confirm use in a case before claiming an effect on results. |

## Unsupported records in handled sections

Counts use the printed keyword and, where useful, the first distinguishing field. Tokens are evidence of export syntax. A field name alone does not establish its units, default, applicability or governing provision.

| Section | Source forms and counts | Effect and required evidence |
|---|---|---|
| CONTROLS | `PREFERENCE MERGETOL 0.001` (1, line 9) and `RLLF METHOD "NONE"` (1, line 10). | Model tolerances and load settings. Obtain control definitions and a controlled export. An ETABS merge tolerance is not a TaBar revision matching tolerance. |
| MATERIAL PROPERTIES | `MATERIAL "STEEL" FY … FU …` (5, line 44), `MATERIAL "STEEL" HYSTYPE "Kinematic" …` (9, line 45), `MATERIAL "CONC" FC 4` (3, line 48), `MATERIAL "CONC" TIMEDEPCONCCODE "CEBFIP90"` (3, line 49), `MATERIAL "OTHER" DESIGNTYPE "OTHER"` (1, line 53), `MATERIAL "OTHER" STRAIN -1 STRESS -1` (3, line 55). | Missing strengths block affected capacity checks. Obtain same-save material tables, declared field units, assignments and controlled property edits. Defer constitutive curves, hysteresis and time dependence until required by an analysis review. Preserve apparently unusual numbers as exported. |
| LOAD PATTERNS | `SEISMIC "EX" "User Coefficient" DIR "X" … SHEARCOEFF 0.0955` (6, line 617). | Pattern names are available. Seismic generation inputs are absent from the identified model. Obtain same-save auto-seismic settings and story-force tables, including directions, eccentricity, story bounds and the applicable edition for independent checks. |
| ANALYSIS OPTIONS | `MODELHINGESINLINKS "No"` (1, line 877) and `AUTOMESHOPTIONS MESHTYPE "GENERAL" FLOORMESHMAXSIZE 1.25 …` (1, line 884). | Analysis settings and object/element correspondence. Obtain same-save options, generated mesh/element mapping and a controlled export. Defer hinge behavior for the first comparison. |
| LOAD CASES | `LOADCASE "Modal" MAXMODES 15 MINMODES 15 …` (1, line 911). | Eigen case settings matter for modal review. Obtain modal case definitions with active mass source, solver controls and matching period/participation results. The declared maximum count is not a computed modal result. |
| LOAD COMBINATIONS | `COMBO "ACI1" DESIGN "Concrete" COMBOTYPE "Strength"` (36, line 943) and `COMBO "ACI1" DESIGN "Wall" COMBOTYPE "Strength"` (36, line 944). | Design selection metadata. Existing combination terms remain separate. Obtain ETABS design combination assignments and matching design results if reviewing ETABS selections. Defer for the initial applied-load comparison. |

Design preferences below affect interpretation of ETABS design settings/results for their respective domains. They sit outside the first E2K revision comparison and drift slice. To support them, obtain the corresponding same-save preference, overwrite and result tables, exact version/code edition, and controlled single-setting changes. Independent TaBar checks also require their own verified provision and reference calculation. Each listed initial key corresponds to one record in the stated line range.

| Section and keyword | Count and source forms | Domain |
|---|---|---|
| STEEL DESIGN PREFERENCES · `STEELPREFERENCE` | 4, lines 1795–1798. `LATERALFACTOR 1` is representative. Initial keys are `LATERALFACTOR`, `CONSIDERDEFLECTION`, `DLDEFLECTIONLIMIT`, `PATTERNLLF`. | Steel design and deflection settings |
| CONCRETE DESIGN PREFERENCES · `CONCRETEPREFERENCE` | 6, lines 1802–1807. Example `IGNOREBENEFICIALPUINBEAMDESIGN "YES"`. The other records start with `NUMINTERCURVES`, `SDC`, `PHITENSIONCTRL`, `PHISHEARTORSION`, `USERSTRESS`. | Concrete frame design settings |
| COMPOSITE DESIGN PREFERENCES · `COMPOSITEPREFERENCE` | 14, lines 2002–2015. Example `PHI-B 1`. The other initial keys are `SHORED`, `MIN%COMPOSITE`, `MINLONGSPACING`, `DLLIMIT`, `CALCULATECAMBER`, `CAMBERIGNORE`, `%VIBLL`, `VIBRATIONCRITERION`, `RHYTHMICACTIVITY`, `RHYTHMICACCELERATIONLIMIT`, `EQUIPMENTORUSECATEGORY`, `SENSITIVIBFSTEP`, `OPTIMIZEPRICE`. | Composite beam design, serviceability and cost settings |
| COMPOSITE COLUMN DESIGN PREFERENCES · `COMPOSITECOLUMNPREFERENCE` | 7, lines 2019–2025. Example `PROVISION "LRFD"`. The other initial keys are `PHIBAISC05`, `PHIVAISC05`, `PHICSAS1619`, `IGNORESEISMICCODE`, `HSSWELDINGTYPE`, `PATTERNLLF`. | Composite column design settings |
| WALL DESIGN PREFERENCES · `WALLPREFERENCE` | 5, lines 2029–2033. Example `REBARMATERIAL "A615Gr60"`. The other initial keys are `RHO`, `NUMCURVES`, `PTMAX`, `UFLIMIT`. | Wall design and reinforcement settings |
| CONCRETE SLAB DESIGN PREFERENCES · `CONCRETESLABPREFERENCE` | 3, lines 2037–2039. Example `COVERTOP 0.015` at line 2038. The other initial keys are `IGNOREBENEFICIALPUINSLABDESIGN` and `USERSTRESS`. | Slab design settings |

## Identification limitations

| Section or location | Form and count | Effect and required evidence |
|---|---|---|
| AREA CONNECTIVITIES | 11 `AREA … FLOOR 4` records with trailing tokens, lines 231–241. Line 231 ends in `"12" "5" "4" "11" 0 0 0 0`. | Plan topology remains available. Area elevations are unverified. Obtain same-save ordered area joint IDs, story assignments and global XYZ, including a sloped or vertically offset case. Required for area geometry and any derived tributary calculation. |
| FRAME SECTIONS | 3 `FRAMESECTION … SHAPE "IPE…"` records, lines 109–111. Example `FRAMESECTION "IPE160" … FILE "euro"`. | Identity and assignment lookup remain available. Obtain the actual ETABS section property table or versioned profile library with units to compare stiffness or capacity. |
| DECK PROPERTIES | 2 filled `SHELLPROP` deck definitions, lines 145–146. Example `SHELLPROP "DOUBLE30" PROPTYPE "Deck" DECKTYPE "Filled" …`. | Deck identity remains available. Obtain complete deck geometry, material and assignment tables before using deck properties in comparisons or load/design calculations. |
| CONTROLS | 1 `UNITS "KGF" "M" "C"`, line 7. | Critical only for a workflow that needs canonical absolute temperature. Obtain explicit temperature field semantics and validation examples for absolute values versus differences. |
| File encoding | 1 file-level warning with no specific line in the diagnostic. High bytes occur in the rebar identifier at line 86, for example. | An identifier may appear corrupted. Obtain an export with known encoding and independently verified labels. Treat uncertain cross-file identifiers as requiring review. |

The diagnostic count is not a complete census of ignored fields. For example, a `LINEASSIGN` record can supply a section while retaining unparsed assignment fields. A revision comparison must mark unsupported field comparisons unknown. No E2K diagnostic supplies an Access result or an engineering check outcome.

## Traceability and priorities

The reader hashes the exact byte buffer it parses. The SHA-256 value can establish that a later E2K byte stream matches the reviewed stream, barring a collision. Formatting and encoding changes can change the digest without changing interpreted model data. A digest does not authenticate the source, establish analysis completion, prove model equivalence, or establish that an Access file came from the same ETABS save or analysis run. A separately fingerprinted Access file still needs independently recorded export provenance, identity and result checks.

| Priority | Slice | Evidence or gate |
|---|---|---|
| 1 | Validate one section-assignment and one applied-load change across two controlled E2K revisions. Retain both source lines and field values. Treat ambiguous matches and unsupported property differences as unknown. | Two saves of one building, an independent change list, and explicit catalog approval before introducing persistence. |
| 2 | Obtain a same-save E2K/Access pair and reconcile one story-drift result by story, case, direction and analysis context. Then scope the mass-source and modal records needed for the next seismic checks. | Same-save provenance, ordered geometry tables for correspondence, result units and case/step metadata, verified provision and independent numerical example before evaluating compliance. The current Access sample only supports a limited consistency check. |
| 3 | Add verified area geometry, section details and material strengths as specific loading or member checks require them. | Matching geometry/property exports, controlled edits, reliable labels and edition-specific validation. |
| 4 | Extend specialist ETABS metadata when a concrete workflow requires it. | Matching design selections, preference/overwrite tables or specialist analysis data. High record volume alone gives no implementation priority. |

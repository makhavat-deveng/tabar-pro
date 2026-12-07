# TaBar Pro interface vision

This document records the intended interface for TaBar Pro, a structural engineering assistant. The target workflow brings together user-defined project information, an ETABS E2K model, analysis and design data from an ETABS Microsoft Access export, checks against selected code editions, traceable results and engineering reports, and future revision history and comparison.

## Product identity and navigation

Use a professional Persian right-to-left interface. Preserve the natural reading direction of mathematical expressions, English identifiers, numbers, and units.

The product identity is:

- تابار پرو
- دستیار مهندس سازه
- Structural Engineering Assistant

When implementing the interface, inspect and use the Pirak and Tabar branding available in the project. The proposed main navigation is:

1. Import and file matching
2. Model
3. Checks
4. Revisions
5. Reports

Show the project name, active revision, display units, and file-matching status prominently.

## Engineering review workspace

The proposed checks workspace has four coordinated areas:

- **Right panel** — story and object navigation, with filters for code, story, direction, load case or combination, and status.
- **Center** — a model view with story and member selection, plan and 3D views where supported, and check-specific charts such as story drift by story.
- **Bottom** — a sortable, filterable results table with fields appropriate to the check, such as story or member, governing case or combination, value, allowable limit, and status.
- **Left panel** — details for the selected result, including the code, edition and verified clause, input values and units, origin, calculation steps, and the reason for the result.

Synchronize selections across available views. For example, selecting a story-drift row should highlight its story in the model and its chart point when both views are available.

## Result states and traceability

Show at least **Pass**, **Fail**, and **Cannot evaluate**, using text and an icon in addition to color. Explain which data or selection is missing when a result cannot be evaluated. For completed results, show the available sources, assumptions, calculation steps, and governing result.

Distinguish independent TaBar code checks from design results imported from ETABS. Link each result to its project inputs, source files, model revision, case or combination, and selected code edition. Mark affected results as requiring reevaluation when a model, input, edition, or source result changes.

Sample values, unverified limits, and incomplete calculations must not be presented as engineering conclusions.

## Model revisions

Reserve an interface area for revision history and comparison. It should allow an engineer to select two revisions, inspect added, removed, changed, and unresolved objects or properties, select an object to compare its previous and current values, and see which results need to be rerun. Retain references to each revision and its original source files.

## Reports

The report interface should allow selection of the project and revision, checks and result categories, relevant stories and members, cases or combinations, display units, and report contents. Reports should include traceable inputs, applicable code references, calculation details, results, and unresolved limitations.

## Proposed first interface slice

1. Project information form.
2. E2K import and identification diagnostics.
3. Navigation through identified stories and supported frame geometry.
4. Access import and matching status when the reader exists.
5. Story-drift review once the required inputs, applicable code provisions, calculations, and verification are available.

The first interface should consume the actual backend APIs and communicate missing or unsupported data accurately.

## Current implementation status

The existing backend includes canonical unit conversion, project inputs and check-prerequisite readiness, partial E2K identification, and a project-to-E2K inspection boundary. E2K support is limited to the forms documented in HANDOFF.md. Independent validation of frame endpoints against matching ETABS joint and connectivity tables remains pending.

The desktop GUI, Access reader, engineering checks, revision system, and report generator remain future work. The Access and code-check packages currently define package boundaries. A resolved section identity or a successful parse does not establish design compliance. Source-file correspondence and engineering results require the appropriate evidence and validation.

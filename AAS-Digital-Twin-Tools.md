# AAS / Digital Twin Tools

Export and import **Asset Administration Shell** (`.aasx`) packages — the industry-standard digital-twin format (IDTA submodels: Digital Nameplate, Technical Data, Handover Documentation).

**4 tools.**

[< Back to Home](Home)

---

## `aas_export_part`

```python
aas_export_part(part_number: str, output_path: str, include_technical_data: bool=True)
```

Export a part from the EPLAN parts database as an AAS `.aasx` package.

Builds one Asset Administration Shell for the part with a Digital Nameplate (IDTA 02006) and optionally a Technical Data (IDTA 02003) submodel, from the data in the parts database. **Requires an EPLAN connection.**

---

## `aas_export_project`

```python
aas_export_project(project_name: str, output_path: str, part_numbers: list=None, document_paths: list=None, properties: dict=None)
```

Export an EPLAN project as an AAS `.aasx` package (digital twin handover).

Builds a project-level shell containing: a Technical Data submodel from the given project properties, one shell per listed part (each with Digital Nameplate + Technical Data), and Handover Documentation (IDTA 02004) embedding given files (e.g. a PDF export created beforehand with `eplan_export_pdf_project`).

Compose it with the existing tools: first read project properties (`eplan_get_project_property`) and/or export reports, then call this. Requires an EPLAN connection only when `part_numbers` are given.

---

## `aas_inspect_package`

```python
aas_inspect_package(aasx_path: str)
```

Inspect a `.aasx` package: shells, submodels, and embedded files.

**Works offline** — no EPLAN connection needed. Use this before `aas_import_parts` to see what a supplier package contains.

---

## `aas_import_parts`

```python
aas_import_parts(aasx_path: str, dry_run: bool=True)
```

Import supplier AASX data into the EPLAN parts database.

Maps Digital Nameplate / Technical Data submodel properties onto parts-DB fields (manufacturer, designation, order number). Parts that don't exist are created; existing parts are updated. **Always returns a dry-run preview first**: call with `dry_run=True` (default), show the user the proposed writes, and only after their confirmation call again with `dry_run=False`. Requires an EPLAN connection when `dry_run=False`.

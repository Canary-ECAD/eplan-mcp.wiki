# Devices Numbering and Cabinet

Renumbering devices/pages/cables/terminals/connections, device lists, and cabinet/segment calculations.

**16 tools** (all prefixed `eplan_` when registered as MCP tools).

[< Back to Home](Home)

---

## `eplan_generate_connections`

```python
eplan_generate_connections(project_name: str=None, page_name: str=None, page_names: List[str]=None, page_identifiers: List[str]=None, rebuild_all: bool=False, use_page_filter: bool=False, page_filter_name: str=None)
```

Generate connections in project.
Action: generate

Args:
    project_name: Project path (optional)
    page_name: Specific page (optional)
    page_names: List of page names (e.g., ["=AP+ST1/2", "=AP+ST1/4"])
    page_identifiers: List of page identifiers from StorableObject.ToStringIdentifier()
    rebuild_all: Rebuild all connections vs update only
    use_page_filter: Use active page filter
    page_filter_name: Name of specific page filter to use

---

## `eplan_generate_cables`

```python
eplan_generate_cables(project_name: str=None, creation_scheme: str=None, numbering_scheme: str=None, autoselect_scheme: str=None, keep_old_names: bool=True, start_value: int=1, step_value: int=1, only_auto_cables: bool=True)
```

Generate cables in project.
Action: generate

Args:
    project_name: Project path (optional)
    creation_scheme: Cable creation scheme
    numbering_scheme: Cable numbering scheme
    autoselect_scheme: Auto cable selection scheme
    keep_old_names: Preserve existing cable names
    start_value: Start value for DT counter
    step_value: Increment value
    only_auto_cables: Only select for auto cables

---

## `eplan_renumber_devices`

```python
eplan_renumber_devices(project_name: str=None, start_value: int=1, step_value: int=1, config_scheme: str=None, filter_scheme: str=None, identifier: str=None, use_selection: bool=False, post_numerate: bool=True, also_numerated_by_plc: bool=False, numerate_cables: bool=False)
```

Renumber devices in project.
Action: renumber

Args:
    project_name: Project path (optional)
    start_value: Start value (default 1)
    step_value: Increment value (default 1)
    config_scheme: Configuration scheme name
    filter_scheme: Filter scheme name
    identifier: Device identifier pattern (e.g., "X*", "V")
    use_selection: Only renumber selected objects
    post_numerate: Only renumber invalid tags with "?" (default True)
    also_numerated_by_plc: Include devices influenced by PLC numbering
    numerate_cables: Also numerate cables with source/target info

---

## `eplan_renumber_pages`

```python
eplan_renumber_pages(project_name: str=None, start_value: int=1, step_value: int=1, structure_oriented: bool=False, keep_interval: bool=False, keep_text: bool=False, subpages: int=0, use_selection: bool=False)
```

Renumber pages in project.
Action: renumber

Args:
    project_name: Project path (optional)
    start_value: Start value (default 1)
    step_value: Increment value (default 1)
    structure_oriented: Number per structure identifier
    keep_interval: Retain increments between selected pages
    keep_text: Don't overwrite alphabetic part of page name
    subpages: 0=Retain, 1=ConsecutiveNumbering, 2=ConvertIntoMainPages
    use_selection: Only renumber selected pages

---

## `eplan_renumber_cables`

```python
eplan_renumber_cables(project_name: str=None, start_value: int=1, step_value: int=1, config_scheme: str=None, use_selection: bool=False, keep_existing: bool=False, keep_identifier: bool=False)
```

Renumber cables in project.
Action: renumber

Args:
    project_name: Project path (optional)
    start_value: Start value (default 1)
    step_value: Increment value (default 1)
    config_scheme: Configuration scheme name
    use_selection: Only renumber selected cables
    keep_existing: Keep existing cable DTs (only renumber new/copied)
    keep_identifier: Keep identifier, only reassign counters

---

## `eplan_renumber_terminals`

```python
eplan_renumber_terminals(project_name: str=None, start_value: int=1, step_value: int=1, config_scheme: str=None, use_selection: bool=False, sequence: int=0, extent: int=0, prefix: str=None, suffix: str=None, post_numerate: bool=True, also_numerated_by_plc: bool=False, permit_sort_change: bool=False, fill_gaps: bool=False, potential_n: int=0, potential_pe: int=0, potential_sh: int=0, multiple_terminals: int=0, keep_alpha: int=0)
```

Renumber terminals in project.
Action: renumber

Args:
    project_name: Project path (optional)
    start_value: Start value (default 1)
    step_value: Increment value (default 1)
    config_scheme: Configuration scheme name
    use_selection: Only renumber selected terminals
    sequence: 0=Like sorting, 1=Page oriented, 2=Cable oriented, 3=Level oriented
    extent: 0=Selected only, 1=All selected terminal strips
    prefix: Prefix for terminal designation
    suffix: Suffix for terminal designation
    post_numerate: Only renumber invalid tags with "?" (default True)
    also_numerated_by_plc: Include terminals influenced by PLC numbering
    permit_sort_change: Allow sort change
    fill_gaps: Fill gaps in numbering
    potential_n: N terminals: 0=Ignore, 1=DoNotModify, 2=Renumber
    potential_pe: PE terminals: 0=Ignore, 1=DoNotModify, 2=Renumber
    potential_sh: SH terminals: 0=Ignore, 1=DoNotModify, 2=Renumber
    multiple_terminals: 0=DontModify, 1=NumberSame, 2=NumberIndividually
    keep_alpha: 0=DontModify, 1=KeepAlphaElements, 2=Number

---

## `eplan_renumber_connections`

```python
eplan_renumber_connections(project_name: str=None, config_scheme: str=None, use_selection: bool=False, groups: Dict[int, dict]=None, overwrite: int=0, avoid_identical_designations: int=0, visibility: int=0, mark_as_manual: bool=False)
```

Renumber connections in project.
Action: renumber

Args:
    project_name: Project path (optional)
    config_scheme: Configuration scheme name
    use_selection: Only renumber selected connections
    groups: Dict of group configurations, e.g.:
            {1: {"start": 1, "step": 1}, 2: {"start": 10, "step": 5}}
    overwrite: 0=All (always overwrite), 1=ExceptManuals, 2=None (never)
    avoid_identical_designations: 0=InProject, 1=InSelection, 2=None, 3=PerRange
    visibility: 0=AllVisible, 1=DoNotModify, 2=OncePerPageAndRange
    mark_as_manual: Mark renumbered connections as "manually set"

Example:
    renumber_connections(
        config_scheme="ConnectionOriented",
        groups={1: {"start": 1, "step": 1}},
        overwrite=1,
        use_selection=True
    )

---

## `eplan_export_device_list`

```python
eplan_export_device_list(export_file: str, project_name: str=None, format: str='XDLXmlExporter')
```

Export device list from project.
Action: devicelist

Args:
    export_file: Output file path
    project_name: Project path (optional)
    format: Export format - "XDLXmlExporter", "XDLTxtImporterExporter", "XDLCsvImporterExporter"

---

## `eplan_import_device_list`

```python
eplan_import_device_list(import_file: str, project_name: str=None, format: str='XDLXmlExporter')
```

Import device list into project.
Action: devicelist

---

## `eplan_delete_device_list`

```python
eplan_delete_device_list(project_name: str=None)
```

Delete device list from project.
Action: devicelist

---

## `eplan_calculate_cabinet_weight`

```python
eplan_calculate_cabinet_weight(project_name: str=None)
```

Calculate total weight of cabinet.
Action: XCabCalculateEnclosureTotalWeightAction

---

## `eplan_update_segments_filling`

```python
eplan_update_segments_filling(project_name: str=None)
```

Calculate and set segment filling values.
Action: UpdateSegmentsFilling

---

## `eplan_topology_operation`

```python
eplan_topology_operation(operation_type: str, project_name: str=None)
```

Perform topology-related operations.
Action: Topology

---

## `eplan_import_preplanning_data`

```python
eplan_import_preplanning_data(import_file: str, project_name: str=None)
```

Import pre-planning data.
Action: ImportPrePlanningData

---

## `eplan_export_segments_template`

```python
eplan_export_segments_template(export_file: str, project_name: str=None)
```

Export segment templates to file.
Action: ExportSegmentsTemplate

---

## `eplan_import_segments_template`

```python
eplan_import_segments_template(import_file: str, project_name: str=None)
```

Import segment templates from file.
Action: ImportSegmentsTemplate

---


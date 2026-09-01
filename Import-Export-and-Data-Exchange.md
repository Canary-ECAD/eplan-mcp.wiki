# Import Export and Data Exchange

Every format in and out of a project: PDF/DXF/DWG/graphics/PXF exports, DC/XML data exchange, PLC, parts management, macros, ribbon, production data, labels.

**57 tools** (all prefixed `eplan_` when registered as MCP tools).

[< Back to Home](Home)

---

## `eplan_export_pdf_project`

```python
eplan_export_pdf_project(export_file: str, project_name: str=None, export_scheme: str=None, black_white: int=0, language: str=None, use_zoom: bool=False, zoom_level: int=None, use_simple_link: bool=False, fast_web_view: bool=False, read_only: bool=False, use_print_margins: bool=None, export_model: bool=False)
```

Export project to PDF format (with QuietMode - no dialogs).
Action: export

Args:
    export_file: Output PDF file path
    project_name: Project path (optional)
    export_scheme: PDF export scheme name
    black_white: 0=Color, 1=B&W, 2=Grayscale, 3=White Inverted
    language: Language code (e.g., "en_US")
    use_zoom: Enable zoom window for navigation
    zoom_level: Zoom level in mm (1-3500)
    use_simple_link: Only create simple links in PDF (no three-way jumps)
    fast_web_view: Enable fast web display
    read_only: Make PDF write-protected
    use_print_margins: Use print margins (None=from scheme)
    export_model: Export 3D models along with pages

---

## `eplan_export_pdf_pages`

```python
eplan_export_pdf_pages(export_file: str, page_names: List[str]=None, page_identifiers: List[str]=None, project_name: str=None, export_scheme: str=None, black_white: int=0, language: str=None, use_zoom: bool=False, zoom_level: int=None, use_simple_link: bool=False, fast_web_view: bool=False, read_only: bool=False, use_print_margins: bool=None, export_model: bool=False)
```

Export specific pages to PDF format (with QuietMode - no dialogs).
Action: export

Args:
    export_file: Output PDF file path
    page_names: List of page names (e.g., ["=AP+ST1/2", "=AP+ST1/4"])
    page_identifiers: List of page identifiers from StorableObject.ToStringIdentifier()
    project_name: Project path (optional)
    export_scheme: PDF export scheme name
    black_white: 0=Color, 1=B&W, 2=Grayscale, 3=White Inverted
    language: Language code
    use_zoom: Enable zoom window
    zoom_level: Zoom level in mm (1-3500)
    use_simple_link: Only simple links
    fast_web_view: Enable fast web display
    read_only: Write-protected PDF
    use_print_margins: Use print margins
    export_model: Export 3D models

---

## `eplan_export_dxf_project`

```python
eplan_export_dxf_project(destination_path: str, project_name: str=None, export_scheme: str=None, language: str=None, target: str=None)
```

Export project to DXF format.
Action: export

Args:
    destination_path: Output directory
    project_name: Project path (optional)
    export_scheme: DXF export scheme
    language: Language code (case-sensitive, e.g., "en_US")
    target: "Disk" or "FromSettings"

---

## `eplan_export_dxf_pages`

```python
eplan_export_dxf_pages(destination_path: str=None, page_name: str=None, page_names: List[str]=None, project_name: str=None, export_scheme: str=None, language: str=None, target: str=None)
```

Export pages to DXF format.
Action: export

Args:
    destination_path: Output directory (ignored if using PAGENAMEn with scheme)
    page_name: Single page name
    page_names: List of page names for multiple export
    project_name: Project path (optional)
    export_scheme: DXF export scheme
    language: Language code
    target: "Disk" or "FromSettings"

---

## `eplan_export_dwg_project`

```python
eplan_export_dwg_project(destination_path: str, project_name: str=None, export_scheme: str=None, language: str=None, target: str=None)
```

Export project to DWG format.
Action: export

Args:
    destination_path: Output directory
    project_name: Project path (optional)
    export_scheme: DWG export scheme
    language: Language code
    target: "Disk" or "FromSettings"

---

## `eplan_export_dwg_pages`

```python
eplan_export_dwg_pages(destination_path: str=None, page_name: str=None, page_names: List[str]=None, project_name: str=None, export_scheme: str=None, language: str=None, target: str=None)
```

Export pages to DWG format.
Action: export

Args:
    destination_path: Output directory
    page_name: Single page name
    page_names: List of page names
    project_name: Project path (optional)
    export_scheme: DWG export scheme
    language: Language code
    target: "Disk" or "FromSettings"

---

## `eplan_export_dxfdwg_project_scheme`

```python
eplan_export_dxfdwg_project_scheme(project_name: str=None, export_scheme: str=None, language: str=None, target: str='FromSettings')
```

Export project to DXF or DWG format using scheme settings.
Format (DXF or DWG) is determined by the scheme.
Action: export

Args:
    project_name: Project path (optional)
    export_scheme: Export scheme (determines DXF or DWG)
    language: Language code
    target: "Disk" or "FromSettings" (default)

---

## `eplan_export_dxfdwg_pages_scheme`

```python
eplan_export_dxfdwg_pages_scheme(page_names: List[str]=None, page_identifiers: List[str]=None, project_name: str=None, export_scheme: str=None, language: str=None, target: str='FromSettings')
```

Export pages to DXF or DWG format using scheme settings.
Format is determined by the scheme.
Action: export

Args:
    page_names: List of page names
    page_identifiers: List of page identifiers (SELn)
    project_name: Project path (optional)
    export_scheme: Export scheme
    language: Language code
    target: "Disk" or "FromSettings"

---

## `eplan_export_graphics_project`

```python
eplan_export_graphics_project(destination_path: str, project_name: str=None, format: str='PNG', color_depth: int=24, image_width: int=1024, black_white: bool=False, compression: str='NONE')
```

Export project to graphical format (PNG, TIF, GIF, JPG, BMP).
Action: export

Args:
    destination_path: Output directory
    project_name: Project path (optional)
    format: Image format - "PNG", "TIF", "GIF", "JPG", "BMP"
    color_depth: 1, 4, 8, 16, 24, or 32
    image_width: Image width in pixels
    black_white: Black and white output
    compression: For TIF - "LZW", "RLE", "CCITT3", "CCITT4", "NONE"

---

## `eplan_export_graphics_pages`

```python
eplan_export_graphics_pages(destination_path: str, page_name: str=None, project_name: str=None, format: str='PNG', color_depth: int=24, image_width: int=1024, black_white: bool=False, compression: str='NONE', use_page_filter: bool=False)
```

Export pages to graphical format (PNG, TIF, GIF, JPG, BMP).
Action: export

Args:
    destination_path: Output directory
    page_name: Specific page name (optional, if not set uses filter or all)
    project_name: Project path (optional)
    format: Image format - "PNG", "TIF", "GIF", "JPG", "BMP"
    color_depth: 1, 4, 8, 16, 24, or 32
    image_width: Image width in pixels
    black_white: Black and white output
    compression: For TIF - "LZW", "RLE", "CCITT3", "CCITT4", "NONE"
    use_page_filter: Use active page filter (ignored if page_name is set)

---

## `eplan_export_pxf_project`

```python
eplan_export_pxf_project(export_file: str, project_name: str=None, export_masterdata: bool=True, export_connections: bool=False)
```

Export project in EPJ/PXF format.
Action: export

Args:
    export_file: Output file path (extension added automatically)
    project_name: Project path (optional)
    export_masterdata: Include master data (default True)
    export_connections: Include connections (default False)

---

## `eplan_export_3d`

```python
eplan_export_3d(destination_path: str, project_name: str=None, format: str=None, installation_space: str=None)
```

Export installation spaces to 3D formats.
Action: export3d

Args:
    destination_path: Output directory
    project_name: Project path (optional)
    format: 3D export format
    installation_space: Specific installation space to export

---

## `eplan_import_pxf_project`

```python
eplan_import_pxf_project(import_file: str, project_name: str, balance_articles: bool=False, generate_auto_cables: bool=False, verify: bool=False)
```

Import a PXF/EPJ project.
Action: import

Args:
    import_file: Path to PXF file
    project_name: Target project path
    balance_articles: Sync parts with database
    generate_auto_cables: Generate automatic cables
    verify: Run project check after import

---

## `eplan_import_dwg_page`

```python
eplan_import_dwg_page(import_file: str, page_name: str, project_name: str=None, import_scheme: str=None, x_scale: float=1.0, y_scale: float=1.0, x_offset: float=0.0, y_offset: float=0.0)
```

Insert DWG drawing into a page.
Action: import

Args:
    import_file: Path to DWG file
    page_name: Target page name
    project_name: Project path (optional)
    import_scheme: DWG import scheme name (without path)
    x_scale: Scaling in X direction (default 1.0)
    y_scale: Scaling in Y direction (default 1.0)
    x_offset: Move in X direction (default 0.0)
    y_offset: Move in Y direction (default 0.0)

---

## `eplan_import_dxf_page`

```python
eplan_import_dxf_page(import_file: str, page_name: str, project_name: str=None, import_scheme: str=None, x_scale: float=1.0, y_scale: float=1.0, x_offset: float=0.0, y_offset: float=0.0)
```

Insert DXF drawing into a page.
Action: import

Args:
    import_file: Path to DXF file
    page_name: Target page name
    project_name: Project path (optional)
    import_scheme: DXF import scheme name
    x_scale: Scaling in X direction
    y_scale: Scaling in Y direction
    x_offset: Move in X direction
    y_offset: Move in Y direction

---

## `eplan_import_dxfdwg_files`

```python
eplan_import_dxfdwg_files(source_path: str, destination_path: str, project_name: str=None, import_scheme: str=None, macro_project: str=None, only_macro_project: bool=False, code_page: int=437)
```

Import DXF/DWG drawings as macros.
The import is not made via the project, but the DXF/DWG files are
directly imported from a directory into macros.
Action: import

Args:
    source_path: Directory where DXF/DWG files are located
    destination_path: Directory where imported macros are stored
    project_name: Project path (optional)
    import_scheme: DXF/DWG import scheme name
    macro_project: Full path of new macro project (.elk)
    only_macro_project: Only create macro project without auto export
    code_page: Code page (default 437)

---

## `eplan_import_pdf_comments`

```python
eplan_import_pdf_comments(import_file: str, project_name: str)
```

Import PDF comments into project.
Note: Some settings need to be configured before importing.
Action: import

Args:
    import_file: Path to PDF file with comments
    project_name: Project path (required)

---

## `eplan_import_3d`

```python
eplan_import_3d(import_file: str, project_name: str=None, import_scheme: str=None)
```

Import 3D data.
Action: import3d

Args:
    import_file: Path to 3D file
    project_name: Project path (optional)
    import_scheme: Import scheme name

---

## `eplan_create_labels`

```python
eplan_create_labels(destination_file: str, project_name: str=None, config_scheme: str=None, filter_scheme: str=None, sort_scheme: str=None, language: str=None, record_repeat: int=None, task_repeat: int=None, show_output: bool=False, use_selection: bool=False)
```

Create labels for project.
Action: label

Args:
    destination_file: Output file (txt, xls, xlsx, xml)
    project_name: Project path (optional)
    config_scheme: Configuration scheme
    filter_scheme: Filter scheme
    sort_scheme: Sorting scheme
    language: Language code
    record_repeat: Repetitions per label
    task_repeat: Repetitions of total output
    show_output: Show output file after generation
    use_selection: Use current selection as input

---

## `eplan_generate_macros`

```python
eplan_generate_macros(project_name: str=None, destination_path: str=None, scheme: str=None)
```

Generate macros from project.
Action: generatemacros

---

## `eplan_prepare_macros`

```python
eplan_prepare_macros(project_name: str=None)
```

Prepare project for macro generation.
Action: preparemacros

---

## `eplan_update_macros`

```python
eplan_update_macros(project_path: str=None, scheme_name: str=None)
```

Update macros in project.
Action: XGedUpdateMacroAction

Args:
    project_path: Full path of the project (parameter ProjectName).
                  If the project is not open, the action opens and closes
                  it automatically. If omitted, the selected object in GED
                  is used.
    scheme_name: Concrete scheme to use (optional, parameter SchemeName).
                 If not given, the last used scheme is used.

---

## `eplan_export_settings`

```python
eplan_export_settings(xml_file: str, node: str=None, project: str=None)
```

Export settings to an XML file.
Action: XSettingsExport

Args:
    xml_file: Full name of the target XML file (parameter XMLFile).
    node: Path of a setting node, e.g. "USER", "STATION", "COMPANY",
          "USER.DIALOGSETTINGS" (parameter node, without PROJECT).
    project: Project (must be open) for exporting project settings
             (parameter prj).

---

## `eplan_import_settings`

```python
eplan_import_settings(xml_file: str, node: str=None, project: str=None)
```

Import project-, station-, company- or user settings from an XML file.
Action: XSettingsImport

Args:
    xml_file: Full name of the XML file (parameter XmlFile). If empty,
              a file selection dialog appears.
    node: Node of settings to import (parameter Node), e.g.
          "User.XSbGui.CustomSymbols".
    project: Full name of the target project for project settings
             (parameter Project).

---

## `eplan_set_setting`

```python
eplan_set_setting(name: str, value: str, index: int=0)
```

Set the value of a setting.
Action: XAfActionSetting

Args:
    name: Name of the setting to set (parameter set),
          e.g. "USER.MacrosLog.Pxf.writeDebugInfo".
    value: New value of the setting (parameter value).
    index: Optional index of the setting (parameter index, default 0).

---

## `eplan_set_project_setting`

```python
eplan_set_project_setting(name: str, value: str, project: str=None, index: int=0)
```

Set the value of a project setting.
Action: XAfActionSettingProject

Args:
    name: Name of the project setting to set (parameter set).
    value: New value of the setting (parameter value).
    project: Full name of the target project (parameter Project).
             When empty, the currently selected project is used.
    index: Optional index of the setting (parameter index, default 0).

---

## `eplan_export_parts_list`

```python
eplan_export_parts_list(export_file: str, project_name: str=None, format: str=None)
```

Export parts list from project.
Action: partslist

---

## `eplan_import_parts_list`

```python
eplan_import_parts_list(import_file: str, project_name: str=None, format: str=None)
```

Import parts list into project.
Action: partslist

---

## `eplan_select_part`

```python
eplan_select_part()
```

Start the part selection dialog.
Action: XPamSelectPart

---

## `eplan_set_parts_data_source`

```python
eplan_set_parts_data_source(data_source: str)
```

Change the parts management database type.
Action: XPartsSetDataSourceAction

---

## `eplan_partsmanagement_export`

```python
eplan_partsmanagement_export(export_file: str, format: str='XPamExportXml', part_numbers: List[str]=None, manufacturers: List[str]=None, constructions: List[str]=None, connection_patterns: List[str]=None, accessory_lists: List[str]=None, accessory_placements: List[str]=None, filter_scheme: str=None)
```

Export parts and other parts management items.
Action: partsmanagementapi

Args:
    export_file: Output file path (extension added automatically)
    format: Export format - "XPamExportXml" (default), "IXPartsImportExportEdz"
    part_numbers: List of part numbers to export (use ["*"] for all)
    manufacturers: List of manufacturer long names
    constructions: List of construction names
    connection_patterns: List of terminal/connection pattern names
    accessory_lists: List of accessory list names
    accessory_placements: List of accessory placement names
    filter_scheme: Filter scheme name for filtering export

Example:
    partsmanagement_export(
        export_file="C:/temp/parts.xml",
        part_numbers=["A-B.100-C09EJ01", "A-B.140M-C-AFA11"],
        manufacturers=["LAPP", "Rittal"]
    )

---

## `eplan_partsmanagement_import`

```python
eplan_partsmanagement_import(import_file: str, format: str='XPamImportXml', mode: int=0, additional_language: bool=False, filter_scheme: str=None)
```

Import parts and other parts management items.
Action: partsmanagementapi

Args:
    import_file: Path to import file
    format: Import format - "XPamImportXml" (default), "IXPartsImportExportEdz"
    mode: Import mode:
          0 = Append new records only (default)
          1 = Update existing records only
          2 = Update existing records and append new ones
          3 = Replace existing records and append new ones
    additional_language: If True, multi-language properties are updated
                       with another language rather than replaced
    filter_scheme: Filter scheme for filtering import

Example:
    partsmanagement_import(
        import_file="C:/temp/parts.xml",
        mode=2  # Update and append
    )

---

## `eplan_partsmanagement_export_by_properties`

```python
eplan_partsmanagement_export_by_properties(export_type: str, export_file: str, properties: Dict[int, str], format: str='XPamExportXml')
```

Export parts management items by property values.
Action: partsmanagementapi

Args:
    export_type: Type of export:
                - "EXPORTPARTS" - Export parts
                - "EXPORTMANUFACTURERS" - Export manufacturers
                - "EXPORTCONSTRUCTIONS" - Export constructions
                - "EXPORTCONNECTIONPATTERNS" - Export connection patterns
                - "EXPORTACCESSORYLISTS" - Export accessory lists
                - "EXPORTACCESSORYPLACEMENTS" - Export accessory placements
    export_file: Output file path
    properties: Dict of property_id -> value pairs
               e.g., {22024: "2", 22007: "ABB"}
    format: Export format - "XPamExportXml" or "IXPartsImportExportEdz"

Example:
    # Export every part with variant '2' or manufacturer 'ABB'
    partsmanagement_export_by_properties(
        export_type="EXPORTPARTS",
        export_file="C:/temp/parts.xml",
        properties={22024: "2", 22007: "ABB"}
    )

    # Export constructions with specific names
    partsmanagement_export_by_properties(
        export_type="EXPORTCONSTRUCTIONS",
        export_file="C:/temp/constructions.xml",
        properties={22931: "FES.130642"}
    )

---

## `eplan_partsmanagement_export_all`

```python
eplan_partsmanagement_export_all(export_file: str, format: str='XPamExportXml')
```

Export all parts.
Action: partsmanagementapi

Args:
    export_file: Output file path
    format: Export format

Example:
    partsmanagement_export_all("C:/temp/all_parts.edz", format="IXPartsImportExportEdz")

---

## `eplan_plc_export`

```python
eplan_plc_export(destination_file: str, converter_id: str, project_name: str=None, configuration_project: str=None, language: str=None, overwrite: bool=False, format: str=None)
```

Export PLC bus data using the specified converter.
Action: plcservice (TYPE=BUSDATAEXPORT)

Args:
    destination_file: Destination file for the export (parameter DESTINATIONFILE).
    converter_id: PLC data converter ID (parameter CONVERTERID), e.g.
                  "PlcDcXMLExchangerSiemens", "PlcDcAMLExchangerGeneral",
                  "PlcDcXMLExchangerSchneider", etc.
    project_name: Project path (optional).
    configuration_project: Name of the PLC configuration data set to export.
    language: Language identifier (e.g. "en_US", "de_DE").
    overwrite: Overwrite the output file if it already exists.
    format: Export format (only for converters with multiple formats),
            e.g. "AutomationML AR APC V1.4.0".

---

## `eplan_plc_import`

```python
eplan_plc_import(source_file: str, converter_id: str, project_name: str=None, language: str=None, import_match: int=None)
```

Import PLC bus data using the specified converter.
Action: plcservice (TYPE=BUSDATAIMPORT)

Args:
    source_file: Source file for the import (parameter SOURCEFILE).
    converter_id: PLC data converter ID (parameter CONVERTERID).
    project_name: Project path (optional).
    language: Language identifier (e.g. "en_US", "de_DE").
    import_match: Matching options for PLC data import (parameter IMPORTMATCH):
                  0 = Match by internal object ids,
                  1 = Match by identifying names (may show a compare dialog),
                  2 = Don't match (create new functions for all imported objects).

---

## `eplan_export_connections`

```python
eplan_export_connections(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False, include_graphical_connections: bool=False)
```

Export connections of a project (for external editing).
Note: Provided for backward compatibility; prefer dc_export
(XMActionDCCommonExport) for new implementations.
Action: XMExportConnectionsAction

Args:
    destination: Target file (TXT, XLSX, XML; format per ConfigScheme
                 extension) (parameter Destination).
    project_name: Project path (parameter ProjectName).
    config_scheme: Configuration scheme (parameter ConfigScheme).
    language: Language code, e.g. "en_US" (parameter Language).
    complete_project: Export all connections, not only selected ones.
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return.
    immediate_import: Auto-import after edit (only for execution_mode 2).
    include_graphical_connections: Include graphical connections.

---

## `eplan_export_functions`

```python
eplan_export_functions(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export functions of a project (for external editing).
Note: Prefer dc_export (XMActionDCCommonExport) for new implementations.
Action: XMExportFunctionAction

Args:
    destination: Target file (TXT, XLSX, XML) (parameter Destination).
    project_name: Project path (parameter ProjectName).
    config_scheme: Configuration scheme (parameter ConfigScheme).
    language: Language code (parameter Language).
    complete_project: Export all functions, not only selected ones.
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return.
    immediate_import: Auto-import after edit (only for execution_mode 2).

---

## `eplan_export_pages`

```python
eplan_export_pages(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export pages of a project (for external editing).
Note: Prefer dc_export (XMActionDCCommonExport) for new implementations.
Action: XMExportPagesAction

Args:
    destination: Target file (TXT, XLSX, XML) (parameter Destination).
    project_name: Project path (parameter ProjectName).
    config_scheme: Configuration scheme (parameter ConfigScheme).
    language: Language code (parameter Language).
    complete_project: Export all pages, not only selected ones.
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return.
    immediate_import: Auto-import after edit (only for execution_mode 2).

---

## `eplan_dc_import`

```python
eplan_dc_import(import_file: str, project_name: str=None, progress_title: str=None)
```

Import a data configuration file into an existing EPLAN project.
This allows the properties of functions to be changed.
Action: XMActionDCImport

Args:
    import_file: Path of the data configuration (.edc) file
                 (parameter DataConfigurationFile).
    project_name: Project path (parameter ProjectLink).
    progress_title: Optional progress title (parameter ProgressTitle).

---

## `eplan_dc_export`

```python
eplan_dc_export(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export project data configuration for external editing.
This is the recommended action for connections/functions/pages/etc. export.
Action: XMActionDCCommonExport

Validated 2026-07-24 against EPLAN 2025 in a 467-project unattended batch
(execution_mode=2, immediate_import=True, complete_project=True): 467/467
returned success with no manual interaction and no errors.

IMPORTANT — execution_mode=2 does NOT pause for manual editing here.
Every action in this wrapper runs under QuietMode (QuietModes.ShowNoDialogs,
see _base.py) so no EPLAN dialog can block an unattended call. Normally
execution_mode=2 ("Edit and return") opens the exported file (e.g. in Excel)
and waits for a human to edit and close it before continuing/reimporting.
Under QuietMode that interactive step is suppressed — the call returns
almost immediately, and with immediate_import=True the exported data is
reimported essentially unchanged (a no-op roundtrip), not a human-edited
result. If you actually need a human to edit the data before reimport, this
wrapper cannot provide that; use execution_mode=0 (plain export, no
reimport) and handle editing/reimport as separate steps outside QuietMode.

A batch across many projects with immediate_import=True writes back into
each project (even if effectively a no-op roundtrip) — treat it as a
write operation requiring the same care as any other project mutation
(backups, off-hours, etc.), not as a read-only export.

Args:
    destination: Target file (TXT, XLSX, XML; format per CONFIGSCHEME
                 extension) (parameter DESTINATION). Must be unique per
                 call when batching multiple projects.
    project_name: Project path (parameter PROJECTNAME). The action opens
                  the referenced project internally; it does not need to
                  already be open in the EPLAN GUI.
    config_scheme: Configuration scheme (parameter CONFIGSCHEME). If not set,
                   a dialog asks for it — under QuietMode this likely hangs
                   or fails silently instead. Always pass this explicitly.
    language: Language code, e.g. "en_US" or "??_??" for all (parameter LANGUAGE).
    complete_project: Export the whole project, not only selected objects.
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return (see
                    QuietMode caveat above — mode 2 behaves like a
                    roundtrip export+reimport under this wrapper, not a
                    real interactive edit).
    immediate_import: Auto-import after edit (only for execution_mode 2).

---

## `eplan_export_dc_article_data`

```python
eplan_export_dc_article_data(destination: str, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export article data for external editing.
Action: XMExportDCArticleDataAction

Args:
    destination: Target file (TXT, XLSX, XML based on scheme)
    config_scheme: Configuration scheme (dialog shown if not set)
    language: Language code (e.g., "en_US")
    complete_project: Export whole database, not just selected objects
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return
    immediate_import: Auto-import after edit (only for mode 2)

---

## `eplan_import_dc_article_data`

```python
eplan_import_dc_article_data(import_file: str, project_name: str=None)
```

Import article data from external editing.
Action: XMImportDCArticleDataAction

---

## `eplan_export_location_boxes`

```python
eplan_export_location_boxes(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export location boxes of a project.
Note: Use dc_export (XMActionDCCommonExport) for new implementations.
Action: XMExportLocationBoxesAction

Args:
    destination: Target file (TXT, XLS, XML)
    project_name: Project path (optional)
    config_scheme: Configuration scheme
    language: Language code
    complete_project: Export all pages, not just selected
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return
    immediate_import: Auto-import after edit (only for mode 2)

---

## `eplan_export_potential_definitions`

```python
eplan_export_potential_definitions(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export potential definitions of a project.
Note: Use dc_export (XMActionDCCommonExport) for new implementations.
Action: XMExportPotentialDefsAction

Args:
    destination: Target file (TXT, XLS, XML)
    project_name: Project path (optional)
    config_scheme: Configuration scheme
    language: Language code
    complete_project: Export all pages, not just selected
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return
    immediate_import: Auto-import after edit (only for mode 2)

---

## `eplan_export_pipeline_definitions`

```python
eplan_export_pipeline_definitions(destination: str, project_name: str=None, config_scheme: str=None, language: str=None, complete_project: bool=False, execution_mode: int=0, immediate_import: bool=False)
```

Export pipeline definitions of a project.
Action: XMExportPipeLineDefsAction

Args:
    destination: Target file (TXT, XLS, XML)
    project_name: Project path (optional)
    config_scheme: Configuration scheme
    language: Language code
    complete_project: Export all pages, not just selected
    execution_mode: 0=Export, 1=Export and edit, 2=Edit and return
    immediate_import: Auto-import after edit (only for mode 2)

---

## `eplan_delete_representation_type`

```python
eplan_delete_representation_type(project_name: str=None)
```

Delete representation type.
Action: XMDeleteReprTypeAction

---

## `eplan_correct_connections`

```python
eplan_correct_connections()
```

Merge graphical properties of connection definition points.
Action: EsCorrectConnections

---

## `eplan_remove_unnecessary_ndps`

```python
eplan_remove_unnecessary_ndps()
```

Remove unnecessary net definition points.
Action: XCMRemoveUnnecessaryNDPsAction

---

## `eplan_unite_net_definition_points`

```python
eplan_unite_net_definition_points()
```

Unite net definition points on the same net.
Action: XCMUniteNetDefinitionPointsAction

---

## `eplan_export_subproject`

```python
eplan_export_subproject(destination_path: str=None, project_name: str=None, subproject_number: str=None, extend_only: bool=None)
```

Export (split off) a subproject.
Action: subprojects (TYPE=FILEOFF)

Note: The project must be opened in exclusive mode. After this action the
source project object becomes invalid.

Args:
    destination_path: Target directory (parameter DESTINATIONPATH).
                      Default is "$(MD_PROJECTS)".
    project_name: Project path (parameter PROJECTNAME).
    subproject_number: Subproject number (parameter SPNR).
    extend_only: Extend subproject only (parameter EXTENDONLY).

---

## `eplan_import_subproject`

```python
eplan_import_subproject(project_name: str=None, subproject_number: str=None, subproject_dir: str=None)
```

Import (store back) a subproject.
Action: subprojects (TYPE=STORE)

Note: The project must be opened in exclusive mode.

Args:
    project_name: Project path (parameter PROJECTNAME).
    subproject_number: Subproject number (parameter SPNR).
    subproject_dir: Directory where the subproject is placed
                    (parameter SUBPROJECTDIR, STORE only). Default is
                    taken from the alias.

---

## `eplan_masterdata_operation`

```python
eplan_masterdata_operation(operation_type: str, source_path: str=None, destination_path: str=None)
```

Perform master data operations.
Action: masterdata

---

## `eplan_export_nc_data`

```python
eplan_export_nc_data(export_file: str, project_name: str=None)
```

Export NC data for machines.
Action: ExportNCData

---

## `eplan_export_production_wiring`

```python
eplan_export_production_wiring(export_file: str, project_name: str=None)
```

Export production wiring data for machines.
Action: ExportProductionWiring

---

## `eplan_export_ribbon_bar`

```python
eplan_export_ribbon_bar(export_file: str)
```

Export main ribbon bar customization to XML.
Action: MfExportRibbonBarAction

Args:
    export_file: Path to the file to be created by the export (parameter FileName).

---

## `eplan_import_ribbon_bar`

```python
eplan_import_ribbon_bar(import_file: str)
```

Import main ribbon bar customization from XML.
Action: MfImportRibbonBarAction

Args:
    import_file: Path to the ribbon bar file to import (parameter FileName).

---


# Pages Navigation and Editing

Working the graphical editor: opening pages, jumping to devices, layers, and reading/writing properties.

**19 tools** (all prefixed `eplan_` when registered as MCP tools).

[< Back to Home](Home)

---

## `eplan_edit_open_page`

```python
eplan_edit_open_page(page_name: str, project_name: str=None, x: float=None, y: float=None)
```

Open a specific page in the editor.
Action: edit

Args:
    page_name: Page name to open
    project_name: Project path (optional)
    x: X coordinate to position cursor
    y: Y coordinate to position cursor

---

## `eplan_edit_goto_device`

```python
eplan_edit_goto_device(device_name: str, project_name: str=None)
```

Navigate to a device in the project.
Action: edit

---

## `eplan_edit_open_layout_space`

```python
eplan_edit_open_layout_space(installation_space: str, project_name: str=None)
```

Open a layout/installation space.
Action: edit

---

## `eplan_close_pages`

```python
eplan_close_pages()
```

Close all selected pages in the editor.
Action: XGedClosePage

---

## `eplan_redraw_ged`

```python
eplan_redraw_ged()
```

Redraw the graphical editor.
Action: gedRedraw

Note: This action only works interactively. Under QuietMode (which this
server always forces) the GED is not redrawn and the action returns FALSE.

---

## `eplan_get_selected_pages`

```python
eplan_get_selected_pages()
```

Get selected pages.
Action: selectionset

The result is returned in the calling context parameter "PAGES"
(page names separated by ";", e.g. "=AP+ST1/1;=AP+ST1/2").

---

## `eplan_preview_page`

```python
eplan_preview_page(page_name: str=None, project_name: str=None, macro_name: str=None, open: bool=True)
```

Open or close the preview of a project page or macro.
Action: XSDPreviewAction

Args:
    page_name: Page name to preview (optional)
    project_name: Project path (optional)
    macro_name: Full path to a window/page macro (optional, with extension)
    open: True to open the preview, False to close it (maps to SHOW=1/0)

Note: If both page_name and macro_name are empty, all project pages
are shown in the preview.

---

## `eplan_navigate_to_eec`

```python
eplan_navigate_to_eec(object_id: str)
```

Navigate to object in EPLAN Engineering Configuration.
Action: navigateToEEC

Args:
    object_id: Object ID in the EEC to navigate to (parameter EECOBJECTID).

---

## `eplan_change_layer`

```python
eplan_change_layer(layer_name: str=None, visible: bool=None, printed: bool=None, text_height: float=None, color_id: int=None, transparency: float=None, project_name: str=None)
```

Change graphical layer properties.
Action: changelayer

Args:
    layer_name: Name of the layer (parameter LAYER).
    visible: Whether the layer is visible (parameter VISIBLE).
    printed: Whether the layer is printed (parameter PRINTED).
    text_height: Text height of the layer (parameter TEXTHEIGHT).
    color_id: Color ID of the layer (parameter COLORID).
    transparency: Transparency of the layer (parameter TRANSPARENCY).
    project_name: Project path (optional). If omitted, the selected
                  project is used.

---

## `eplan_export_graphical_layer_table`

```python
eplan_export_graphical_layer_table(export_file: str, project_name: str=None)
```

Export graphical layer table.
Action: graphicallayertable

---

## `eplan_import_graphical_layer_table`

```python
eplan_import_graphical_layer_table(import_file: str, project_name: str=None)
```

Import graphical layer table.
Action: graphicallayertable

---

## `eplan_get_project_property`

```python
eplan_get_project_property(property_id: str, property_index: int=0)
```

Get a special property of the current project.
Action: XEsGetProjectPropertyAction

Note: This action operates on the CURRENT project (no PROJECTNAME parameter).
The value is returned in the calling-context parameter "PropertyValue".

Args:
    property_id: Property identifier name or number (parameter PropertyId).
                 Values defined in Eplan.EplApi.DataModel.Properties.
    property_index: Property index (default 0, parameter PropertyIndex).

---

## `eplan_set_project_property`

```python
eplan_set_project_property(property_id: str, value: str, property_index: int=0)
```

Set a special property of the current project.
Action: XEsSetProjectPropertyAction

Note: This action operates on the CURRENT project (no PROJECTNAME parameter).

Args:
    property_id: Property identifier name or number (parameter PropertyId).
    value: Value to set (parameter PropertyValue).
    property_index: Property index (default 0, parameter PropertyIndex).

---

## `eplan_get_page_property`

```python
eplan_get_page_property(property_id: str, property_index: int=0)
```

Get a special property of the first selected page.
Action: XEsGetPagePropertyAction

Note: This action operates on the first SELECTED page (no PAGENAME parameter).
The value is returned in the calling-context parameter "PropertyValue".

Args:
    property_id: Property identifier name or number (parameter PropertyId).
    property_index: Property index (default 0, parameter PropertyIndex).

---

## `eplan_set_page_property`

```python
eplan_set_page_property(property_id: str, value: str, property_index: int=0)
```

Set a special property of the selected pages.
Action: XEsSetPagePropertyAction

Note: This action operates on the SELECTED pages (no PAGENAME parameter).

Args:
    property_id: Property identifier name or number (parameter PropertyId).
    value: Value to set (parameter PropertyValue).
    property_index: Property index (default 0, parameter PropertyIndex).

---

## `eplan_get_property`

```python
eplan_get_property(property_id: str=None, property_ident_name: str=None, property_index: int=0)
```

Get a property from selected objects.
Action: XEsGetPropertyAction

Args:
    property_id: Property identifier number (from Eplan.EplApi.DataModel.Properties)
    property_ident_name: Property identifier name (for user-defined properties)
    property_index: Property index (default 0)

Note:
    Either property_id or property_ident_name must be provided.
    Returns the property value in the result.

---

## `eplan_set_property`

```python
eplan_set_property(value: str, property_id: str=None, property_ident_name: str=None, property_index: int=0)
```

Set a property on selected objects.
Action: XEsSetPropertyAction

Args:
    value: Value to set
    property_id: Property identifier number
    property_ident_name: Property identifier name (for user-defined properties)
    property_index: Property index (default 0)

Note:
    Either property_id or property_ident_name must be provided.

---

## `eplan_export_user_properties`

```python
eplan_export_user_properties(export_file: str, project_name: str=None)
```

Export user properties to file.
Action: XEsUserPropertiesExportAction

Args:
    export_file: Output file path
    project_name: Project path (optional)

---

## `eplan_import_user_properties`

```python
eplan_import_user_properties(import_file: str, project_name: str=None)
```

Import user properties from file.
Action: XEsUserPropertiesImportAction

Args:
    import_file: Input file path
    project_name: Project path (optional)

---


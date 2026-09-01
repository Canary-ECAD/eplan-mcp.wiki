# Search Tools

Full-text and property search across a project.

**5 tools** (all prefixed `eplan_` when registered as MCP tools).

[< Back to Home](Home)

---

## `eplan_search_devices`

```python
eplan_search_devices(search_item: str, project_name: str=None, case_sensitive: bool=False, whole_text: bool=False)
```

Search for devices in project.
Action: search

Args:
    search_item: Text to search for
    project_name: Project path (optional)
    case_sensitive: Match case
    whole_text: Find whole texts only

---

## `eplan_search_text`

```python
eplan_search_text(search_item: str, project_name: str=None, case_sensitive: bool=False, whole_text: bool=False, logic_pages: bool=True, graphic_pages: bool=True, evaluation_pages: bool=True, not_placed_functions: bool=False, filter_scheme: str=None)
```

Search for text in project.
Action: search

Args:
    search_item: Text to search for
    project_name: Project path (optional)
    case_sensitive: Match case
    whole_text: Find whole texts only
    logic_pages: Search on logic pages
    graphic_pages: Search on graphical pages
    evaluation_pages: Search on report pages
    not_placed_functions: Search in unplaced functions
    filter_scheme: Function filter scheme name

---

## `eplan_search_all_properties`

```python
eplan_search_all_properties(search_item: str, project_name: str=None, case_sensitive: bool=False)
```

Search through all properties in project.
Action: search

Args:
    search_item: Text to search for
    project_name: Project path (optional)
    case_sensitive: Match case

---

## `eplan_search_page_data`

```python
eplan_search_page_data(search_item: str, project_name: str=None, case_sensitive: bool=False, whole_text: bool=False, logic_pages: bool=True, graphic_pages: bool=True, evaluation_pages: bool=True, not_placed_functions: bool=False, filter_scheme: str=None)
```

Search through page data.
Action: search

Args:
    search_item: Text to search for
    project_name: Project path (optional)
    case_sensitive: Match case
    whole_text: Find whole texts only
    logic_pages: Search on logic pages
    graphic_pages: Search on graphical pages
    evaluation_pages: Search on report pages
    not_placed_functions: Search in unplaced functions
    filter_scheme: Function filter scheme name

---

## `eplan_search_project_data`

```python
eplan_search_project_data(search_item: str, project_name: str=None, case_sensitive: bool=False, whole_text: bool=False)
```

Search through project data.
Action: search

Args:
    search_item: Text to search for
    project_name: Project path (optional)
    case_sensitive: Match case
    whole_text: Find whole texts only

---


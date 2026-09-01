# 3D and Installation Spaces

Headless 3D installation space creation and macro insertion.

**2 tools** (all prefixed `eplan_` when registered as MCP tools).

[< Back to Home](Home)

---

## `eplan_create_installation_space`

```python
eplan_create_installation_space(space_name: str)
```

Create a 3D installation (layout) space in the current project, headless.

Runs InstallationSpace.Create(project, name) inside a LockingStep via
runtime reflection, so no EPLAN dialog is shown. If a space with the same
VisibleName already exists it is left untouched.

Args:
    space_name: VisibleName for the new space.

Returns:
    dict with created flag, createdName and existing space list.

---

## `eplan_insert_3d_macro`

```python
eplan_insert_3d_macro(space_name: str, macro_path: str, variant: int=0)
```

Insert a 3D window macro into an installation space, headless.

Uses Insert3D.WindowMacro(fileName, variant, parentSpace, identityMatrix,
MoveKind=0, NumerationMode=0) via runtime reflection. The parent space is
located by VisibleName inside the current project; nothing is shown.

Args:
    space_name: VisibleName of the target installation space.
    macro_path: Absolute path to the .ema window macro.
    variant: Macro variant to insert (default 0).

Returns:
    dict with spaceFound, placedVia and pluralCount.

---


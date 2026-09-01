# Addons and Raw Actions

Loading API add-in modules, registering/unregistering add-ons, and executing a raw EPLAN action string directly.

**4 tools** (all prefixed `eplan_` when registered as MCP tools).

[< Back to Home](Home)

---

## `eplan_load_api_module`

```python
eplan_load_api_module(module_path: str)
```

Load and register an API add-in.
Action: EplApiModuleAction

Args:
    module_path: File name of the Add-in DLL to register (parameter register).
                 If no absolute path is given, it is resolved against the
                 current directory.

---

## `eplan_register_addon`

```python
eplan_register_addon(addon_path: str=None, install_file: str=None)
```

Register an add-on.
Action: XSettingsRegisterAction

Args:
    addon_path: Path where the add-on is located, e.g. "..\addon\1.0.0"
                (parameter path). Alternative to install_file.
    install_file: Complete path of the install.xml file (parameter installFile).
                  Alternative to addon_path.

---

## `eplan_unregister_addon`

```python
eplan_unregister_addon(addon_path: str=None, install_file: str=None)
```

Unregister an add-on.
Action: XSettingsUnregisterAction

Args:
    addon_path: Path where the add-on is located (parameter path).
                Alternative to install_file.
    install_file: Complete path of the install.xml file (parameter installFile).
                  Alternative to addon_path.

---

## `eplan_execute_raw_action`

```python
eplan_execute_raw_action(action_string: str)
```

Execute a raw EPLAN action string.
Use this for actions not covered by specific functions.

Args:
    action_string: Complete action string (e.g., "ActionName /PARAM1:value1 /PARAM2:value2")

Example:
    execute_raw_action('ProjectOpen /Project:"C:\Projects\test.elk"')

---


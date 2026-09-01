# Application Lifecycle and Unattended Testing

The building blocks for a **fully unattended add-in develop-deploy-test loop**: EPLAN locks a loaded add-in DLL until the whole `EPLAN.exe` process exits, so redeploying a rebuilt DLL requires a full application restart — these tools let an agent do that entire cycle (close project, exit EPLAN, swap the DLL, relaunch, reconnect, reopen the project) without a human at the keyboard.

**6 tools** here (`app_launch` / `app_shutdown` / `app_restart` / `scratch_project_create` / `scratch_project_discard` / `scratch_project_list`), plus two supporting pieces documented elsewhere: `eplan_get_system_messages` (see [Low-Level Scripted Tools](Low-Level-Scripted-Tools)) to check what EPLAN complained about, and [Private Extension Modules](Private-Extension-Modules) to plug in your own test harness.

[< Back to Home](Home)

---

## The loop

```
build add-in DLL
   -> eplan_app_shutdown()                (or app_restart with reopen_project=False)
   -> [deploy: copy the new DLL over the old one - your own tooling]
   -> eplan_app_launch(headless=True)      (or app_restart to also reopen the project)
   -> eplan_scratch_project_create(template_project=...)   (disposable clone, never touches a real project)
   -> run the add-in's actions against the clone
   -> eplan_get_system_messages(min_level="Warning")       (catch load/compile/runtime errors)
   -> eplan_scratch_project_discard(...)
```

---

## `eplan_app_launch`

```python
eplan_app_launch(version: str=None, variant: str=None, headless: bool=False, wait_seconds: int=600, extra_args: str=None, connect_after: bool=True)
```

Launch EPLAN and wait until its remoting server accepts connections.

Use this (optionally after `app_shutdown`) to bring EPLAN up unattended, e.g. in a build-deploy-test loop. EPLAN startup routinely takes 1-3 minutes; the call blocks while polling for the remoting port.

Requires **"Allow remote access via Remote Client"** enabled in EPLAN's workstation settings (File > Settings > Workstation > Interfaces > Remote access), otherwise no remoting port ever opens and this times out even though EPLAN itself started fine.

- `version`: EPLAN major version, e.g. `"2026"`. Omit for the newest installed. Must match the version whose DLLs this server has loaded (if any) or reconnection will fail.
- `variant`: EPLAN variant to start, default `"Electric P8"`.
- `headless`: If `True`, starts with `/Frame:0` (no visible main window) — plus `/Quiet` (batch mode). Useful for CI-style runs. `/Quiet` is deliberately **only** added when headless, because on a GUI launch it blocks workspace panels from restoring and fills the system message tree with "attempt to open dialog ... in batch mode" errors the user would then see (observed live).
- `wait_seconds`: Poll budget for the remoting server (default 600). A cold GUI start that restores the workspace and reopens a network project can take 3-4 minutes before the port opens (measured live: ~3.5 min).
- `extra_args`: Additional raw command-line arguments appended verbatim.
- `connect_after`: Connect this MCP server to the new instance once the port appears (default `True`).

**Port discovery on relaunch**: server enumeration (`GetActiveEplanServersOnLocalMachine`) first; if it comes back empty (unreliable right after a restart), falls back to `EPLAN.exe`'s actual listening ports via `netstat` — the remoting port is dynamic (49152 is only the usual first choice), never assumed.

---

## `eplan_app_shutdown`

```python
eplan_app_shutdown(force: bool=False, wait_seconds: int=60)
```

Stop the connected EPLAN instance via Remote Client `StopEplan()`.

**Exits the whole EPLAN application.** Unsaved project data is EPLAN's to handle (projects save continuously, but open dialogs or edits-in-progress can be lost). Never call this on a machine where a human is actively working in EPLAN without their explicit go-ahead.

- `force`: If `True` and `StopEplan()` fails or the process lingers past `wait_seconds`, kill `EPLAN.exe` with `taskkill` as a last resort. **Default `False` — never kills.**
- `wait_seconds`: How long to wait for the process to exit (default 60), so the caller can safely overwrite DLLs afterwards.

---

## `eplan_app_restart`

```python
eplan_app_restart(reopen_project: bool=True, headless: bool=False, version: str=None, variant: str=None, wait_seconds: int=600, force: bool=False)
```

Full EPLAN recycle: remember the focused project, close it, exit EPLAN, relaunch, reconnect, and reopen the project.

The workhorse of the develop-deploy-test loop. Typical sequence: build → `app_restart(reopen_project=False)` with the deploy happening between shutdown and launch via your own tooling — or `app_shutdown` / deploy / `app_launch` yourself for finer control. `app_restart` alone (no deploy step) is still useful to pick up already-deployed DLLs or recover a wedged instance.

Only the currently **focused** project can be detected and reopened — if multiple projects are open, the others are closed by the exit and **not** reopened. Handles the case where EPLAN's own "reopen projects on start" setting beats it to reopening the project (a second `ProjectOpen` would otherwise fail with "Project is already open" — observed live).

---

## `eplan_scratch_project_create`

```python
eplan_scratch_project_create(template_project: str, name: str=None, open_after: bool=True)
```

Clone a template project into the scratch area for a disposable test run.

Copies the template's `.elk` file and `.edb` directory to the scratch root (`EPLAN_MCP_SCRATCH` env var, default `%TEMP%\eplan_mcp_scratch`) under a unique name, then optionally opens the clone.

The template must be **closed** in EPLAN while cloning — EPLAN locks files inside an open project's `.edb` directory.

---

## `eplan_scratch_project_discard`

```python
eplan_scratch_project_discard(project_path: str, close_first: bool=True)
```

Delete a scratch project created by `scratch_project_create`.

**Refuses to touch anything outside the scratch root** (checked via `os.path.commonpath`), so this can never delete a real project — even a relative-path escape attempt (`scratch_root/../RealProject.elk`) is rejected. Closes the focused project first if it's the one being discarded (best effort).

---

## `eplan_scratch_project_list`

```python
eplan_scratch_project_list()
```

List scratch projects currently in the scratch area — useful for cleaning up leftovers from crashed or interrupted test runs.

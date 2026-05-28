# Prompt: Build a Houdini MCP Server (bundled with an AI Agent)

## Context

You are building a **Model Context Protocol (MCP) server** that bridges an AI agent to SideFX Houdini.
The MCP will ship **bundled inside an AI agent application**, so ease of installation, cross-platform
portability, and zero external dependencies beyond Python and Houdini are top priorities.

Target Houdini versions: **Houdini 20 and Houdini 21** (Python 3.10+).

Do NOT look at any existing open-source houdini-mcp repositories. Write everything from scratch based
on this specification.

---

## High-Level Architecture

```
AI Agent (host process)
    │
    │  stdio — MCP protocol (JSON-RPC 2.0)
    ▼
mcp_bridge.py          ← bundled inside the agent; started automatically by the agent
    │
    │  TCP — JSON commands, localhost only
    ▼
houdini_plugin/        ← installed once into Houdini; auto-starts when Houdini opens
  server.py            ← TCP listener running inside Houdini's Python environment
```

### Design constraints

- The **MCP bridge** (`mcp_bridge.py`) speaks stdio MCP to the agent and TCP to Houdini.
  It must start and stop cleanly as a subprocess managed by the agent.
- The **Houdini plugin** runs inside Houdini's embedded Python interpreter.
  It must require **no third-party packages** — only the standard library plus `hou`.
- Communication between bridge and plugin uses a simple newline-delimited JSON protocol
  over a TCP socket bound to `127.0.0.1`. The port must be **configurable** via an
  environment variable `HOUDINI_MCP_PORT` (default `9876`).
- Both sides must handle **connection drops gracefully**: the bridge retries on each call,
  and the Houdini plugin accepts new connections without restarting.
- All tools must return a structured result dict — never raw strings — so the agent can
  parse results programmatically.

---

## Installation & Bundling Requirements

### Houdini plugin (one-time install)

Provide an **installer script** (`install.py`) the user runs once:

```
python install.py
```

The script must:
1. Auto-detect the correct Houdini user preferences directory for Houdini 20 and 21
   on Windows, macOS, and Linux.
2. Copy the plugin files into `<houdini_prefs>/scripts/python/houdini_mcp/`.
3. Write a **Houdini package file** (`<houdini_prefs>/packages/houdini_mcp.json`) so the
   plugin auto-starts whenever Houdini opens — no shelf tool required.
4. Print clear success/error messages with actionable next steps.
5. Support a `--houdini-version` flag (e.g. `--houdini-version 20.5`) for cases where
   auto-detection finds multiple installations.
6. Support a `--uninstall` flag for clean removal.

### MCP bridge (zero-install — bundled)

The bridge must be a **single self-contained Python file** with no dependencies outside
the Python standard library and the `mcp` package. The agent starts it as:

```python
subprocess.Popen(["python", "mcp_bridge.py"], stdin=PIPE, stdout=PIPE)
```

Provide a `pyproject.toml` pinning `mcp[cli]>=1.6` with an upper bound that reflects
the MCP spec version you target. Use `uv` as the recommended package manager but do not
hard-require it.

---

## MCP Tools to Implement

Implement **all tools listed below** as MCP tool handlers in `mcp_bridge.py`. Each tool
delegates to the Houdini plugin via TCP. Use snake_case names.

### Scene Information

**`get_scene_info()`**
Returns: `{filename, fps, frame_start, frame_end, frame_current, houdini_version,
contexts: {obj:[...], stage:[...], out:[...], shop:[...]}}`

Note: include `houdini_version` so the agent can adapt its behavior per version.

---

### Node Operations

**`create_node(parent_path: str, node_type: str, node_name: str = None, position: [x,y] = None)`**
Creates a node. Validates that `node_type` exists before creating.
Returns: `{path, name, type, position}`.

**`get_node_info(node_path: str)`**
Returns: `{path, name, type, category, parameters:[{name,label,value,type}], inputs:[...], outputs:[...], flags:{bypass,display,render,template}, color, comment}`.
Limit parameters to 50; include a `parameter_count` field so the agent knows if it was truncated.

**`set_node_parameters(node_path: str, parameters: {name: value})`**
Sets one or more parameters at once (batch). Validates each parameter name exists.
Returns: `{set:[...], failed:[{name, reason}]}`.

**`connect_nodes(output_node: str, output_index: int, input_node: str, input_index: int)`**
Wires two nodes together. Returns: `{connection}`.

**`disconnect_nodes(node_path: str, input_index: int)`**
Removes a wire from an input. Returns: `{disconnected}`.

**`delete_node(node_path: str)`**
Deletes a node and all its children. Returns: `{deleted_path}`.

**`move_node(node_path: str, position: [x, y])`**
Repositions a node in the network editor. Returns: `{path, position}`.

**`list_node_types(category: str = "Sop")`**
Returns a list of available node types in the given category (Sop, Object, Driver, Cop2, etc.).
Useful for letting the agent discover what's available.
Returns: `{category, types:[{name, label, description}]}`.

---

### Code Execution

**`execute_python(code: str, capture_output: bool = True)`**
Runs arbitrary Python in Houdini's interpreter. The `hou` module is pre-imported.
Returns: `{stdout, stderr, success: bool, exception: str|null}`.

Important: wrap execution in a try/except and always return both stdout and the exception
message so the agent can self-correct. Never let this tool throw — always return a result dict.

---

### Geometry & Selection

**`get_geometry_info(node_path: str)`**
Inspects the cooked geometry of a SOP node.
Returns: `{point_count, prim_count, vertex_count, bbox:{min,max,center,size},
prim_types:[...], attributes:{point:[...], prim:[...], vertex:[...], global:[...]}}`.

**`get_node_cook_errors(node_path: str)`**
Returns any cook errors or warnings on a node.
Returns: `{errors:[{severity, message}]}`.

---

### Materials

**`create_material(name: str, shader_type: str = "principledshader", context: str = "/mat", parameters: {name:value} = {})`**
Creates a material node and optionally sets parameters.
Returns: `{material_path}`.

**`assign_material(node_path: str, material_path: str)`**
Assigns a material to an object-level node via the `shop_materialpath` parameter.
Returns: `{node_path, material_path}`.

---

### Rendering

**`render_viewport(camera_path: str = None, engine: str = "opengl", resolution: [w,h] = [1024,1024], output_path: str = null, frame: int = null)`**

Renders to a file. If `output_path` is null, write to a temp file and return the path.
`engine` accepts: `"opengl"`, `"karma"`, `"mantra"`.
If `camera_path` is null, look for an existing camera in `/obj`; if none, create a
temporary one framed to fit all visible geometry.
Returns: `{output_path, width, height, engine, frame}`.

**`render_turntable(node_path: str, frame_count: int = 8, resolution: [w,h] = [512,512], output_dir: str = null)`**
Renders `frame_count` evenly-spaced views around the object (0°–315° azimuth, fixed elevation).
Returns: `{frames:[{angle_deg, output_path}]}`.

---

### Scene Persistence

**`save_scene(path: str = null)`**
Saves the current `.hip` file. If `path` is null, saves to current filename.
Returns: `{saved_path}`.

**`load_scene(path: str)`**
Opens a `.hip` file, replacing the current session.
Returns: `{loaded_path, scene_info}`.

---

### USD / Stage Operations  *(Houdini 20+ only)*

These tools should check `houdini_version` and return a clear error if called on Houdini < 20.

**`get_stage_info(node_path: str = "/stage")`**
Returns USD stage metadata: `{layers:[...], default_prim, up_axis, time_codes_per_second}`.

**`create_usd_prim(stage_path: str, prim_path: str, prim_type: str, attributes: {} = {})`**
Creates a prim on the stage via a Python LOP and optionally sets attributes.
Returns: `{prim_path, prim_type}`.

---

## Error Handling Standards

Every tool **must** adhere to these rules:

1. Never raise an unhandled exception. All errors are returned as:
   `{"error": {"code": "<ERROR_CODE>", "message": "<human-readable>", "detail": "<stack trace or extra info>"}}`
2. Use typed error codes: `NODE_NOT_FOUND`, `INVALID_NODE_TYPE`, `PARAMETER_NOT_FOUND`,
   `COOK_ERROR`, `FILE_NOT_FOUND`, `HOUDINI_NOT_CONNECTED`, `TIMEOUT`, `EXECUTION_ERROR`.
3. Validate inputs on the **bridge side** before sending to Houdini where possible (e.g.
   check node_path is non-empty, parameters dict is not null).
4. Log every command and response at DEBUG level using Python's `logging` module.
   Enable with env var `HOUDINI_MCP_DEBUG=1`.

---

## TCP Protocol (Bridge ↔ Plugin)

- **Transport**: TCP socket on `127.0.0.1:<HOUDINI_MCP_PORT>`.
- **Framing**: newline-delimited JSON (`\n` after each message).
- **Request**: `{"id": "<uuid>", "tool": "<tool_name>", "params": {...}}`
- **Response**: `{"id": "<uuid>", "result": {...}}` or `{"id": "<uuid>", "error": {...}}`
- **Timeout**: default 15 seconds; overridable via `HOUDINI_MCP_TIMEOUT` env var.
- **Reconnection**: bridge reconnects automatically on next call if socket is closed;
  surfaces `HOUDINI_NOT_CONNECTED` error to the agent if Houdini is unreachable.

---

## Houdini Plugin (`server.py`) Requirements

- Uses `hou.qt.mainWindow()` and `QTimer` for non-blocking polling (every 50ms).
- Stores the server instance in `hou.session.houdini_mcp_server` to survive scene reloads.
- On startup: logs the listening port to the Houdini console.
- Handles multiple sequential connections (one at a time is fine; no need for threading).
- Provides `start_server()` and `stop_server()` functions importable from `houdini_mcp`.
- Must work with both **Houdini 20** and **Houdini 21** Python environments (3.10+).
- Do NOT import any third-party packages. Only: `hou`, `json`, `socket`, `traceback`,
  `logging`, `os`, `sys`, `threading` (if needed).

---

## Houdini Package Auto-Start

The package file installed by `install.py` should look like this (adapt paths):

```json
{
  "path": "$HOUDINI_USER_PREF_DIR/scripts/python",
  "load_package_once": true,
  "env": [
    {"HOUDINI_MCP_AUTOSTART": "1"}
  ]
}
```

In `houdini_mcp/__init__.py`, check `os.environ.get("HOUDINI_MCP_AUTOSTART") == "1"`
and call `start_server()` automatically when the module is first imported by Houdini.

---

## Houdini Version Compatibility Notes

| Feature | Houdini 20 | Houdini 21 |
|---|---|---|
| Python version | 3.10 | 3.11 |
| Karma XPU | ✓ | ✓ |
| Solaris/USD LOPs | ✓ | ✓ |
| `hou.qt` module | ✓ | ✓ |
| `hou.node().cook()` | ✓ | ✓ |
| `hou.sopNodeTypeCategory()` | ✓ | ✓ |

- Use `hou.applicationVersionString()` to gate version-specific behaviour.
- Avoid APIs deprecated before Houdini 20 (`PySide2`, `hou.ObjNode.setParmTransform`
  old-style, etc.).
- Use `hou.qt` for Qt access; never import PySide2/PySide6 directly.

---

## Cross-Platform Path Handling

- Use `pathlib.Path` everywhere; never string-concatenate paths.
- For default temp render output, use `tempfile.gettempdir()`.
- Houdini user pref dirs:
  - **Windows**: `%USERPROFILE%/Documents/houdini<version>/`
  - **macOS**: `~/Library/Preferences/houdini/<version>/`
  - **Linux**: `~/houdini<version>/`
- `install.py` must detect the OS and resolve the correct path automatically.

---

## Logging

Both `mcp_bridge.py` and `server.py` must use Python's `logging` module:

- Bridge: log to stderr (so it doesn't pollute the MCP stdio channel).
- Plugin: log to Houdini's Python console via a handler that writes to `sys.stdout`.
- Log level: `WARNING` by default; `DEBUG` when `HOUDINI_MCP_DEBUG=1`.
- Format: `[HOUDINI_MCP] %(levelname)s %(message)s`.

---

## File Layout

```
houdini_mcp/
  __init__.py          ← plugin entry point; auto-start logic
  server.py            ← TCP server (Houdini-side)
  install.py           ← one-time installer script
  mcp_bridge.py        ← MCP stdio bridge (bundled in agent)
  pyproject.toml       ← mcp[cli] dependency; python >=3.10
  README.md            ← setup instructions
```

---

## README Requirements

The README must include:

1. **Prerequisites**: Houdini 20 or 21; Python 3.10+.
2. **Install steps** (numbered, copy-paste ready):
   - Run `python install.py`
   - Open Houdini (plugin auto-starts)
   - Configure agent to launch `mcp_bridge.py`
3. **Verify it works** section: what to check in Houdini console to confirm connection.
4. **Troubleshooting** section: port conflicts, Houdini not found, connection refused.
5. **Environment variables** table: `HOUDINI_MCP_PORT`, `HOUDINI_MCP_DEBUG`, `HOUDINI_MCP_TIMEOUT`.
6. **Uninstall instructions**.

---

## Things to Avoid (Lessons from Prior Art)

- Do **not** hard-code any paths (no `C:/temp/`, no `C:/Users/`).
- Do **not** hard-code the port; always read from `HOUDINI_MCP_PORT`.
- Do **not** import `PySide2` directly; use `hou.qt`.
- Do **not** leave asset library tools as stubs — either implement them fully or omit them entirely.
- Do **not** create multiple render output nodes without cleaning up previous ones.
- Do **not** require the user to manually start the Houdini server after every restart.
- Do **not** return raw strings from tools; always return structured dicts.
- Do **not** require a RapidAPI account or any external paid service for core functionality.
- Do **not** place any secret/API keys in source files; use environment variables exclusively.

---

## Deliverable

Produce all files in the layout above. Each file must be complete and runnable — no
`# TODO` stubs. Include inline comments only where behaviour is non-obvious.
After writing the code, write a brief `IMPLEMENTATION_NOTES.md` summarising:
- Any design decisions made where the spec was ambiguous.
- Known limitations.
- Suggested next features.

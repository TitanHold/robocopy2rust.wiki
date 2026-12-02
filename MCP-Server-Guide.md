# Model Context Protocol (MCP) Server Guide

`robocopy2rust` embeds a pure-Rust **JSON-RPC 2.0 over `stdio`** Model Context Protocol server implementing protocol version **`2024-11-05`**, exposed both via `robocopy2rust mcp` and as a dedicated standalone binary **`robocopy2rust-mcp`** (`crates/robocopy2rust-mcp/src/`).

---

## Client Configuration

### Standard MCP Client (`mcp.json`)
```json
{
  "mcpServers": {
    "robocopy2rust": {
      "command": "robocopy2rust",
      "args": [
        "mcp"
      ],
      "env": {
        "RUST_LOG": "warn"
      }
    }
  }
}
```

### Standalone Binary / Smithery (`smithery.yaml`)
Using `robocopy2rust-mcp` directly avoids even the subcommand argument (`"command": "robocopy2rust-mcp"`). Notice that `robocopy2rust-mcp` starts reading JSON-RPC requests immediately from `stdin` (it does not accept `--help`), while all diagnostic `tracing` logs go strictly to `stderr` so JSON-RPC `stdout` framing stays pristine.

Supported JSON-RPC methods: `initialize`, `ping`, `tools/list`, `tools/call`, and `guap/rollback`, plus notifications `notifications/initialized` and `notifications/cancelled`. `initialize` advertises `"capabilities": { "tools": {}, "experimental": { "guapRollback": true } }` without adding extra tools (exact tool count remains `9`: `6` read-only + `3` mutating).

### Pre-Execution Validation & Error Precedence
- Invalid JSON returns `-32700`; missing tool `name` or non-object `arguments` returns `-32602`; unknown methods or unknown tool names return `-32601`.
- **Policy Precedence (`-32003` before `-32602`):** On `tools/call`, `enforce_policy_with_gate` (`PolicyGate` checking `ReadOnlyOnly` default, `DryRunOnly`, `AllowMutating`, `forensic_lock`, and `protected_roots`) runs **before** `guap_mcp::validate_against_schema`. Blocked mutating calls always return `-32003` `SAFETY REFUSAL` before schema validation can emit `-32602`.
- All 9 tools advertise MCP `2024-11-05` `annotations` (`readOnlyHint` and `destructiveHint`: `6` read-only, `1` non-destructive report writer `robocopy2rust_report`, and `2` mutating/destructive tools `robocopy2rust_profiles` & `robocopy2rust_run`).

---

## Exposed Tools (9 Structured Tools · 6 RO + 3 Mut)

### 1. `robocopy2rust_environment`
Probes the host OS, `robocopy.exe` availability (`C:\Windows\System32\robocopy.exe` first, then `PATH`), resolved executable path, and `ProfileStore` config directory.
- **Arguments:** `{}`

### 2. `robocopy2rust_presets`
Returns all 8 built-in `JobPreset` definitions with categories, destructive flags, summaries, and complete `RobocopyJob` configurations.
- **Arguments:** `{}`

### 3. `robocopy2rust_build_command`
Constructs and validates a Robocopy command plus optional `.rcj`, `.bat`, `.ps1`, and Windows Task Scheduler `schtasks` outputs.
- **Arguments:**
  - `job` *(object, optional)* — Full `RobocopyJob` JSON
  - `command` *(string, optional)* — Raw robocopy command-line string
  - `preset` *(string, optional)* — Preset ID or name
  - `source` / `destination` *(string, optional)*
  - `file_specs` *(string[], optional)*
  - `dry_run` *(bool, optional)*
  - `include_scripts` *(bool, optional)* — Includes `rcj`, `batch_script`, and `powershell_script`
  - `task_name` *(string, optional)* — Triggers `schtasks` generation
  - `cadence` *(string, optional)* — `daily`, `weekly`, `hourly`, `onstart`, `onlogon` (default `daily`)
  - `start_time` *(string, optional)* — `HH:MM` (default `"02:00"`)
  - `days` *(string, optional)* — Weekly schedule days (`*` or `MON..SUN`)

### 4. `robocopy2rust_parse_command`
Parses a raw command-line string or on-disk `.rcj` file (UTF-8 or UTF-16LE/BE) into normalized `command_line`, parser `warnings`, validation `findings`, and structured `job` JSON.
- **Arguments:** Either `command` *(string)* or `rcj_path` *(string)*.

### 5. `robocopy2rust_decode_exit_code`
Decodes a Robocopy exit code (`0..=16`, or `< 0` cancelled) into `severity`, `short_label`, `is_success` (`0..=7` = `true`), `summary`, and `bit_descriptions`.
- **Arguments:** `code` *(integer, **required**)*.

### 6. `robocopy2rust_profiles`
Full persistent profile CRUD against `profiles.json` (or an isolated `store_dir` for testing/workspaces). Read actions (`list`, `get`) run freely; mutating actions (`save`, `delete`) require `DryRunOnly` (`dry_run: true`) or `AllowMutating` (`confirm_destructive: true`) and emit a restorable `RollbackSnapshot`.
- **Arguments:**
  - `action` *(enum, **required**)*: `"list"` | `"get"` | `"save"` | `"delete"`
  - `name` *(string)* — Required for `get`, `save`, `delete`
  - `description` *(string, optional)* — Used on `save`
  - `job` *(object, optional)* — Used on `save`
  - `store_dir` *(string, optional)* — Custom directory override
  - `dry_run` *(bool, optional)* — Preview `save`/`delete` with `RollbackSnapshot` without modifying disk
  - `confirm_destructive` *(bool, optional)* — Required for live `save`/`delete` under `AllowMutating`

### 7. `robocopy2rust_dry_run`
Executes a non-destructive `/L` simulation (`with_list_only()`), enforcing all `Error`-level validation rules first. Returns full `RunResult` JSON (`summary`, `file_actions`, `errors`, `exit_code`, `log_sha256`). Verified in unit tests against real Windows `robocopy.exe`.
- **Arguments:** Any combination of `job`, `command`, `preset`, `source`, `destination`, `file_specs`, `dry_run` (optional boolean; always executes with `/L`).

### 8. `robocopy2rust_run` *(Strict Safety Refusal & Non-Restorable Snapshot)*
Executes a live Robocopy transfer after running `validate_job`.
- **Arguments:** `job`, `command`, `preset`, `source`, `destination`, `file_specs`, `dry_run` *(bool, optional)*, **`confirm_destructive`** *(bool, optional)*.
- **Safety Gate:** Blocked under `ReadOnlyOnly` (`-32003`); requires `dry_run: true` under `DryRunOnly` (`-32003`); requires `confirm_destructive: true` (or `dry_run: true`) under `AllowMutating` (`-32003`). Inside `call_tool`, destructive flags (`/MIR`, `/PURGE`, `/MOVE`, `/MOV` without `/L`) also require `confirm_destructive: true`.
- **Rollback Snapshot:** Emits `RollbackSnapshot::non_restorable` (`restorable: false`, `"Live robocopy file transfers are not automatically reversible"`).

### 9. `robocopy2rust_report`
Generates offline HTML, JSON, Markdown, or all three (`all`) from either an existing `log_path` or a live `/L` dry-run job, emitting a `RollbackSnapshot`.
- **Arguments:** `output` *(string, **required**)*, `format` (`html` | `json` | `markdown` | `all`, default `html`), plus either `log_path` or job parameters (`job`/`command`/`preset`/`source`/`destination`/`file_specs`), `dry_run` *(bool, optional)*, `confirm_destructive` *(bool, optional)*.
- **Returns:** `{ "status": "success", "files_written": [...], "exit_code": ..., "log_sha256": "...", "rollback_snapshot": { ... } }`.

---

## Compensating Rollback (`guap/rollback` & `RollbackSnapshot`)

`robocopy2rust-mcp` exposes the JSON-RPC `guap/rollback` method (`capabilities.experimental.guapRollback = true`) accepting `{ "snapshot": RollbackSnapshot, "dry_run"?: bool, "confirm_destructive"?: bool }`:

| Tool | `RollbackSnapshot` Behavior | Compensating Restore (`guap/rollback`) |
| :--- | :--- | :--- |
| **`robocopy2rust_profiles`** (`save`/`delete`) | Captures prior profile entry, `profiles_file_existed`, and `store_dir_existed` | Restores overwritten/deleted profile in `profiles.json` or removes newly created profile (pruning empty `profiles.json`/`store_dir` if newly created) |
| **`robocopy2rust_report`** | Captures pre-existing file bytes (up to `4 MiB` `MAX_ROLLBACK_FILE_BYTES`) across single output or `all` bundle (`.html`, `.json`, `.md`, and custody sidecar) and `bundle_dir_existed` | Restores overwritten report files or removes newly created files and empty created bundle directory |
| **`robocopy2rust_run`** | Emits explicit **`RollbackSnapshot::non_restorable`** (`restorable: false`) | Rejected by `guap/rollback` with `-32602` (`Invalid params`) |

`guap/rollback` enforces `PolicyGate` identically to mutating tools: blocked under `ReadOnlyOnly` or `forensic_lock` (`-32003`), requires `dry_run: true` under `DryRunOnly` (`-32003`), requires `confirm_destructive: true` (unless `dry_run: true`) under `AllowMutating` (`-32003`), and validates `protected_roots` before touching disk.

---

## Recommended Safe AI Agent Workflow

1. Call **`robocopy2rust_environment`** to verify `robocopy_available: true` on the host.
2. Call **`robocopy2rust_presets`** or **`robocopy2rust_build_command`** to assemble and validate flags (check `findings` for `Error` or `Warning` diagnostics).
3. Call **`robocopy2rust_dry_run`** to inspect exact `summary` counts and planned `file_actions` without touching destination files.
4. Present any destructive deletions (`*EXTRA File` / `/MIR` / `/PURGE` / `/MOVE`) to the human user for explicit approval.
5. Only after approval, call **`robocopy2rust_run`** (setting `confirm_destructive: true` if destructive) and verify exit code via **`robocopy2rust_decode_exit_code`**.
6. Persist an audit trail via **`robocopy2rust_report`** (`format: "all"`).

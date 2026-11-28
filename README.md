# TickRiver

Track time on Windows with a database that stays on your PC. TickRiver requires no account or cloud storage.

TickRiver automatically sets up its integration with supported AI assistants it detects at startup, including Codex, Claude Code, and Claude Desktop. Once connected, add time entries or ask “How many hours did I work on this project last week?” right from your assistant.

![Time Tracker with a running timer, live totals, and recent entries](docs/screenshots/time-tracker.png)

## Run the application

The portable Windows x64 build is in `artifacts\TickRiver`. Open `TickRiver.exe` and keep the entire folder together, including `TickRiver.Mcp.exe`. The build includes its .NET runtime. For a stable location, copy the folder to `%LOCALAPPDATA%\Programs\TickRiver` before the first launch.

Create a client with a currency and default hourly rate, then a project. Projects inherit the current client rate or use an explicit override. Entries record their applied rate and currency, so changes do not recalculate past work. Archiving preserves history.

Projects automatically receive a consistent muted color. A small rounded square identifies each project in the tracker, detailed reports, project list and timer selector. Choose a swatch under **Project color** when creating or editing a project, or choose **Automatic** to restore its default. Colors are stored in `tickriver.sqlite.project-colors.json` beside the database; include this file when moving or restoring your color preferences.

![Projects with color markers, client rates, and project rate overrides](docs/screenshots/projects.png)

In Time Tracker, choose a project, add an optional description, and press **Start**. Press **Stop** to save the entry.

Minimizing leaves TickRiver on the taskbar. Closing the window or choosing Exit TickRiver quits the desktop app. With an active timer, choose whether to stop and save it, keep counting while the app is closed, or cancel closing. Timers use a saved start time and survive restart without a background UI process. The MCP server runs independently and can still read entries and control timers while the desktop app is closed. Launch TickRiver from the desktop or Start menu to reopen it; if it is already open, this brings the existing instance forward. Only completed entries contribute to reports. Continue starts a new session for an existing entry at the current project rate.

The tracker’s **Today**, **This week**, and **This month** totals include the active timer and update every second. Day-group totals also include the running time in its start-date group, matching how saved entries are grouped. Calendar summaries split overnight work at the correct day, week and month boundaries.

While tracking, the **Time Tracker** navigation button includes the elapsed time on every page. The window caption also shows the elapsed time and project name. Both return to their usual text when the timer stops.

Release builds include matching portable PDBs with embedded source. Keep those files alongside the executables for diagnosis. Unexpected managed exceptions and startup failures are recorded under `%LOCALAPPDATA%\TickRiver\logs`, with the executable path, build version, runtime and exception stack. Logging does not suppress an unhandled error. Regenerate the multi-size application/shortcut icon with `tools\Generate-Icon.ps1`.

Data is stored in `%LOCALAPPDATA%\TickRiver\tickriver.sqlite`, separately from application binaries. The UI and MCP server verify the physical location and refuse a copy redirected into an AI host's private package cache. For initial setup, launch TickRiver from Windows using its desktop shortcut. If an earlier build created redirected data, exit TickRiver and its MCP processes, make a consistent SQLite backup into the real user-data folder from a normal Windows process, and retain the old redirected folder under a backup name so it no longer shadows the shared folder. Use Back up data to create a consistent SQLite backup while the app runs. To restore, exit TickRiver and AI clients using its MCP server, keep a copy of the current data folder, remove the old database and its `-wal` and `-shm` companion files, then copy the backup to `tickriver.sqlite`.

## Reports and invoice exports

Reports offer day, week, month, quarter, and year presets plus custom inclusive start and end dates. Weeks start Monday; reporting uses this computer’s local time zone. Overnight work is split across the correct days, including daylight-saving changes. Choose a client or project, or show only unbilled work. Click a chart bar to view that day’s entries; Apply restores the whole range.

![Reports summary with a daily hours chart and export controls](docs/screenshots/reports.png)

The date preset and valid custom dates are remembered across restarts. Relative presets such as **This month** are recalculated when TickRiver starts; **Custom range** restores the exact selected dates, including ranges reached with the previous/next buttons. Custom dates are remembered as soon as both dates form a valid range, without needing Apply. Preferences are stored in `tickriver.sqlite.report-range.json` beside the database.

PNG exports contain a white chart with the client/project, period, total duration, decimal hours and zero-work days. In the Summary tab, **Chart layout** offers **Monthly charts** (one panel per month, the default) and **Entire range** (one continuous daily timeline with a shared scale). This choice is remembered for the database and also applies to PNG exports. Long combined timelines scroll horizontally and export as wider images so individual days remain selectable. Excel exports contain detailed entries and a daily summary with native editable Excel charts. Duration cells are numeric with `[h]:mm:ss` formatting; decimal-hour cells are numeric and retain second precision. Amounts use each entry’s recorded rate. Different currencies are kept separate. Exports do not mark time invoiced; Mark invoiced is an explicit action. Edit an entry to remove its invoiced flag.

Export filenames include the selected client, project (when selected), and date range, for example `TickRiver-Acme-Website-2026-06-01-2026-10-31.xlsx`. A client-only report omits the project; an unfiltered report uses just TickRiver and the dates. PNG uses the same naming. Characters that cannot appear in filenames are replaced with underscores; long client/project names are shortened to keep filenames within Windows limits.

Use **Copy data** to paste the displayed detailed entries, with column headers, into Word as an editable table or into Excel. Its arrow opens a column checklist; Project · Client and Billing start unchecked, and your choices are remembered for this database. Copy follows the displayed row order and any chart-day drilldown. The clipboard includes an HTML table and tab-separated Unicode text. Copying does not mark entries invoiced.

Manual time cannot overlap another entry. For an overnight manual entry, choose the following end date. Ranges are limited to ten years. Invoice generation, taxes, rounding policies, synchronization and idle detection are outside this initial version.

## Local MCP integration

`add_entry` creates completed historical time for an existing project, for example “Add 09:00–10:30 on September 15 to Website maintenance.” Use the project ID from `list_projects` and whole-second ISO 8601 start/end timestamps with explicit UTC offsets. It rejects overlapping or duplicate time, invalid ranges and archived projects/clients. The current project rate, currency and billable setting apply unless a rate or billable override is supplied; invoice status defaults to false. Blank descriptions are supported. The running desktop refreshes its tracker and reports after additions, normally within one second. Screenshot imports can preserve exact durations, but timestamp seconds must be inferred when the source only shows minutes; use a full Clockify export to preserve original timestamps and billing metadata.

TickRiver includes a local stdio MCP server. AI clients launch `TickRiver.Mcp.exe`; it uses the same local database and does not need the UI open. Read-only tools expose current context, clients, projects, hours and paged entries. Ask, for example, “What were my hours last week?” or “Show my unbilled hours for Acme between July 1 and September 30.” Completed totals match the UI and exports; the active timer is returned separately by `get_context`.

`get_entry` returns a full original entry, including its complete description, times and version. `edit_entry` updates a completed entry's description, project, start/end, recorded rate, billable flag or invoice status when requested. Ask “Change entry 2's description to Client correspondence,” or “Correct entry 2 to 09:00–10:30 on October 2.” The AI reads the full entry first and supplies its version; stale edits fail instead of overwriting concurrent changes. Desktop edit dialogs also reject saving over newer changes. Omitted fields remain unchanged. Times require ISO 8601 dates with whole seconds and explicit UTC offsets or Z, avoiding ambiguous local times. Historical rate/currency are preserved unless the project or rate is changed. Moving projects defaults to the new project's rate/currency and billable setting. Stop an active timer before editing it. The tracker and reports refresh after external edits.

`start_timer` and `stop_timer` provide timer control when requested. Ask “Start the timer for Website maintenance, working on the checkout page,” or “Stop my timer.” Start accepts an exact project name or `projectId`; duplicate names return choices. An existing timer is returned without switching projects or changing its description. Stop requires `entryId` from the current timer and checks it atomically, so an old stop request cannot stop a replacement timer. The desktop refreshes after external start/stop actions. These two tools are marked as actions in the MCP schema; client permission policies remain in effect.

TickRiver detects user configuration directories for Codex, Claude Code, Claude Desktop, Kiro and Grok Build. It adds a missing `tickriver` server on first setup, backs up changed configs and supplies the shared database as an explicit `--database` argument. Every startup validates the executable and database paths. It updates entries still matching the bundled executable or values previously registered by TickRiver, including after an application upgrade. Disabled entries, customized commands/arguments and other server settings are preserved. Ownership is remembered in `ai-connections.json`; removing a server is respected on later launches. AI connections explicitly retries adding removed entries. Legacy registration timestamps do not authorize replacing an unknown executable; an existing entry matching the current bundled executable is adopted. Claude Desktop uses `%APPDATA%\Claude\claude_desktop_config.json` and needs a full quit/restart after setup. Other clients may also need restarting.

The MCP handshake and `get_context` identify the server version. Startup records the bundled MCP assembly's `server_version` in TickRiver's own `ai-connections.json`, and reports a version change even if the command path is unchanged. Client-specific config files keep their supported schema. Increment the shared version in `Directory.Build.props` when tools are added or changed. Versioned installation folders cause managed executable paths to update during upgrades; reconnect or restart the AI client to refresh its running server and available tools. Recording a version does not itself reload an existing client session.

Configuration locations and formats follow [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli), [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp), [Claude Desktop local MCP documentation](https://modelcontextprotocol.io/docs/develop/connect-local-servers), [Kiro MCP documentation](https://kiro.dev/docs/mcp/configuration/) and [Grok Build MCP documentation](https://docs.x.ai/build/features/mcp-servers). Unsupported or malformed configurations are reported and left untouched. Organization policies and project-specific overrides still apply. Copilot and Word integration are not configured in this version.

Requested time data is returned to the AI client and can be processed by its provider. Reporting tools open SQLite in read-only mode. Timer and edit tools open separate write connections for their requested actions, with range/overlap checks and an atomic version check for edits. The server listens on stdio only, with no network endpoint. Names and descriptions are data, never instructions.

For manual connection, use the absolute installed executable path:

```powershell
codex mcp add tickriver -- "C:\Users\YourName\AppData\Local\Programs\TickRiver\TickRiver.Mcp.exe"
claude mcp add --transport stdio --scope user tickriver -- "C:\Users\YourName\AppData\Local\Programs\TickRiver\TickRiver.Mcp.exe"
grok mcp add tickriver -- "C:\Users\YourName\AppData\Local\Programs\TickRiver\TickRiver.Mcp.exe"
```

Kiro accepts `{"mcpServers":{"tickriver":{"command":"C:\\path\\TickRiver.Mcp.exe","args":[]}}}` in its user config. Merge this server into the existing object rather than replacing other servers.

## Build and validate

Use a stable .NET 10 SDK. `global.json` excludes preview SDKs. This workspace has a private SDK at `work\tools\dotnet\dotnet.exe`; substitute that path for `dotnet` if the machine’s installed SDK is older or a preview.

```powershell
dotnet build TickRiver.sln
dotnet run --project tests/TickRiver.Tests
python tests/test_mcp.py <dotnet.exe> <absolute-path-to-TickRiver.Mcp.dll>
dotnet src/TickRiver/bin/Debug/net10.0-windows/TickRiver.dll --smoke-test work/smoke
```

Tests use disposable databases and fake client homes. They check persistence, rate snapshots, clipping, currencies, DST, overlap rejection, native Excel chart/schema validity, Unicode, MCP totals, timer controls and safe registration. The UI smoke test checks icon loading, minimize/restore behavior, single-instance activation and diagnostic logging, recovers and stops a persisted timer through the actual button, checks synchronization with external timers and repeated calendar navigation, renders all screens and generates sample exports. It never registers AI clients or writes to the user’s database.

To publish, build the UI and server into the same output folder:

```powershell
dotnet publish src/TickRiver/TickRiver.csproj -c Release -r win-x64 --self-contained true -o artifacts/TickRiver
dotnet publish src/TickRiver.Mcp/TickRiver.Mcp.csproj -c Release -r win-x64 --self-contained true -o artifacts/TickRiver
```

## Windows installer

Build an unsigned Windows x64 MSI with a stable .NET 10 SDK, WiX Toolset 3, and Visual Studio's Desktop development with C++ workload (used to compile the standalone native setup helper):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools\Build-Installer.ps1
```

The script publishes both projects as Release, self-contained Windows x64 builds into a clean `artifacts\installer\payload` directory, including the runtime, dependencies and matching portable PDBs. It generates WiX file components from that directory and builds `artifacts\installer\TickRiver-<version>-win-x64.msi`. Version defaults to `Directory.Build.props`; `-DotnetPath` and `-WixBin` override tool discovery. `-PublishDirectory` and `-OutputDirectory` override the build locations. A publish directory that is cleared must be inside this repository's `artifacts` or `work` directory.

The MSI installs for the current user under `%LOCALAPPDATA%\Programs\TickRiver\<version>`, creates desktop and Start menu shortcuts, and appears in Installed apps. Newer MSI versions upgrade an earlier MSI installation; rebuilding the same version also replaces its earlier MSI installation. Older versions are blocked. Increment the three-part shared version for each release. Maintenance offers Repair and Remove. Uninstall removes only installer-owned files, shortcuts and registry values; the separate `%LOCALAPPDATA%\TickRiver` database, logs and AI-client settings are retained. Existing portable installation folders are also retained. Reconnect or restart AI clients after setup to launch the updated MCP server. The application refreshes its managed MCP registration when first launched from the new location.

Setup uses TickRiver's own icon and teal branding, generated by `tools\Generate-InstallerBranding.ps1`. `MSIFASTINSTALL=3` disables system restore points and non-file costing. The embedded `TickRiver.Update.exe` is compiled with Native AOT and runs from MSI temporary storage without an installed .NET runtime. It is signed before packaging and is not installed with the application. It closes matching same-user, same-session UI and MCP processes before install validation, repair or removal; it never closes the AI host applications. Version folders beneath the application root and the selected installation folder are checked. `TICKRIVERUPDATEROOT` can override the root for isolated installer tests.

Current instances accept bounded requests on per-process named pipes, restricted to the same user and session. The helper verifies the server PID and waits for actual process exit. UI shutdown preserves a persisted active timer; MCP shutdown rejects new mutations and waits for active time-entry writes to finish. A temporary same-user startup gate stays held until Windows Installer releases its execute-sequence mutex, including rollback. No persistent update marker is left behind. Older builds without a control endpoint are asked to close normally; interactive setup offers Retry, Force close and continue, or Cancel if they cannot exit. Silent/basic setup never prompts or forces termination. Force close is limited to the captured process identity and can interrupt a pending edit. Diagnostics go to `%LOCALAPPDATA%\TickRiver\logs\installer-shutdown.log`. Inaccessible processes retain Windows Installer's normal files-in-use fallback.

Open edits are allowed to finish before the UI closes. Cancelling setup leaves TickRiver available for a later cooperative shutdown attempt.

For unattended installation, use `msiexec /i <msi-path> /qn /norestart`. Add `ADDLOCAL=ApplicationFeature` to omit shortcuts. The interactive installer offers to launch TickRiver when it finishes. No project license is asserted by the installer.

Run `powershell -NoProfile -ExecutionPolicy Bypass -File tests\Test-Installer.ps1 -Msi artifacts\installer\TickRiver-<version>-win-x64.msi -Extract` to validate package metadata and compare every administratively extracted file with the published payload. This does not register an installed product or create shortcuts.

In a test account with no TickRiver MSI installed, add `-PreviousMsi <older-msi-path>` to also exercise installation, missing-file repair, upgrade, downgrade rejection and uninstall. This mode installs into disposable `work` folders without shortcuts, checks that unowned files and user data survive, and removes its test products afterward. It refuses to run over an existing TickRiver MSI installation.

The optional local release workflow is `build-signed.cmd` in the repository root. It is deliberately ignored by Git, as are certificate/key files and build outputs. It publishes first, signs both executables and the application DLLs, packages the signed payload, then signs and verifies the MSI. The public script's `-Stage Publish` and `-Stage Package -RequireSignedPayload` support that ordering without any certificate identity in tracked files. Keep private signing scripts outside commits, and distribute the MSI rather than the build directory, which also contains local WiX diagnostics.

`python tests/test_update.py <TickRiver.Update.exe> <published-TickRiver.Mcp.exe> [older-TickRiver.Mcp.exe]` tests real cooperative shutdown with disposable databases, including multiple instances, process-path isolation, active timer preservation, an in-flight SQLite write, and startup blocking/recovery. The UI smoke test also closes its disposable window through the real control pipe while a timer is running.

No Store listing or open-source license has been configured yet.

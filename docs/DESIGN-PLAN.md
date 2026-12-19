# Export All Buffers — implementation plan (backup clone only)

Stock install untouched: Microsoft.WindowsTerminal 1.25.3131.0 (MSIX).
Clone: D:\wt-backup-export-all\terminal @ tag v1.25.3131.0 (detached HEAD f88b209).

## Feature
New action `exportAllBuffers` sibling to `exportBuffer`:
- Walks EVERY tab in _tabs and EVERY pane (leaf TermControl) in each tab.
- One .txt file per pane (per chat session pane). Single-pane tabs => one file per tab.
- Filename: <NNN>-<clean tab title>[-pane-<M>].txt ; de-duplicated; never overwrites existing files (suffix -1, -2...).
- Optional arg `path` = destination FOLDER. Empty => folder picker (Downloads default, same pattern as _ExportTab).
- Env vars expanded in path arg, same as _ExportTab.
- Files written with til::io::write_utf8_string_to_file_atomic + til::u16u8(control.ReadEntireBuffer()) — identical to existing export.
- Non-terminal panes (settings/markdown/scratchpad) skipped. Empty buffers still written (0-byte ok) — consistent w/ single export.
- Usable via: command palette "Export all buffers...", keybinding in settings.json, settings UI automatically (action lists are macro-driven).

## Files to change (mirror ExportBuffer everywhere)
1. src/cascadia/TerminalSettingsModel/AllShortcutActions.h
   - add ON_ALL_ACTIONS(ExportAllBuffers) after ExportBuffer (enum appends — NOTE: shifts later enum values; fine for side-by-side dev build, internal only)
   - add ON_ALL_ACTIONS_WITH_ARGS(ExportAllBuffers)
2. src/cascadia/TerminalSettingsModel/ActionArgs.idl — ExportAllBuffersArgs(String path), default ctor too (check pattern: ExportBufferArgs only has (String path) ctor; BASIC_FACTORY + default? verify)
3. src/cascadia/TerminalSettingsModel/ActionArgs.h
   - EXPORT_ALL_BUFFERS_ARGS macro X(hstring, Path, "path", false, FilePath, L"")
   - ACTION_ARGS_STRUCT(ExportAllBuffersArgs, ...)
   - BASIC_FACTORY(ExportAllBuffersArgs)
   - #include "ExportAllBuffersArgs.g.h"
4. src/cascadia/TerminalSettingsModel/ActionArgs.cpp
   - #include "ExportAllBuffersArgs.g.cpp"
   - GenerateName(): "Export all buffers" / "Export all buffers to {path}"
5. src/cascadia/TerminalSettingsModel/ActionAndArgs.cpp — ExportAllBuffersKey{ "exportAllBuffers" }
6. src/cascadia/TerminalSettingsModel/ActionMap.cpp
   - { ShortcutAction::ExportAllBuffers, USES_RESOURCE(L"ExportAllBuffers") }
   - case ExportAllBuffers: return winrt::make<ExportAllBuffersArgs>();
7. Resources en-US (SettingsModel): ExportAllBuffers, ExportAllBuffersCommandKey, ExportAllBuffersToPathCommandKey
   (other locales fall back to en-US — do NOT edit all locales)
8. src/cascadia/TerminalApp/TerminalPage.h — safe_void_coroutine _ExportAllTabs(winrt::hstring folderPath);
   (_HandleExportAllBuffers auto-declared via DECLARE_ACTION_HANDLER macro over ALL_SHORTCUT_ACTIONS)
9. src/cascadia/TerminalApp/AppActionHandlers.cpp — _HandleExportAllBuffers -> _ExportAllTabs(path from args or L"")
10. src/cascadia/TerminalApp/TabManagement.cpp — implement _ExportAllTabs:
    - expand env vars if path given; else OpenFilePicker w/ FOS_PICKFOLDERS (pattern from Profiles_Base.cpp), default Downloads, own client GUID.
    - snapshot tabs first (vector<Tab> from _tabs) to survive picker.
    - for each tab index i, each pane: WalkTree via tabImpl->GetRootPane(); control = pane->GetTerminalControl(); skip null (non-terminal).
    - base name from tab.Title() cleaned; empty -> "tab"; pane suffix only when tab has >1 terminal pane: -pane-<n> (n = per-tab terminal pane counter, 1-based).
    - dedupe: unordered_set of used names + filesystem exists() check; suffix -2, -3...
    - write each file; count exported/skipped; log via til::trace? Keep simple: failures count + CATCH_LOG per file, continue.
11. doc/cascadia/profiles.schema.json — optional: add exportAllBuffers string + ExportAllBuffersAction def (mirror ExportBufferAction). Do it: cheap, keeps schema honest.
12. src/cascadia/TerminalSettingsModel/defaults.json — DO NOT add default keybinding (avoid clashing). Palette entry comes from action name resource automatically. Maybe add non-bound command entry { "command": "exportAllBuffers", "id": "Terminal.ExportAllBuffers" } next to ExportBuffer for palette discoverability. (Check how ExportBuffer appears in palette: defaults.json entry without keys.)
    - CAUTION: defaults.json is also what the STOCK settings merge uses — irrelevant, this build only.

## Build (side-by-side, NEVER replaces stock MSIX)
- Toolset: VS2026 (18) Professional at D:\Program Files\Microsoft Visual Studio\18\Professional, MSVC 14.50, SDKs 10.0.26100.0 present. common.build.pre.props maps VS>=18 -> v145. 
- Build via tools\OpenConsole.psm1: Import-Module; Set-MsBuildDevEnvironment; Invoke-OpenConsoleBuild (Debug x64) — or msbuild OpenConsole.slnx /t:Terminal\CascadiaPackage per doc/building.md.
- Deploy ONLY as dev package WindowsTerminalDev (loose layout register) per doc, OR just run built WindowsTerminal.exe from bin? Doc says cannot launch WindowsTerminal.exe directly; use loose-layout Add-AppxPackage -Register (WindowsTerminalDev_0.0.1.0_x64__8wekyb3d8bbwe). That coexists with stock Microsoft.WindowsTerminal (different package family). No uninstall/overwrite of stock.
- Before ANY deploy step: stop and ask user. Deploy is opt-in.

## Verify
- Build succeeds (CascadiaPackage msix or loose layout).
- Launch dev build side-by-side, open 2 tabs / split pane, run "Export all buffers" from palette, confirm N .txt files, contents match each pane buffer, no stock WT files changed.
- Existing Export text still works.

# Stratagem Helper

Windows tray app (WinForms, .NET 10, C#) that calls in Helldivers 2 stratagems with one key, a mouse button, a
foot pedal or voice, instead of holding the menu key and tapping arrow codes. Accessibility tool (RSI, one-handed
play). It never touches the game process: it reads the screen (OCR) and sends hardware scan-code key presses.

Repo: `gfyans/Helldivers-2-Stratagem-Helper`. Website: `docs/` (GitHub Pages, `docs/index.html`).

## Build and test

```powershell
dotnet build StratagemHelper/StratagemHelper.csproj
dotnet build tools/OcrTest/OcrTest.csproj
dotnet run --project tools/OcrTest --no-build -- --voice   # voice phrases + real recogniser grammar, stats maths
dotnet run --project tools/OcrTest --no-build -- --keys    # one-touch key events, bindings, settings normalisation
dotnet run --project tools/OcrTest --no-build -- <capture.png>   # run MenuReader on a saved screen capture
```

- There is no unit-test project. `tools/OcrTest` compiles the app's own source files (linked in its csproj) and
  is the test harness, screenshot tool and OCR trainer. A new app `.cs` file that tests need must be added to its
  `<Compile Include>` list.
- `--keys` sends real keystrokes and can fail intermittently if anything else is typing; rerun before assuming
  a regression. Lines starting `FAIL` are failures; exit code is the failure count.
- `captures/` (gitignored, local only) holds full-screen game captures for OCR tests; make new ones with
  `tools/capture-on-ctrl.ps1`.
- Launching the Debug app repoints the "start with Windows" Run key at the Debug exe (see `Startup.cs`).

## Layout (all in `StratagemHelper/`)

| File | What it does |
| --- | --- |
| `Program.cs` | Single-instance mutex, `--tray` / `--restart` / `--updated` args, `Theme.Init`. |
| `MainForm.cs` | Main window + tray. Owns the loadout (slot combos), call-in logic (`OnSlotTriggered`, `OneTouch`), scanning (`DetectAsync` → `ApplyDetected`), voice wiring, overlay timer, updates. |
| `SettingsForm.cs` | Settings window, tabs: General, Controls, Call-ins, Stratagems, Updates. `Change(() => ...)` saves and raises `SettingsChanged`. |
| `Data.cs` | `Settings` (serialised to `settings.json`), `Stratagem`, `Storage` load/save + migration, built-in stratagem list. |
| `KeyboardHook.cs` | Global low-level keyboard/mouse hooks on their own thread: menu key + digit / scan / overlay hotkeys, one-touch bindings, push-to-talk, binding capture. Only acts while the game is foreground. |
| `Bindings.cs` | Binding ids (`K<vk>` keys, `S<scan>` physical keys, `M<n>` mouse buttons), display names, validation, `HeldKey`. |
| `InputSender.cs` | Sends arrow codes as scan codes via `SendInput`, optionally holding the menu key. |
| `MenuReader.cs` | Captures the menu region, Windows OCR for names, template-matches arrow glyphs for codes, fuzzy-matches names. Layout measured at 2560x1440, as fractions of screen height. |
| `Voice.cs` | Offline `System.Speech` grammar: "call in" + unambiguous name fragments or "slot N". |
| `LoadoutOverlay.cs` | Click-through always-on-top panel listing the loadout beside the game's menu. |
| `Theme.cs` | Dark "military terminal" look, custom controls (`HdButton`, `HdToggle`, `HdComboBox`, `HdBindBox`, `KeyBadge`...), High Contrast, text scaling. |
| `Updater.cs` | GitHub latest-release check, download, SHA-256 verify against GitHub's asset digest, swap exe. |
| `Stats.cs` | Keypresses saved per day (`stats.json`). |

## Key concepts

- **Slots**: `Settings.SlotCount` = 10. Slots are 1-based in call-in code (`_slotCodes[slot]`) and 0-based in
  arrays (`Settings.Slots[i]`). Slot 10 is the `0` key; use `Settings.SlotKey(slot)` for its label.
- The slot numbers are the app's own: the game has no number keys for stratagems. A scan fills slots in the
  menu's top-to-bottom order (`ApplyDetected`); `SkipSosBeacon` leaves the SOS Beacon out.
- **Menu key** defaults to left Ctrl; scan hotkey C, overlay hotkey V, all configurable. Default one-touch keys
  are Numpad 1-9 and 0 for slots 1-10 and Numpad . for scan. Settings files from before slot 10 keep Numpad 0
  as the scan and leave slot 10 unbound.
- `settings.json`, `stratagems.json` and `stats.json` live next to the exe (`AppContext.BaseDirectory`).
  `Storage.LoadSettings` pads arrays from older files; `Settings.Normalize` repairs invalid keys. Keep old
  settings files loading when changing the format.
- Hook callbacks run on the hook thread and must return fast; real work goes to the thread pool, UI updates
  through `BeginInvoke`.

## Conventions

- UI and user-facing text: plain, friendly British English, short sentences, no jargon. Headings are drawn in
  caps by the theme. En dash in key ranges ("1–9").
- Keep accessibility working: `AccessibleName` on controls, keyboard navigation, High Contrast, text sizes up
  to 200%.
- Privacy: nothing leaves the PC except the update check (generic User-Agent, no personal data).
- Commit messages: plain, imperative, no Claude / Co-Authored-By attribution.
- Don't add a BOM to the csproj (avoid PowerShell `Set-Content -Encoding UTF8`). Most `.cs` files already have one; keep whatever the file has.

## Releases

1. Commit the changes, then a separate commit `Version X.Y.Z` bumping `<Version>` in
   `StratagemHelper/StratagemHelper.csproj`. Push `main`.
2. Publish:
   `dotnet publish StratagemHelper/StratagemHelper.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:DebugType=none -o publish`
3. `gh release create vX.Y.Z publish/StratagemHelper.exe --target main --title vX.Y.Z --notes-file <notes>`.
   The asset must be named `StratagemHelper.exe` (the updater looks for that name).
4. Notes: one-line summary, `## Download` block (copied from the previous release with the tag updated),
   `## What's changed` with bold-lead bullets, issues link, `<sub>SHA-256: ...</sub>` in uppercase hex.

## Screenshots (`docs/images/`)

Made with `tools/OcrTest` built `-c Release`, run from its `bin/Release/net10.0-windows10.0.19041.0` folder:

- `main-window.png`: `OcrTest.exe --shot-main <out>` (uses demo `settings.json` / `stats.json` in that folder;
  shift stats dates to today first).
- `settings-general|controls|call-ins.png`: `SHOT_OUT=<out> SHOT_TAB=0|1|2 OcrTest.exe --form settings 1 0`.
- `loadout-overlay.png`: `OcrTest.exe --render-overlay captures/<menu capture>.png <tmp> 704x550`, then crop
  (64,30)-(704,550).

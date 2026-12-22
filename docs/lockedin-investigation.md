# Detailed Technical Investigation: `lockedin_desktop_app` (`v2.2.0`)

> **Scope & Evidence Basis:** All findings below are **Observed** from static REA analysis of the locally installed LockedIn AI Desktop application (`C:\Program Files\LockedIn\`, `package.json` version `2.2.0`).
>
> **Key REA Evidence IDs:**
> - `ev_a4bc5581867cb28d8a27c0915417b5c05820afbeb8ccb61d08054e8f8b0a2ccd` — `inspect_electron_fuses` on `LockedIn.exe`
> - `ev_1b4f35654940fa7c72d9d29a9e1c4adec2892fbdb886e51cc2797ada9bc2b850` — `inspect_pe_certificates` on `LockedIn.exe`
> - `ev_80671352ac3305ea5a4c77bd3e7e8e70117f0b37f9e31951fec6a772761aabdc` — `inspect_artifact` (`app.asar`, `457.7 MB`, `54,115` occurrences, `1` integrity contradiction)
> - `ev_4e2fc17ffece36733c8f4d2aec8d61e2ee4ca3941d255884c0799bf458b08901` — `extract_artifact` (`build/electron.js`, `build/hud-window.js`, `build/hudActivation.js`, `build/preload.js`, `build/cursor.js`, `lib/window_activation.node`, etc.)
> - `inspect_pe_imports` on `WinKeyServer.exe` and `robotjs.node`

---

## 1. Packaging, Signing, Electron Fuses & Architecture

- **Executable & Signing (`ev_1b4f3565...`):**
  - `LockedIn.exe` (`246,044,888` bytes, SHA-256 `5927b0f255215c5091f4f53159b5a7fce1505bb6a6822b768e8e1123faf32258`), Authenticode-signed by **`Cyber Gravity LLC`** (Dover, DE, US; DigiCert Trusted G4 Code Signing).
  - `package.json` sets `"description": "⠀"` (Unicode Braille Pattern Blank `U+2800`).
- **Electron Fuses (`ev_a4bc5581...`, offset `199287352`):**
  - All hardening fuses are **disabled / left at defaults**: `RunAsNode: enabled`, `EnableNodeCliInspectArguments: enabled`, `EnableNodeOptionsEnvironmentVariable: enabled`, `GrantFileProtocolExtraPrivileges: enabled`; `EnableEmbeddedAsarIntegrityValidation: disabled`, `OnlyLoadAppFromAsar: disabled`, `EnableCookieEncryption: disabled`.
- **Main Process & HUD Modules (`build/` — unminified, heavily commented JS):**
  - `build/electron.js` (`360 KB`, 93 `ipcMain` channels), `build/hud-window.js` (`41.8 KB`), `build/hudActivation.js` (`15.9 KB`), `build/cursor.js` (`5.2 KB`, area-selection overlay), `build/remoteInputMapping.js` (`8.0 KB`), `build/windowsZoomKeys.js` (`4.3 KB`), `build/quitWatchdog.js` (`1.7 KB`), `build/cpuHeatSampler.js` (`2.9 KB`).
  - Auto-updater (`app-update.yml`) points to S3 bucket `desktop-app-updates-lockedin-ai` (`ap-southeast-2`).

---

## 2. How Stealth Overlay & Screen-Share / Screenshot Exclusion Work

1. **Content Protection & Build-Gated Capture Exclusion (`build/electron.js`):**
   - Calls `win.setContentProtection(desired)` on the HUD and auxiliary windows, plus `win.setHiddenInMissionControl(desired)` on macOS.
   - Explicitly checks `WINDOWS_EXCLUDE_FROM_CAPTURE_BUILD = 19041` (Windows 10 2004+) to classify OS capture exclusion support as `'excluded'` (`>= 19041`) vs `'blacked_out'` (`< 19041`).
   - Uses `win.setAlwaysOnTop(true, 'screen-saver')`, `win.setSkipTaskbar(true)`, `win.setVisibleOnAllWorkspaces(true, { visibleOnFullScreen: true })` (macOS), and `app.dock.hide()` (`skipTransformProcessType: app.dock?.isVisible() === false`).
   - Supports live process-title changes via `set-process-name` (`process.title = processName.trim()`).

2. **Zero-Blur Focus Avoidance (`build/hudActivation.js` + `lib/window_activation.node`):**
   - Explicitly engineered against proctored coding platforms that log `blur` / `visibilitychange` as *"candidate left the tab"*:
   - **macOS (`lib/window_activation.node` Mach-O addon):** Calls private AppKit `_setPreventsActivation:YES` (`setPreventsActivation(hwnd, true)`) and patches `setCollectionBehavior:` (`keepPanelSpacesLikeWindow()`), allowing the HUD panel to accept **both clicks and typing** while Chrome remains the active app.
   - **Windows (`WS_EX_NOACTIVATE` via `focusable: false`):**
     - During a live session (`syncSession(win, true)`), sets `win.setFocusable(false)` so **buttons, scrolling, and dragging work without firing `blur` on the browser**.
     - When the user clicks a text box or presses `F2` (`allowKeyboard`), flips `win.setFocusable(true)` + `win.focus()` (which *does* blur the browser).
     - To work around Chromium's `HWNDMessageHandler::Deactivate` bug (where `setFocusable(false)` from the `screen-saver` band hands focus to the Windows Taskbar `Shell_TrayWnd`), `applyWinFocusable` temporarily drops `win.setAlwaysOnTop(false)`, calls `win.setFocusable(false)`, re-applies `win.setAlwaysOnTop(true, 'screen-saver')`, and calls `win.setSkipTaskbar(true)`.
   - **Area-Selection Overlay (`cursor.html` / `cursor.js`):** Created with `skipTaskbar: true, hiddenInMissionControl: true, alwaysOnTop: true` so region-screenshot selection (`start-selection`) never becomes the foreground window.

3. **Smart Per-Pixel Click-Through & Ghost Mode (`build/hud-window.js`):**
   - Runs a cursor polling stream (`startCursorStream`) toggling `setIgnoreMouseEvents` per-pixel so transparent areas pass clicks/scrolls to the interview page underneath, while interactive HUD controls capture clicks on hover.
   - **Ghost Mode (`F8` / `toggle-click-through`):** Forces `setIgnoreMouseEvents(true)` across the entire HUD so nothing can accidentally intercept mouse clicks.

---

## 3. Global Keyboard Hook (`WinKeyServer.exe`) & Remote Control (`@jitsi/robotjs`)

1. **Low-Level Keyboard Hook (`node-global-key-listener\bin\WinKeyServer.exe`):**
   - Imports `USER32.dll`: `SetWindowsHookExA`, `CallNextHookEx`, `UnhookWindowsHookEx`, `GetMessageA`, `TranslateMessage`, `DispatchMessageA`, `SendInput`.
   - Intercepts and swallows global hotkeys (e.g., `F7` capture full screen, `Ctrl+Shift+Y` continuous screenshot mode, `Ctrl+Shift+Q` maximize, `Ctrl+Shift+,` / `.` scroll code, `Ctrl+Shift+Alt+Arrow` document paging — explicitly noted so *"clicking into the document panel and back is mouse movement someone on the call can see"*).
   - Injects `VK_HELP` whenever swallowing a key while `Alt` or `Win` is held so releasing the modifier does not trigger the Start menu or menu bar. Falls back to Electron `globalShortcut` if `WinKeyServer.exe` fails.

2. **Remote Control Helper (`execute-remote-input` via `@jitsi/robotjs`):**
   - Unpacks `@jitsi/robotjs` (`robotjs.node`, importing `USER32.dll!SendInput`, `GetCursorPos`, `GetDC`, `GDI32.dll!BitBlt`).
   - Allows a remote helper ("helpee" / second operator) to **move the mouse and type directly on the candidate's shared screen** (`remoteInputMapping.js` maps fractional coordinates across multi-monitor DPI layouts).

3. **Screen Capture, Audio & Backend:**
   - `desktopCapturer` (`get-sources`, `capture-full-screen`, `capture-area`, `set-continuous-screenshot-mode`), `mic-check` + `start-audio-capture`, `clipboard-read-text` / `clipboard-write-text`, `@clerk/clerk-react`, `firebase`, and `socket.io-client`.

---

## 4. Browser-Only Detection Implications

- **Pointer Dead-Zone & Interior `mouseleave`:** Smart per-pixel passthrough in `hud-window.js` (when Ghost Mode `F8` is off) disables `setIgnoreMouseEvents` over opaque HUD panels, dropping `mousemove` events in the browser over that rectangle.
- **Swallowed Hotkey Pattern:** `WinKeyServer.exe` (`SetWindowsHookExA`) swallows `F7`, `Ctrl+Shift+Y`, `Ctrl+Shift+,`/`.`, and `Ctrl+Shift+Alt+Arrow`, leaving modifier-only `keydown`/`keyup` gaps in the browser.
- **Remote Input (`robotjs.node` `SendInput`):** Synthetic mouse teleports / zero-delay keystrokes (`setMouseDelay(0)`, `setKeyboardDelay(0)`) produce unnatural constant-velocity cursor paths or zero-variance inter-key timings.
- **`window.blur` on Text Input / `F2` (Windows):** Clicking a text box or pressing `F2` triggers `allowKeyboard` -> `setFocusable(true)` + `win.focus()`, firing `blur` on the browser while `visibilityState === "visible"`.

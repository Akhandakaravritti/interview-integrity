# Browser-Only Detection Signals (ParakeetAI & Natively)

> **Goal:** Translate observed desktop AI interview assistant mechanisms (**ParakeetAI `v3.10.124`** and **Natively `v3.3.2`**) into **browser-observable signals** for online assessments and technical interviews, while clearly separating what a browser **can** detect from what is **sandbox-isolated** by the OS.

---

## 1. How ParakeetAI Hides from Screen-Share, Screenshots & the Browser

### 1.1 Screen-Share & Screenshot Exclusion
- **Mechanism:** `mainWindow.setContentProtection(true)` (default `isPrivate: true`).
  - **Windows:** Calls `SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE)` (`0x11`), verified immediately via `parakeetai-native.win32-x64-msvc.node!readWindowDisplayAffinity` (`user32.dll!GetWindowDisplayAffinity`).
  - **macOS:** Sets `NSWindow.sharingType = NSWindowSharingNone (0)`.
- **Why Browser `getDisplayMedia()` / WebRTC Doesn't See It:**
  - The OS compositor (DWM on Windows 10 2004+ / WindowServer on macOS) strips `WDA_EXCLUDEFROMCAPTURE` / `NSWindowSharingNone` windows *before* framebuffers are handed to Chromium's `DesktopCapture` / `getDisplayMedia()` API.
  - **Important Exception (Display Mirroring):** Hardware/OS display mirroring (HDMI splitter, duplicated monitors, Miracast) bypasses capture exclusion on both OSes. Natively explicitly detects this (`display_mirror.rs`) and hides its window; ParakeetAI relies on `setContentProtection` alone.

### 1.2 Overlay Without Stealing Browser Focus
- **Transparent Click-Through (`usePointerPassThrough` in `renderer.js` + `main.js`):**
  - Window starts with `setIgnoreMouseEvents(true, { forward: true })`.
  - A `mousemove` listener (throttled every **40ms**) checks `e.target.matches("[data-transparent='true']")`. When the cursor enters a visible UI element, it calls `renderer/set-ignore-mouse-events(false)` so clicks land on ParakeetAI; when the cursor leaves (`mouseleave` or moves back over `[data-transparent='true']`), it restores `setIgnoreMouseEvents(true, { forward: true })`.
- **Non-Focusable Live-Call Mode (`renderer/set-is-window-focusable`):**
  - During an active call (`"live" === fo`), `setFocusable(false)` is active on Windows unless the user opens the chat input (`je === true`).
  - While `setFocusable(false)` is active, clicking ParakeetAI buttons (Answer, Scroll, Minimize) **does not fire `window.blur` or change `document.hasFocus()`** in the browser.
  - **Exception:** Opening ParakeetAI's chat input (`CommandOrControl+Shift+Space` or clicking chat) sets `setFocusable(true)` + `mainWindow.focus()`, which **does** trigger `blur` / loss of `document.hasFocus()` in the browser.
- **OS-Level Global Shortcuts (`globalShortcut.register`):**
  - ParakeetAI registers OS-level hotkeys (`Ctrl/Cmd+Enter`, `Ctrl/Cmd+Shift+Enter`, `Ctrl/Cmd+Alt+Enter`, `Ctrl/Cmd+H`, `Ctrl/Cmd+Shift+Space`, `Ctrl/Cmd+Arrow*`, `Ctrl/Cmd+Backspace`).
  - Because the OS intercepts these globally before they reach the foreground window, the browser **never receives `keydown`/`keyup` events** for those combinations.
- **Z-Order & Taskbar Hiding:**
  - `type: "toolbar"` (Windows) / `"panel"` (macOS), `skipTaskbar: true`, `hiddenInMissionControl: true`, `alwaysOnTop: true`, Windows **1000ms `setAlwaysOnTop(true, "screen-saver", 1)` loop**, macOS **2000ms `app.dock.hide()` poll**, and executable named `⠀.exe` (`U+2800` Braille blank).

---

## 2. All OS-Level Operations Performed by ParakeetAI (`v3.10.124`)

| Category | Exact Mechanism / API | Purpose |
| :--- | :--- | :--- |
| **Window Stealth** | `BrowserWindow` (`toolbar`/`panel`, `skipTaskbar`, `hiddenInMissionControl`), `setContentProtection(true)`, `user32!GetWindowDisplayAffinity`, `setAlwaysOnTop("screen-saver", 1)` (1000ms loop), `app.dock.hide()` (2000ms poll) | Invisible in screen-share, taskbar, Alt+Tab/Mission Control, Dock |
| **Process Disguise** | `⠀.exe` (`U+2800`), `app.setAppUserModelId("org.parakeetai.ParakeetAI")`, `utilityProcess` (`meeting-mic-monitor-process`) | Blank process name in casual Task Manager / taskbar views |
| **Mic & Meeting Detection** | `utilityProcess` (`mic-monitor-worker.js`) polling `getActiveAudioInputProcesses()` (`kernel32!OpenProcess`, `K32GetProcessImageFileNameW`) every 1000ms + `desktopCapturer.getSources({types: ["window"]})` | Detects Zoom, Teams, Slack, Discord, or browser tabs (`Google Meet`, `Zoom Web`, `Teams Web`) |
| **System Audio Loopback** | `ole32!CoCreateInstance` (WASAPI loopback via `OutputLoopbackCapture`) or `setDisplayMediaRequestHandler({audio: "loopback"})` | Captures interviewer's voice from system speakers |
| **Screen Capture** | `desktopCapturer.getSources({types: ["screen"]})` -> JPEG 85% (max `3840x2160`) | Captures coding problems / screen content on `Ctrl+Alt+Enter` |
| **Global Hotkeys** | Electron `globalShortcut.register(...)` | Controls overlay & triggers AI answers without focusing overlay |
| **Persistence & Updates** | `app.setLoginItemSettings({openAtLogin: true, args: ["--was-opened-at-login"]})`, tray icon, `powershell.exe` `Get-AuthenticodeSignature` | Auto-starts at login, stays in tray when `autoDetectMeetings` is enabled |
| **Clipboard & Auth** | `clipboard.writeText(...)`, `safeStorage.encryptStringAsync`, `parakeetai://` protocol handler | Copies AI answers, stores encrypted bypass token, NextAuth cookies |

---

## 3. What Can Be Detected Using ONLY a Browser?

> [!IMPORTANT]
> **Browser Sandbox Boundary:** A normal web page **cannot** enumerate OS processes (`⠀.exe`), inspect `HWND` display affinity (`WDA_EXCLUDEFROMCAPTURE`), read global shortcut registrations, or see `setContentProtection` windows in `getDisplayMedia()` video frames. Detection must rely on **behavioral, DOM/event-loop, audio/media, and timing side effects** observable inside the browser.

### High-Signal Browser-Observable Vectors

1. **Pointer / `mousemove` Geometric "Dead Zone" (Strongest Overlay Signal)**
   - **Why it happens:** ParakeetAI uses `setIgnoreMouseEvents(true, { forward: true })` and flips to `false` within 40ms whenever the cursor enters any non-`[data-transparent='true']` panel (`width - 24px` overlay anchored at `top-center` or dragged corner).
   - **Browser Signal:** Track `(clientX, clientY, timestamp)` on `mousemove` / `pointermove` + `mouseleave`. When a user moves the mouse across the top-center or corner region where an interactive overlay sits, `mousemove` events **suddenly stop** at the panel boundary and **jump/teleport** across the rectangle when exiting, or fire `mouseleave` inside the viewport without touching the browser edge.
   - **Bonus:** Clicking a button inside ParakeetAI (when `setIgnoreMouseEvents(false)` is active) produces a cursor pause inside a dead-zone without any browser `mousedown`/`click` event.

2. **Focus / `blur` Without Corresponding Tab Switch or Mouse Exit**
   - **Why it happens:**
     - Opening ParakeetAI's chat (`Ctrl+Shift+Space` or clicking chat) calls `setFocusable(true)` + `mainWindow.focus()`.
     - On Natively (`v3.3.2`), its overlay never steals focus, *unless* an external window or settings modal opens.
   - **Browser Signal:** `window.onblur` / `!document.hasFocus()` fires **while `document.visibilityState === "visible"`**, followed by rapid keystrokes or paste/typing outside the browser, and then `window.onfocus` returns without `visibilitychange`.

3. **Swallowed Global Shortcut Anomalies (`keydown` Gaps & `Ctrl`/`Cmd` Without Key)**
   - **Why it happens:** Electron's `globalShortcut.register("CommandOrControl+Enter")` (ParakeetAI) or `CGEventTap` / `WH_KEYBOARD_LL` (Natively) intercepts keys at the OS level before Chromium sees them.
   - **Browser Signal:** The user presses `Ctrl` / `Meta` / `Alt` (which *does* fire `keydown` for the modifier in the browser), followed by **no corresponding `Enter` / `Space` / `H` / `Arrow` `keydown`**, and `keyup` for the modifier—especially right after a question is spoken or a new coding problem loads.

4. **Speech-to-Answer Latency & Eye/Reading/Typing Cadence**
   - **Why it happens:** ParakeetAI's Auto-Answer (`Checking...` -> `Question detected` -> `Generating...`) and manual `Ctrl+Enter` stream answers from `/api/chat/withTranscript` in ~1–3 seconds.
   - **Browser Signal:**
     - Consistent **1.5–4 second pause** after an interviewer finishes a question (even complex/multi-part questions), followed by fluent, structured, non-hesitant verbal delivery or sudden burst-typing in a code editor.
     - **Clipboard/Paste & Synthetic Typing:** ParakeetAI has `renderer/write-clipboard` ("Copy" button on AI answers). Monitor `paste` events, sudden multi-line code insertions, or unnatural keystroke-interval variance (transcribing from an overlay).

5. **WebRTC / `getDisplayMedia()` Behavioral Checks**
   - **Why `getDisplayMedia()` alone fails:** `WDA_EXCLUDEFROMCAPTURE` / `NSWindowSharingNone` hides the overlay from screen capture.
   - **What *does* work in `getDisplayMedia()`:**
     - Requiring **Entire Screen** (`displaySurface === "monitor"`) instead of `"browser"` or `"window"` forces the user onto the same physical monitor where `screen-saver` Z-order overlays live (making pointer dead-zones and gaze-tracking much more reliable).
     - Checking `MediaStreamTrack.getSettings()` for `displaySurface` and `logicalSurface`, and flagging if the user refuses `"monitor"` share or switches to a secondary display.

6. **Loopback Companion Detection (Applies to Natively, NOT ParakeetAI `v3.10.124`)**
   - **Natively (`v3.3.2`)** uses a Manifest V3 browser extension (`natively-browser`) that injects Mozilla Readability into coding-problem tabs and sends DOM over `ws://127.0.0.1:<port>/ws` & `POST http://127.0.0.1:<port>/dom`.
   - **Browser Signal:** DOM mutation/selection/Readability-style cloning probes or CSP/Connect-src violation telemetry (if an extension injects into page context) — though MV3 content scripts run in an isolated world. ParakeetAI `v3.10.124` does **not** use a browser extension; it uses `desktopCapturer` screenshots (`Ctrl+Alt+Enter`) instead.

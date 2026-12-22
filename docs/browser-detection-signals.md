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

---

## 4. Cross-Tool Comparison: Browser Detection Coverage (ParakeetAI vs. Natively)

*(See [parakeet-vs-natively-comparison.md](parakeet-vs-natively-comparison.md) for the full OS/binary comparison.)*

| Browser-Observable Signal | Detects ParakeetAI (`v3.10.124`) | Detects Natively (`v3.3.2`) | Detects Final Round AI (`v3.0.16`) | Underlying Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Pointer `mousemove` / `pointermove` dead-zone & premature `mouseleave`** | **Yes (Strong)** | **Yes (Strong)** | **Yes (Strong)** | ParakeetAI & Natively use `setIgnoreMouseEvents(true, { forward: true })` and disable click-through on hover; Final Round AI's `cockpit-widget` is an interactive `screen-saver` Z-order overlay that blocks pointer events over its bounds. |
| **`window.blur` / `!document.hasFocus()` while `visibilityState === "visible"`** | **Yes (when chat opens)** | **Rarely** (only settings/modals) | **Yes (when interacting with `cockpit-widget`)** | ParakeetAI flips `setFocusable(true)` + `focus()` on `Ctrl/Cmd+Shift+Space` or chat click. Final Round AI uses `showInactive()` when appearing, but clicking/typing into `cockpit-widget` focuses it. Natively uses `CGEventTap` / `WH_KEYBOARD_LL` + `MA_NOACTIVATE`. |
| **Swallowed hotkey pattern (modifier `keydown` without target key)** | **Yes** | **Yes** | **Yes** | ParakeetAI uses `globalShortcut.register`; Natively uses `globalShortcut` + `CGEventTap`/`WH_KEYBOARD_LL`; Final Round AI uses `keyboard_monitor.node` (`SetWindowsHookExW`) for `Alt+A`/`Alt+C`/`Alt+S`/`Alt+Arrow*`. |
| **Sudden typing freeze during visible session (without `blur`)** | **Only during hotkey press** | **Yes (Strong)** | **Only during hotkey press** | When Natively's `CGEventTap` / `WH_KEYBOARD_LL` is active, *every* keystroke is swallowed at the OS layer while the browser still appears focused (`document.hasFocus() === true`). |
| **Clipboard `paste` / zero-latency multi-line code insertion** | **Yes** | **Yes** | **Yes** | All three provide clipboard copy (`clipboard.writeText(...)`) and structured code output. |
| **Speech-to-answer latency & cadence** | **Yes** | **Yes** | **Yes** | ParakeetAI streams via `/api/chat/withTranscript`; Natively via `LLMHelper`; Final Round AI via `RealtimeBackend` + `SileroVad`. |
| **`getDisplayMedia()` `displaySurface === "monitor"` enforcement** | **Partial** | **Partial** | **Partial** | None appear in `getDisplayMedia()` frames due to OS compositor exclusion (`WDA_EXCLUDEFROMCAPTURE` / `NSWindowSharingNone`), but enforcing `"monitor"` keeps the overlay over the assessment UI for pointer/gaze correlation. |
| **Loopback / MV3 extension DOM-extraction side effects** | **No** (uses `desktopCapturer`) | **Yes (Conditional)** | **No** (uses `desktopCapturer`) | Only Natively (`v3.3.2`) uses an MV3 extension (`natively-browser` on `127.0.0.1:4123..4134`). ParakeetAI (`Ctrl+Alt+Enter`) and Final Round AI (`Alt+S`) both use `desktopCapturer` screenshots. |

---

## 5. Detailed Browser-Side Detection Mechanics & Implementation Notes

### 5.1 Pointer Dead-Zone & Premature `mouseleave` Telemetry
- **How to measure in JS:**
  - Attach passive `pointermove` / `mousemove` listeners at `document` capture phase, logging `(clientX, clientY, performance.now())`.
  - Compute instantaneous velocity and segment intersections against expected overlay anchor zones (top-center, top-right, or user-dragged floating rectangles).
  - Flag **interior `mouseleave` events** where `event.clientX` and `event.clientY` are well inside `[20px, innerWidth - 20px] x [20px, innerHeight - 20px]` while `document.visibilityState === "visible"` and no native browser `<select>` / `<dialog>` / iframe boundary is present.
- **Why it catches both tools:** When `setIgnoreMouseEvents(false)` engages over an opaque overlay card, Chromium stops receiving `mousemove` and fires `mouseleave` as if the pointer left the viewport.

### 5.2 Modifier-Only `keydown` & Keystroke-Swallowing Sequences
- **How to measure in JS:**
  - Track `keydown` / `keyup` pairs for `Control`, `Meta`, `Alt`, and `Shift`.
  - Record sequences where a modifier is held (`keydown`) and released (`keyup`) with **zero non-modifier `keydown` events in between** (outside normal OS shortcuts like `Alt+Tab` which trigger `blur`), especially when correlated with:
    1. A coding problem finishing render, or
    2. An interviewer finishing a spoken question (via WebRTC audio-level/VAD tracking).
- **Natively-specific extension:** If a user engages Natively's `StealthKeyboardTap` (e.g., via `Ctrl+Shift+Space`), all subsequent typing is swallowed at the OS layer. While the browser cannot see the swallowed keys directly, the sequence `[modifier-only hotkey] -> [0 browser keydowns for 3-15s while document.hasFocus() remains true] -> [answer recited or pasted]` is a distinct behavioral signature.

### 5.3 Focus / Visibility Split (`blur` Without `visibilitychange`)
- **How to measure in JS:**
  - Listen to `window.blur`, `window.focus`, and `document.visibilitychange`.
  - Normal tab switching (`Ctrl+Tab`, clicking another browser tab, minimizing) triggers `visibilitychange` (`hidden`).
  - Clicking ParakeetAI's chat input (`setFocusable(true)` + `focus()`) or an auxiliary Natively modal triggers `window.blur` while `document.visibilityState === "visible"` remains true, often followed by rapid `focus` return without any `visibilitychange`.

### 5.4 WebRTC / `getDisplayMedia()` & Media-Device Checks
- **Enforce `displaySurface === "monitor"`:**
  - Inspect `track.getSettings().displaySurface` on the `MediaStreamTrack` returned by `navigator.mediaDevices.getDisplayMedia({ video: true })`. Reject `"browser"` or `"window"` shares if policy requires full-screen proctoring.
- **Why audio-device enumeration is limited:**
  - Both ParakeetAI (`OutputLoopbackCapture` / WASAPI) and Natively (`sck.rs` ScreenCaptureKit / `core_audio.rs` / WASAPI loopback) tap system audio **without creating a virtual microphone device** (unlike BlackHole/VB-Cable), so `navigator.mediaDevices.enumerateDevices()` will **not** show a suspicious virtual audio device.

### 5.5 Loopback / Extension Probing Caveats (Natively `127.0.0.1:4123..4134`)
- Natively's `PhoneMirrorService.ts` exposes `GET http://127.0.0.1:4123..4134/healthz` and `POST /dom` (`natively-browser/CONTRACT.md`).
- **Browser constraint:** Modern Chromium enforces **Private Network Access (PNA)** and **CORS** from HTTPS origins to `127.0.0.1`, blocking cross-origin `fetch()` reads unless the local server explicitly returns `Access-Control-Allow-Origin` and `Access-Control-Allow-Private-Network: true` (Natively's `/dom` only echoes `Access-Control-Allow-Origin` for `^chrome-extension://[a-p]{32}$`). Therefore, a standard web page should **not** rely on direct `fetch("http://127.0.0.1:4123/healthz")` as a reliable detector; focus instead on pointer dead-zones, focus/hotkey anomalies, paste/cadence heuristics, and DOM-access honeypots if applicable.

### 5.6 Final Round AI (`v3.0.16`) Specific Browser Notes
- **Swallowed `Alt+` Shortcuts:** `keyboard_monitor.node` (`SetWindowsHookExW`) intercepts `Alt+A` (toggle copilot), `Alt+C` (code panel), `Alt+S` (solve screen), `Alt+Arrow*` (8px/frame `IaMover`), and `Alt+=`/`-` (resize). In the browser, these appear as `Alt` modifier-only `keydown`/`keyup` pairs with no target key, often followed by a ~150ms+ pause + WebSocket upload/response when `Alt+S` runs `CaptureFullscreenUseCase`.
- **Interactive `cockpit-widget` vs. Click-Through `capture-halo-widget`:** `capture-halo-widget` is click-through, but `cockpit-widget` sits `alwaysOnTop("screen-saver")` and is interactive—hovering over `cockpit-widget` drops browser `mousemove` events (pointer dead-zone / interior `mouseleave`), and clicking/typing inside `cockpit-widget` triggers `window.blur` without `visibilitychange` (even though `showInactive()` avoids focus steal on initial appearance).
- **No Browser Extension:** Like ParakeetAI, Final Round AI `v3.0.16` uses `desktopCapturer` (`Alt+S`) rather than an injected browser extension.

---

## 6. Sandbox Boundaries & False-Positive Controls

- **Never rely on a single weak signal:** Legitimate users can trigger `blur` (OS notifications, Spotlight/Raycast, IME popups, password managers) or `mousemove` gaps (multi-monitor crossings, trackpad palm rejection).
- **Use a weighted composite score:** Combine (a) interior `mouseleave` / pointer dead-zone geometry, (b) `blur` without `visibilitychange`, (c) modifier-only hotkey spikes post-question, (d) clipboard `paste` / synthetic-typing bursts, and (e) response-latency cadence into a time-windowed risk score rather than hard-failing on one event.


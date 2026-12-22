# Detailed Technical Investigation: `parakeetai-desktop` (`v3.10.124`)

> **Scope & Evidence Basis:** All findings below are **Observed** from static REA analysis of the locally installed ParakeetAI Desktop application (`C:\Users\rsona\AppData\Local\Programs\parakeetai-desktop\`, `package.json` version `3.10.124`).
>
> **Key REA Evidence IDs:**
> - `ev_f9ca3353cdca417b766ff2cf875d5bb0a80a6dddac10e14faacd565babe07145` — `inspect_electron_fuses` on `⠀.exe`
> - `ev_9bed96251c3b02abc5eeffc51e0465dca3ce5b9427c5577b9e1e7fff52edc883` — `inspect_pe_certificates` on `⠀.exe`
> - `ev_654e39d666e3545611afc39c979e1ab0151ea40df1d6ccfe456bbe21cabe927d` — `inspect_pe_certificates` on `parakeetai-native.win32-x64-msvc.node`
> - `ev_5ad5d53b07e04dda255539cb6b387159077070bd8cecd8f796146eda39d40e94` — `inspect_artifact` (`app.asar`, `integrity_policy: "record-and-continue"`)
> - `ev_2900420f310ef0a96c630eee2bffc82b12e9159d3a3c7f60c1fc791a6b56a543` — `extract_artifact` (`app.asar` -> `targets/releases/parakeet/app_extracted`, 169 files)
> - `ev_8eb02557d951be146326b95ac84076d4eaa013df9455ecb139c30a021d76e3dd` — `analyze_javascript_application` on main JS entrypoints
> - `ev_6a93342aaf66696e9c50c97050d787f5cb311266805d8a290a603c13096e7062` — `inspect_native_exports` on `parakeetai-native.win32-x64-msvc.node`
> - `ev_f9eaf84778ffa6e617234b80840e1dcc7078108acef8b154dc3c819de4669c94` — `inspect_rust_binary` on `parakeetai-native.win32-x64-msvc.node`
> - `ev_95c4a3dbca2ef77428e40b5ed2e10b58af563db4bbaf2a4dd16948c491a4b63d` — `inspect_file_strings` on `parakeetai-native.win32-x64-msvc.node`

---

## 1. Packaging, Executable Disguise, Signing & Electron Fuses

- **Installation Layout (`C:\Users\rsona\AppData\Local\Programs\parakeetai-desktop\`):**
  - **Main Executable:** `⠀.exe` (`249,613,056` bytes, SHA-256 `e52a60a1e786bdd75d745710cc0e0af126c3319663a86e42456b2df90fff5b12`) — uses the Unicode **Braille Pattern Blank** (`U+2800`) as its executable filename, making the process name appear blank/invisible in casual Task Manager / taskbar views.
  - **Uninstaller:** `Uninstall ⠀.exe`.
  - **ASAR Bundle:** `resources\app.asar` (`23,020,816` bytes, SHA-256 `af903d75f68f71d3b676e3403c2f021a45121f0b829b959972fea40402f3f9c8`).
  - **Unpacked Native Addons (`resources\app.asar.unpacked\dist\main\`):** Ships all 4 platform `.node` binaries (`darwin-arm64`, `darwin-x64`, `win32-arm64-msvc`, `win32-x64-msvc`) even in the Windows installation.
  - **NSIS Installer (`resources\assets\installer.nsh`):** Grants `ALL APPLICATION PACKAGES (S-1-15-2-1)` read/execute ACLs via `icacls "$INSTDIR" /grant *S-1-15-2-1:(OI)(CI)(RX)` so Electron's sandboxed processes can read the install directory.
- **Code Signing (`inspect_pe_certificates`):**
  - Both `⠀.exe` and `parakeetai-native.win32-x64-msvc.node` (`1,400,064` bytes, SHA-256 `79813a923374d2116446082af4fc23bbc3a38bc2c7e979777c3e901eaea9241e`) are signed with PE Authenticode by `PARAKEETAI d.o.o.` (Ljubljana, SI) via `Microsoft ID Verified CS EOC CA 04`.
  - **ASAR Integrity Contradiction:** `parakeetai-native.win32-x64-msvc.node` was Authenticode-signed *after* `app.asar` packing (stripping the `15,616`-byte `IMAGE_DIRECTORY_ENTRY_SECURITY` table restores the ASAR-declared SHA-256 `3e4ed0219ae7d95d66e85e7b9babe686ffee779138b1620fa9fd0956a6ec54df`).
- **Electron Fuses (`inspect_electron_fuses` on `⠀.exe`, offset `202195064`):**
  - All hardening fuses are **disabled / left at defaults**:
    - `RunAsNode`: `enabled`
    - `EnableCookieEncryption`: `disabled`
    - `EnableNodeOptionsEnvironmentVariable`: `enabled`
    - `EnableNodeCliInspectArguments`: `enabled`
    - `EnableEmbeddedAsarIntegrityValidation`: `disabled`
    - `OnlyLoadAppFromAsar`: `disabled`
    - `GrantFileProtocolExtraPrivileges`: `enabled`
- **Multi-Brand Architecture (`dist/main/main.js` modules `38591`, `26279`):**
  - Built from a shared codebase supporting two brands: `parakeetai` (`org.parakeetai.ParakeetAI`, `www.parakeet-ai.com`, GitHub `parakeetai/parakeetai-desktop-releases`) and `codeboss` (`com.codeboss.CodeBoss`, `www.code-boss.com`, GitHub `parakeetai/codeboss-desktop-releases`).
  - Packaged Windows builds call `app.setAppUserModelId("org.parakeetai.ParakeetAI")` and append `--disable-features=CalculateNativeWinOcclusion`.

---

## 2. Stealth Windowing, Capture Exclusion & Input Handling

- **Overlay `BrowserWindow` Configuration (`dist/main/main.js` module `6586`):**
  - Created with `transparent: true`, `roundedCorners: false`, `hasShadow: false`, `alwaysOnTop: true`, `frame: false`, `resizable: false`, `skipTaskbar: true`, `hiddenInMissionControl: true`, `movable: false`, `type: isWindows ? "toolbar" : "panel"`.
  - **Windows Z-Order Loop:** Calls `setAlwaysOnTop(true, "screen-saver", 1)` and `webContents.setBackgroundThrottling(false)`, then re-enforces `setAlwaysOnTop(true, "screen-saver", 1)` on a **1000ms `setInterval`**.
  - **Full-Screen / All Workspaces:** Calls `setVisibleOnAllWorkspaces(true, { visibleOnFullScreen: true })` and sized to `workArea` minus a 12px margin (`applyWindowSizeAndMargin`, module `99918`).
  - **macOS Dock Hiding:** Calls `app.dock?.hide()` at launch, on focus, and via a **2000ms polling interval** (`module 30327`) that re-hides the dock if `app.dock.isVisible()` becomes true.
- **Click-Through & Non-Activating Focus (`modules 6586, 44100, 87085`):**
  - Starts with `setIgnoreMouseEvents(true, { forward: true })` so pointer events pass through transparent areas to the underlying interview/assessment app; toggled dynamically via `renderer/set-ignore-mouse-events`.
  - Focusability is toggled via `renderer/set-is-window-focusable` (`mainWindow.setFocusable(t)`; when `true`, re-applies `setSkipTaskbar(true)` and `focus()`, else `blur()`).
- **Private Mode & Display Affinity Verification (`modules 89800, 39470`):**
  - Defaults `isPrivate: true` in `settings.json`.
  - `setPrivateMode(enabled, source)` calls `mainWindow.setContentProtection(enabled)` and immediately verifies it on Windows via native `readWindowDisplayAffinity(mainWindow.getNativeWindowHandle())` (which imports `user32.dll!GetWindowDisplayAffinity`).
  - If `affinity === 17` (`WDA_EXCLUDEFROMCAPTURE`, `0x11`) disagrees with `isContentProtected()` (excluding `WDA_MONITOR = 1` on Windows builds `< 19041`), it logs `private_mode.display_affinity_mismatch` to Sentry.
- **Global Shortcuts (`modules 36501, 83034`):**
  - Uses Electron's `globalShortcut.register(...)` (not a raw `WH_KEYBOARD_LL` or `CGEventTap` hook):
    - **App-visible shortcuts:** `CommandOrControl+Shift+{Up,Down,Left,Right}` (move/reposition).
    - **Live-call shortcuts:** `CommandOrControl+Enter` (primary AI answer), `CommandOrControl+Shift+Enter` (secondary AI answer), `CommandOrControl+Alt+Enter` (add screenshot), `CommandOrControl+H` (hide), `CommandOrControl+Shift+Space` (chat/focus), `CommandOrControl+{Up,Down,Left,Right}` (scroll/navigate AI messages), `CommandOrControl+Backspace` (clear AI messages), `CommandOrControl+Shift+Backspace` (clear transcript).

---

## 3. Rust N-API Native Module (`parakeetai-native.win32-x64-msvc.node`)

Built with `napi-rs` (`napi 3.10.5`, inferred `rustc` commit `0ef1bc386059596dada8fb65b50425aab2ea637a`), exporting a single PE symbol `napi_register_module_v1` that registers 7 JS bindings (`module 83340`):
1. `AudioProcessor` — Native audio processing (16 kHz `AUDIO_CONFIG.sampleRate`), receives mic frames (`processMicAudio`, `flushMic`) and system audio (`pushSystemAudio`).
2. `OutputLoopbackCapture` — Native system audio loopback capture (uses `ole32.dll` COM / WASAPI on Windows).
3. `listOutputDevices()` — Enumerates audio output devices and identifies the default output device.
4. `getActiveAudioInputProcesses()` — Queries active microphone-using processes (`kernel32.dll!OpenProcess`, `K32GetProcessImageFileNameW` on Windows).
5. `readWindowDisplayAffinity(handle)` — Calls `user32.dll!GetWindowDisplayAffinity` to verify `WDA_EXCLUDEFROMCAPTURE` (`17`) and `remoteSession` state.
6. `readPrivacyAccess()` — Reads OS privacy permissions (used on macOS `>= 14.2` for mic/system audio).
7. `requestSystemAudioAccess()` — Requests macOS system audio capture permission.

---

## 4. Meeting Detection & Background Persistence

- **Mic Monitor Utility Process (`dist/main/mic-monitor-worker.js`, `modules 18925, 54654, 60768`):**
  - Forked via Electron `utilityProcess.fork(..., { serviceName: "meeting-mic-monitor-process" })`.
  - Polls `getActiveAudioInputProcesses()` every **1000ms** and emits `mic-update` diffs (`processes`, `newlyDetectedProcesses`, `noLongerDetectedProcesses`).
  - Exponential backoff restart (`min(300000, 2000 * 2^attempt)`) on crash.
- **Matched Meeting Apps (`module 59437`):**
  - Native apps: Zoom (`zoom.exe` / `us.zoom.xos`), Microsoft Teams (`ms-teams.exe`, `teams.exe` / `com.microsoft.teams*`), Slack, Webex, Discord, WhatsApp, Lark, Amazon Chime.
  - Browsers: Chrome, Firefox, Arc, Safari, Edge, Opera, Brave.
  - **Web Meeting Refinement (`module 66707`):** When a browser is detected using the mic, calls `desktopCapturer.getSources({ types: ["window"] })` and matches window titles against regexes for **Google Meet**, **Zoom (web)**, and **Microsoft Teams (web)**.
- **Auto-Launch & Tray Persistence (`modules 30327, 83924`):**
  - Packaged builds register `app.setLoginItemSettings({ openAtLogin: true, args: ["--was-opened-at-login"] })`.
  - When `autoDetectMeetings === "enabled"`, closing the main window or opening at login minimizes to the system tray (`Meeting Detect enabled`) rather than quitting.

---

## 5. Audio Capture, STT, Screenshot & AI Answer Pipeline

- **Audio Capture (`dist/renderer/pcm-framer.worklet.js`, `modules 44100, 9537, 40566`):**
  - Renderer uses an `AudioWorkletProcessor` (`pcm-framer`) framing 16 kHz audio into 10ms (`sampleRate / 100`) `Float32Array` chunks.
  - System audio is captured either via native `OutputLoopbackCapture` (`renderer/start-share-loopback` -> `main/share-loopback-audio`) or Electron `setDisplayMediaRequestHandler` with `audio: "loopback"` (`enableDisplayMediaLoopback`).
- **Speech-to-Text (`dist/renderer/renderer.js`):**
  - Connects via WebSocket to **Speechmatics Realtime** (`wss://eu2.rt.speechmatics.com/v2` / `wss://global.rt.speechmatics.com/v2`, `enhanced` model, speaker enrollment/labeling).
  - Also supports **OpenAI Realtime** WebRTC SDP exchange (`POST https://api.openai.com/v1/realtime/calls`).
- **Screen Capture (`module 73570`):**
  - `renderer/capture-screenshot` calls `desktopCapturer.getSources({ types: ["screen"] })`, resizes to at most `3840x2160`, encodes as **JPEG quality 85**, and returns a `data:image/jpeg;base64,...` data URL (with automatic 1x retry if thumbnail is empty).
- **AI Answer Streaming & Hedge Fetch (`module 21317`, `renderer.js`):**
  - Uses `renderer/hedge-fetch` (`startHedgeFetch`) in an isolated Electron session partition (`answer-hedge`) copying cookies from `defaultSession`, streaming chunks back via `main/hedge-fetch-chunk` with a 2000ms stagger queue.
  - Backend endpoints on `https://www.parakeet-ai.com`: `/api/chat`, `/api/chat/withTranscript`, `/api/call-screenshots/`, `/api/callSession/transcript`, `/api/trpc`, `/api/uploadthing`.
  - **Auto-Answer Mode:** Continuously monitors the live transcript and automatically triggers AI answer generation when a question is detected (`Checking...` -> `Question detected` -> `Generating...`).

---

## 6. Auth, Telemetry & Auto-Update

- **Auth & Protocol Deep Links (`modules 93155, 33181, 2510`):**
  - Registers `parakeetai://` protocol handler for `parakeetai://auth?payload=<base64>` and `parakeetai://session?payload=<base64>`.
  - Sets `HttpOnly; Secure; SameSite=None` NextAuth cookies (`__Secure-next-auth.session-token`, `next-auth.session-token`) on `defaultSession`.
  - Optional Vercel protection bypass token is encrypted at rest in `settings.json` via Electron `safeStorage.encryptStringAsync`.
- **Telemetry (`modules 91711, 5979, 7253` + renderer):**
  - Sentry (`o4511434168008704.ingest.de.sentry.io`) with PII scrubbing for `transcript`, `question`, `answer`, `prompt`, `resume` fields.
  - Mixpanel EU (`https://api-eu.mixpanel.com`).
- **Auto-Update (`modules 15295, 44677`):**
  - Uses `electron-updater` (`NsisUpdater` on Windows) pointing to GitHub `parakeetai/parakeetai-desktop-releases`.
  - Major/minor version bumps are marked `"forced"` and auto-install when the live call window closes (or when the API triggers `renderer/report-client-update-required`).
  - Windows installer signature verification shells out to `powershell.exe` running `Get-AuthenticodeSignature -LiteralPath $env:UPDATE_INSTALLER_PATH | ConvertTo-Json` and checks `SignerCertificate.Subject` against `PARAKEETAI d.o.o.`, falling back to installing unchecked if PowerShell fails/times out.

---

## 7. Comparison with Natively (`v3.3.2`) & Detection Surfaces

| Capability | ParakeetAI (`v3.10.124`) | Natively (`v3.3.2`) |
| :--- | :--- | :--- |
| **Executable / Process Disguise** | `⠀.exe` (Unicode `U+2800` Braille blank) | `com.apple.corespeechd` appId + `_LSSetApplicationInformationItem` `LSDisplayName` spoof |
| **Capture Exclusion** | Electron `setContentProtection(true)` + `GetWindowDisplayAffinity` verification | `setContentProtection` 500ms loop + foreign-window `NSWindowSharingNone` / `WDA_EXCLUDEFROMCAPTURE` sweep + display-mirror guard |
| **Non-Activating Overlay** | `setFocusable(t)`, `setIgnoreMouseEvents(true, {forward: true})`, 1000ms `setAlwaysOnTop("screen-saver", 1)` | `NSWindowStyleMaskNonactivatingPanel` + `_setPreventsActivation:` + `MA_NOACTIVATE` `HWND` subclassing |
| **Global Shortcuts** | Electron `globalShortcut.register` (OS-level) | `kCGSessionEventTap` (macOS) / `WH_KEYBOARD_LL` (Windows) swallowing keystrokes |
| **Meeting Detection** | 1000ms `utilityProcess` polling `getActiveAudioInputProcesses()` + `desktopCapturer` window title regexes | CoreAudio process objects / Windows Capability Access Manager + `CGWindowListCopyWindowInfo` / `EnumWindows` |
| **Browser Companion** | None observed in desktop ASAR | MV3 extension (`natively-browser`) over `ws://127.0.0.1:<port>/ws` & `/dom` |
| **Electron Fuses** | All unhardened (`RunAsNode`, `EnableNodeCliInspectArguments` enabled, ASAR integrity disabled) | Pending binary verification |

# Detailed Technical Investigation: `final-round-desktop` (`v3.0.16`)

> **Scope & Evidence Basis:** All findings below are **Observed** from static REA analysis of the locally installed Final Round AI Desktop application (`C:\Users\rsona\AppData\Local\Programs\final-round-desktop\`, `package.json` version `3.0.16`).
>
> **Key REA Evidence IDs:**
> - `ev_bf35527b3db41d3dbd937fcecada6cdbf4c3fa39dfb5a22296510753dab321d8` — `inspect_electron_fuses` on `finalround.exe`
> - `ev_05f3559781f7c2f2f8cd4986e4fad3ac7e72ea6301979b9d1c05e2b444b6c9db` — `inspect_pe_certificates` on `finalround.exe`
> - `ev_5ce151198e754da554cede7c7e11c9f28bc52242c7b91d7a1cbc9bb85e3eb284` — `inspect_artifact` (`app.asar`, `5,865` files, `0` integrity contradictions)
> - `ev_b09e653aab642bdfbf05cbc2b9d9c1d9a93fa30efc796cca4c8dc11cc80b4362` — `extract_artifact` (`package.json`, `out/main/index.mjs`, preloads)
> - `ev_0d1f8c81b4f079e76f85541721d6fc99984d129ad164dff6bb0e0e9e41a2ab5e` — `analyze_javascript_application` on `out/main/index.mjs`
> - `ev_bf31c166b4cd93e68cb8b1e6576770bced880950615074fefc8662e7212209ed` — `inspect_native_exports` on `keyboard_monitor.node`
> - `ev_6e35620a45527a2d0859fac61103184c25150e34a5c06862d3ada8cbb3a2b964` — `inspect_native_exports` on `audio_detect.node`
> - `inspect_pe_imports` on `keyboard_monitor.node`, `audio_detect.node`, `audio_capture.node`

---

## 1. Packaging, Signing, Electron Fuses & Multi-Window Architecture

- **Executable & Signing (`ev_05f35597...`):**
  - `finalround.exe` (`210,847,936` bytes, SHA-256 `a436f15edb0d46bc6b98595dc42c934bd6ff1ddb54d83f0666f8b19a10ec7543`), Authenticode-signed by `Final Round AI, Inc` (San Francisco, CA, US; DigiCert Trusted G4 Code Signing).
- **Electron Fuses (`ev_bf35527b...`, offset `175355440`):**
  - All hardening fuses are **disabled / left at defaults**: `RunAsNode: enabled`, `EnableNodeCliInspectArguments: enabled`, `EnableNodeOptionsEnvironmentVariable: enabled`, `GrantFileProtocolExtraPrivileges: enabled`; `EnableEmbeddedAsarIntegrityValidation: disabled`, `OnlyLoadAppFromAsar: disabled`, `EnableCookieEncryption: disabled`.
- **Application Layout (`out/main/index.mjs` — `734 KB`, 137 classes, 65 IPC Queries, 104 IPC Commands, 45 IPC Broadcasts):**
  - Uses a controller/service/use-case architecture (`IpcGateway`, `WindowRegistry`, `WidgetRegistry`) managing **7 distinct Electron renderer surfaces** (each with its own `out/preload/*.cjs` preload script):
    1. `main-window` (`1320x840` / `1110x720` onboarding / `366x494` minimized) — Dashboard, goals, resumes, playbooks, session history, settings.
    2. `cockpit-widget` (`InterviewAssistantWindow`) — The live interview copilot overlay (`Alt+A` toggle, `Alt+C` code panel, `Alt+S` solve screen).
    3. `audio-indicator-widget` (`AudioIndicatorWindow`) — Floating pill that appears when `AudioDetectionService` detects active mic/audio.
    4. `capture-halo-widget` (`CaptureHaloPresenter`) — Fullscreen click-through animated border flash (`1200ms + 600ms` grace) on manual screenshot capture.
    5. `interviewer-widget` (`InterviewerWindow`) — Hosts the **Tavus / Daily.co** WebRTC AI mock-interviewer (`760x480`, `autoplayPolicy: "no-user-gesture-required"`).
    6. `intro-widget` (`IntroWidgetWindow`) — Onboarding / intro floating widget (`100x100`, frameless, transparent).
    7. `recorder-widget` (`RecorderWindow`) — Local session recording surface.

---

## 2. Stealth Overlay & Screen-Capture Exclusion (`StealthService`)

Final Round AI centralizes all stealth and capture-evasion logic in **`StealthService`** (`out/main/index.mjs`, lines `20030–20215`) and **`StealthConfig`** (lines `4151–4173`):

1. **Default-On Content Protection (`setContentProtection`):**
   - `StealthConfig.defaultEnabled = true` (persisted via `electron-store` under `stealth.stealthEnabled`).
   - Hooks `app.on("browser-window-created", this.handleBrowserWindowCreated)` and immediately calls `window.setContentProtection(this.enabled)` on **every** created `BrowserWindow` before it is shown.
   - Maps to `SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE)` on Windows and `NSWindow.sharingType = NSWindowSharingNone` on macOS — omitting the overlay from `getDisplayMedia()`, Zoom/Meet/Teams screen shares, and OS screenshot APIs.

2. **500ms Idempotent Re-Application Loop + Visibility Transition Hooks:**
   - `StealthService.protectWindow(window)` attaches `show` and `restore` listeners to re-apply `window.setContentProtection(this.enabled)` on every visibility transition (explicitly citing Electron bugs `#45844` where `hide()` clears WDA on Windows, and `#39907` on Win11 build 22000).
   - `StealthService.startProtectionLoop()` runs a **500ms `setInterval`** (`StealthConfig.protectionInterval: 500`) across all registered windows so no newly created or reset window is exposed for more than 500ms.

3. **Always-On-Top, Workspaces, Taskbar & Mission Control Hiding:**
   - Overlay widgets are created via `createWidgetWindowOptions` / `createCaptureHaloWindowOptions` with:
     - `frame: false`, `transparent: true`, `hasShadow: false`, `roundedCorners: false`
     - `alwaysOnTop: true` + `window.setAlwaysOnTop(true, "screen-saver")`
     - `window.setVisibleOnAllWorkspaces(true, { visibleOnFullScreen: true })`
     - `skipTaskbar: true`, `hiddenInMissionControl: true`, `minimizable: false`, `maximizable: false`, `fullscreenable: false`
     - Shown via `window.showInactive()` so showing the overlay **does not steal OS focus** from the active browser/interview window.
   - On macOS, `StealthService.applyDockVisibility()` calls `app.dock.hide()` while stealth is enabled (removing it from Dock and `Cmd+Tab`).

4. **Self-Protection During Its Own Screenshots (`CaptureFullscreenUseCase`, lines `14665–14740`):**
   - Before calling `desktopCapturer.getSources({ types: ["screen"] })`, it **forces `w.setContentProtection(true)` on all open windows**, waits `CONTENT_PROTECTION_SETTLE_MS = 150` ms for the OS compositor to settle, encodes JPEG, and restores `previousProtectionEnabled` in `finally`.

---

## 3. Native Addons & OS-Level Operations (`resources\*.node`)

Final Round AI ships **3 custom C++/N-API native addons** in `resources\` (each exporting `napi_register_module_v1`):

1. **`keyboard_monitor.node` (`171,520` bytes) — Low-Level Keyboard Hook & Synthetic Input:**
   - Imports `USER32.dll`: `SetWindowsHookExW`, `CallNextHookEx`, `UnhookWindowsHookEx`, `GetAsyncKeyState`, `SendInput`, `GetMessageW`, `TranslateMessage`, `DispatchMessageW`, `PostThreadMessageW`.
   - Wrapped by `NativeKeyboardMonitor` (`out/main/index.mjs` line `16292`), exposing:
     - `registerShortcuts` / `unregisterShortcuts` — Intercepts and swallows global hotkeys at OS level before the browser sees them (falls back to Electron `globalShortcut` if native load fails).
     - `startListening` / `startRecording` / `startProbeTap` — Captures key events and records custom shortcut bindings.
     - `postSyntheticKey(keyCode, modifiers)` — Uses `SendInput` to inject synthetic keystrokes.
   - **Default Shortcuts (`DEFAULT_SHORTCUTS`):**
     - `Alt+A` (`TOGGLE_IA`), `Alt+C` (`TOGGLE_CODE_PANEL`), `Alt+S` (`SOLVE_SCREEN`), `Alt+Up/Down/Left/Right` (smooth `IaMover` 8px/frame animation), `Alt+=` / `Alt+-` (resize overlay).

2. **`audio_detect.node` (`147,968` bytes) — OS Audio/Meeting Detection:**
   - Imports `ole32.dll` (`CoInitializeEx`, `CoCreateInstance`, `CoUninitialize`).
   - Powers `AudioDetectionService`, which uses a debounced state-change pipeline (`AudioConfig.monitoring.debounceDelay`) to trigger `AudioIndicatorWindow` and `audio-detection:state:changed` when a meeting/call starts.

3. **`audio_capture.node` (`864,768` bytes) — Dual-Channel WASAPI Audio Capture:**
   - Imports `ole32.dll` (COM/WASAPI), `AVRT.dll` (`AvSetMmThreadCharacteristicsW`, `AvRevertMmThreadCharacteristics` for MMCSS real-time audio thread priority), and `WINMM.dll` (`timeGetTime`).
   - Powers `WindowsCaptureAdapter` / `MacOSCaptureAdapter` (`16 kHz`, mono, `pcm-s16le`, `bufferSize: 512`), paired with `SystemAudioSilenceWatchdog` (detects if system audio delivers zero frames).

---

## 4. Speech, Silero VAD, Realtime AI & Screen Analysis Pipeline

- **On-Device Voice Activity Detection (`SileroVad` + `VadGate` + `AvatarEchoGuard`):**
  - Loads **Silero VAD** ONNX model via `onnxruntime-node` (`intraOpNumThreads: 1`, `interOpNumThreads: 1`, warmed up with a silent frame at startup).
  - `AvatarEchoGuard` prevents the AI mock-interviewer's own audio (Tavus/Daily) from triggering speech/answer loops.
- **Realtime WebSocket Backend (`RealtimeBackend`):**
  - Streams monotonic sequence-numbered (`seq = [0, 0]`) audio frames over WebSocket to Final Round AI's backend (`https://prod-finalroundai.frai.pro` / `https://prod-finalroundai.geofrai.pro`) for live transcription and AI answer streaming (`speech:realtime-frame:received`, `speech:requestAnswer`).
- **Screen Analysis & Coding Problem Solver (`ScreenSocketAnalyser` + `ScreenService`):**
  - Triggered by `Alt+S` (`interview-assistant:solve-screen:requested`) or `screen:analyse`.
  - Captures fullscreen JPEG via `CaptureFullscreenUseCase`, hashes with SHA-256, mints a signed upload URL, uploads bytes via `putBytes` (falling back to legacy HTTP if the WebSocket drops), and streams the coding/screen solution back to `cockpit-widget`.
- **Session Recording & Cloud Upload (`SessionRecordingService`, `GcsResumableUploader`, `SpoolStore`):**
  - Spools recorded interview chunks to disk (`SpoolStore`) and uploads them to Google Cloud Storage (`https://storage.googleapis.com`) via resumable uploads.

---

## 5. Auth, Fingerprinting, Telemetry & Auto-Update

- **Authentication:** Clerk OAuth + PKCE (`https://${ClerkConfig.domain}/oauth/authorize`, `/oauth/token`, `/oauth/userinfo`, `*.clerk.accounts.dev`), `DeepLinkHandler`, and `EncryptedStorage` (`safeStorage`).
- **Device Fingerprinting & Telemetry:**
  - `@fingerprint/agent` (`^4.1.0`) for device fingerprinting (`device:getAppHeaders`).
  - `@sentry/electron` (`o4510662341033984.ingest.us.sentry.io`) for crash/error reporting.
  - `posthog-node` (`^5.24.11`) and `https://metrics.corgilabs.ai` (`*.corgilabs.ai`) for product analytics.
- **Auto-Updater:** `electron-updater` pointing to Cloudflare R2 (`https://releases.finalroundai.com` with `/latest`, `/rc`, `/dev` channels).
- **Diagnostics:** Includes `HttpMonitorService` (`http-monitor:list`, `http-monitor:request:appended`) and `NetworkDebugService`.

---

## 6. Browser-Only Detection Implications (Final Round AI vs. ParakeetAI vs. Natively)

| Stealth / Internal Mechanism | Final Round AI (`v3.0.16`) | ParakeetAI (`v3.10.124`) | Natively (`v3.3.2`) |
| :--- | :--- | :--- | :--- |
| **Screen-Share Exclusion** | `setContentProtection(true)` + **500ms loop** + `show`/`restore` hooks + `browser-window-created` hook | `setContentProtection(true)` + `GetWindowDisplayAffinity` verification | `setContentProtection` **500ms loop** + foreign-window `WDA_EXCLUDEFROMCAPTURE` / `NSWindowSharingNone` sweep |
| **Focus Avoidance** | `window.showInactive()`, `focusable: false` on halo/aux windows | `setFocusable(false)` in live call + `setIgnoreMouseEvents(true, {forward: true})` | `NSWindowStyleMaskNonactivatingPanel` + `MA_NOACTIVATE` `HWND` subclass |
| **Global Shortcuts** | Native `keyboard_monitor.node` (`SetWindowsHookExW` + `SendInput`) + `globalShortcut` fallback | Electron `globalShortcut.register` | `kCGSessionEventTap` (macOS) / `WH_KEYBOARD_LL` (Windows) |
| **Self-Screenshot Hiding** | Forces `setContentProtection(true)` + 150ms settle before `desktopCapturer` | `setContentProtection(true)` always active | `setContentProtection(true)` |
| **Audio / VAD** | `audio_capture.node` (WASAPI + MMCSS) + `audio_detect.node` + **Silero VAD (`onnxruntime-node`)** | `parakeetai-native` (`AudioProcessor`, `OutputLoopbackCapture`) + `pcm-framer.worklet.js` | Rust `cpal` + `webrtc-vad` + ScreenCaptureKit / WASAPI |
| **Process Disguise** | Standard `finalround.exe` + `app.dock.hide()` on macOS | `⠀.exe` (`U+2800` Braille blank) + `app.dock.hide()` 2000ms poll | `com.apple.corespeechd` appId + `_LSSetApplicationInformationItem` `LSDisplayName` spoof |

**Key Browser-Only Detection Notes for Final Round AI:**
- **Swallowed `Alt+` Shortcuts:** `Alt+A`, `Alt+C`, `Alt+S`, `Alt+Arrow*`, `Alt+=`/`-` are intercepted by `SetWindowsHookExW` (`keyboard_monitor.node`), so the browser sees `Alt` `keydown`/`keyup` without the accompanying key.
- **Pointer Dead-Zone on `cockpit-widget`:** Unlike `capture-halo-widget` (which is click-through), `cockpit-widget` is interactive and sits `alwaysOnTop("screen-saver")` — moving the cursor over it drops `mousemove` events in the underlying browser window.
- **No Browser Extension:** Like ParakeetAI `v3.10.124`, Final Round AI `v3.0.16` uses `desktopCapturer` (`Alt+S`) + WebSocket upload rather than an injected browser extension.

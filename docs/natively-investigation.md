# Detailed Technical Investigation: `natively-cluely-ai-assistant` (`v3.3.2`)

> **Scope & Evidence Basis:** All findings below are **Observed** from static source inspection of `targets/natively-cluely-ai-assistant` (cloned from `https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant`, `package.json` version `3.3.2`). Shipped binary verification via **REA** (`.dmg`, `.exe`, `app.asar`, `.node`) remains **Pending** and is tracked in [MEMORY.md](../MEMORY.md).

---

## 1. Packaging, Bundle Identity & Disguise

- **Build Identity (`package.json`):**
  - `name`: `"natively"`, `version`: `"3.3.2"`, `productName`: `"Natively"`
  - `build.appId`: `"com.apple.corespeechd"` — masquerades under an Apple system speech-daemon identifier.
  - `main`: `"dist-electron/electron/main.js"`
- **ASAR & Unpacked Native Payloads (`package.json` `build.asarUnpack`):**
  - Unpacks `**/*.node`, `**/*.dylib`, worker scripts (`whisperWorker.js`, `localEmbeddingWorker.js`, `localRerankerWorker.js`, `ggufRerankerWorker.js`, `routerWorker.js`, `deciderWorker.js`), and native/ML dependencies (`better-sqlite3`, `keytar`, `sqlite-vec`, `sharp`, `@huggingface/transformers`, `onnxruntime-node`, `node-llama-cpp`).
- **Production Signing (`electron-builder.signed.cjs`):**
  - Uses `hardenedRuntime: true`, `build/entitlements.mac.plist`, `build/entitlements.mac.inherit.plist`, and `notarize: true` via `xcrun notarytool` (`APPLE_KEYCHAIN_PROFILE`).
  - Builds `.zip` via `electron-builder` and rebuilds styled `.dmg` via `create-dmg` in `scripts/afterAllArtifactBuild.cjs` to avoid signature corruption.

---

## 2. Stealth Windowing & Screen-Capture Exclusion

### 2.1 Electron Main Process (`electron/main.ts`, `electron/SettingsWindowHelper.ts`)
- `isUndetectable` state is broadcast via `'undetectable-changed'` to all renderer windows.
- `setContentProtection(this.isUndetectable)` is applied across `windowHelper`, `settingsWindowHelper`, `modelSelectorWindowHelper`, `cropperWindowHelper`, and `notesWindowHelper`.
- **500ms Idempotent Re-Push Loop:** `electron/main.ts` runs a 500ms loop while undetectable mode is active because macOS activation-policy flips and late-created windows can silently reset `sharingType` / content protection.
- **Dock & Tray Hiding:** Hides the macOS Dock tile and Windows tray presence while undetectable.

### 2.2 macOS Native Window Stealth (`native-module/src/stealth_window.rs`)
`apply_stealth_to_window(handle: Buffer)` dereferences the `NSView` pointer from `BrowserWindow.getNativeWindowHandle()` to its `NSWindow` and applies:
- `setBecomesKeyOnlyIfNeeded: true` — clicks on buttons/surfaces do not promote the panel to key window, preserving the foreground app's key/frontmost state.
- `setHidesOnDeactivate: false` — keeps the overlay visible when another app activates.
- `setCollectionBehavior:` with `CAN_JOIN_ALL_SPACES (1 << 0) | FULL_SCREEN_AUXILIARY (1 << 8) | IGNORES_CYCLE (1 << 6)` — renders above fullscreen apps and across all Spaces while staying out of window-cycling.
- `NSWindowStyleMaskNonactivatingPanel (1 << 7)` — enforced via `setStyleMask:` if missing, plus private `_setPreventsActivation:` SPI to sync the WindowServer per-window tag bitmap.

### 2.3 Foreign / Auxiliary Window Capture Exclusion (`native-module/src/capture_exclusion.rs`)
Electron's `setContentProtection` only covers `BrowserWindow` instances; OS-spawned file pickers, `<select>` popups, tooltips, and context menus remain capturable by default.
- `set_foreign_windows_capture_excluded(excluded: bool, own_handles: Vec<Buffer>)`:
  - **macOS:** Iterates `[NSApp windows]` and unconditionally calls `-[NSWindow setSharingType: NSWindowSharingNone (0)]` on every non-`BrowserWindow` owned by the process.
  - **Windows:** Uses `EnumWindows` + `GetWindowThreadProcessId` and applies `SetWindowDisplayAffinity(..., WDA_EXCLUDEFROMCAPTURE)`. When restoring (`WDA_NONE`), intentionally skips hidden windows such as Chromium's hidden `Chrome_WidgetWin_0` to avoid DWM painting a blank white window.

### 2.4 Windows Non-Activating Click Delivery (`native-module/src/no_activate_window.rs`)
- `BrowserWindow.setFocusable(false)` causes Chromium to reply `MA_NOACTIVATEANDEAT` to `WM_MOUSEACTIVATE`, discarding clicks.
- `deliver_clicks_without_activation(handle: Buffer)` subclasses the `HWND` via `SetWindowLongPtrW(..., GWLP_WNDPROC, ...)` and intercepts `WM_MOUSEACTIVATE` to return `MA_NOACTIVATE`, allowing clicks without stealing foreground focus from the meeting/interview app.

### 2.5 Display Mirroring Guard (`native-module/src/display_mirror.rs`)
- Screen-capture exclusion (`setContentProtection` / `WDA_EXCLUDEFROMCAPTURE`) does **not** hide windows on hardware/OS display mirrors (projectors, duplicated monitors, Miracast).
- `get_display_mirror_state()` detects mirroring via:
  - **macOS:** `CGGetOnlineDisplayList` + `CGDisplayIsInMirrorSet`.
  - **Windows:** `QueryDisplayConfig(QDC_ONLY_ACTIVE_PATHS)` checking shared `source_id` on one adapter or overlapping `DesktopRect` across adapters (plus Miracast output technology flag).
- Paired with `electron/services/presentationMirrorGuard.ts` to hide windows when mirroring is active.

---

## 3. Live Process-Name Disguise (`native-module/src/process_name.rs`)

- **Mechanism:** On macOS, Activity Monitor's "Process Name" column reads LaunchServices `LSDisplayName`, which is mutable per running process.
- `set_process_display_name(name: String)` resolves private LaunchServices SPIs at runtime via `dlsym(RTLD_DEFAULT, ...)`:
  - `_LSGetCurrentApplicationASN`
  - `_LSSetApplicationInformationItem` (passing `kLSCurrentSessionID = -1`)
  - `_kLSDisplayNameKey`
- Allows switching the live Activity Monitor display name (e.g. to `"System Settings"` or `"Terminal"`) without modifying files on disk or breaking Developer ID code signing / notarization.

---

## 4. Stealth Keyboard Interception (`keyboard_tap.rs` & `keyboard_hook_windows.rs`)

- **macOS (`native-module/src/keyboard_tap.rs`):**
  - Uses a session-level `CGEventTap` (`kCGSessionEventTap`) on a dedicated worker thread (`CFRunLoopRun`), requiring macOS Accessibility trust.
  - While engaged, **unconditionally swallows** keystrokes (returning null from the tap callback) and marshals `{keyCode, chars, flags, isKeyDown}` to V8 via `ThreadsafeFunction`, so Natively never becomes the OS key window when typing into the overlay.
- **Windows (`native-module/src/keyboard_hook_windows.rs`):**
  - Uses `SetWindowsHookEx(WH_KEYBOARD_LL)` on a dedicated thread pumping `GetMessageW`, plus `SetWinEventHook`.
  - Translates Windows VK codes to macOS HID virtual keycodes (`53=Esc`, `36=Return`, `76=NumpadEnter`, `51=Backspace`, passing through Tab/arrows/F-keys/system modifiers) so the renderer contract is identical across OSes.

---

## 5. Meeting & Environment Detection (`native-module/src/meeting_signals.rs`)

- **Microphone Users (`get_mic_users()`):**
  - **macOS 14+:** Queries CoreAudio `kAudioHardwarePropertyProcessObjectList` and `kAudioProcessPropertyIsRunningInput` + `proc_pidpath` (read-only, triggers no mic indicator).
  - **Windows:** Reads `HKCU` Capability Access Manager microphone consent store (`LastUsedTimeStop == 0`) for both `NonPackaged` executable paths and packaged family names (e.g., `MSTeams_8wekyb3d8bbwe`).
- **Visible Windows (`get_visible_windows()`):**
  - **macOS:** `CGWindowListCopyWindowInfo` (normal layer, `MAX_WINDOWS = 300`).
  - **Windows:** `EnumWindows` + `IsWindowVisible` + `GetWindowTextW` + `QueryFullProcessImageNameW`.

---

## 6. Audio Capture, Browser Companion & Network Silence

- **Audio (`native-module/src/speaker/`, `electron/audio/`):**
  - Dual capture: microphone (`microphone.rs`, `cpal`, `webrtc-vad`) + system audio (`sck.rs` via ScreenCaptureKit, `core_audio.rs`, `windows.rs` WASAPI loopback).
  - Supports local STT (`LocalWhisperSTT.ts`, `AppleSpeechSTT.ts`, `native/parakeet-ane`) and cloud STT (`OpenAIStreamingSTT.ts`, `DeepgramStreamingSTT.ts`, `ElevenLabsStreamingSTT.ts`, `GoogleSTT.ts`, `SonioxStreamingSTT.ts`, `NvidiaNimStreamingSTT.ts`, `QwenRealtimeSTT.ts`, `NativelyProSTT.ts`).
- **Browser Companion (`natively-browser/`):**
  - Manifest V3 extension communicating over loopback (`ws://127.0.0.1:<port>/ws?t=<token>` and `POST http://127.0.0.1:<port>/dom?t=<token>`).
  - Extracts active tab DOM via Mozilla Readability (especially coding problem pages) when triggered by the desktop app's global hotkey (`Cmd/Ctrl+Shift+Y`) or "What to answer"; falls back to desktop screenshot + vision if unreachable.
- **Network / Telemetry Silence (`electron/main.ts`, `native-module/src/license.rs`):**
  - While `isUndetectable` is true, drops/queues remote telemetry sinks (PostHog/Axiom/Sentry) and disables local Hindsight server + cloud HTTPS egress to `api.hindsight.app`.
  - Licensing (`license.rs`) hashes `machine_uid` with SHA-256 and verifies Gumroad licenses via `https://api.gumroad.com/v2/licenses/verify`.

---

## 7. Detection & Integrity Surface Summary (for `interview-integrity`)

Based on observed source mechanisms, potential detection/audit surfaces include:
1. **Bundle & Code-Sign Metadata (macOS):** `build.appId` set to `com.apple.corespeechd` paired with non-Apple Developer ID / Team ID or Natively binary paths (`proc_pidpath` still reveals the actual executable path even when `LSDisplayName` is spoofed via `_LSSetApplicationInformationItem`).
2. **OS Permission Footprint:** Requires Accessibility permission (`CGEventTapCreate` on macOS) and Screen Recording / CoreAudio process-tap permissions.
3. **Low-Level Input Hooks:** Active `kCGSessionEventTap` (macOS) or `WH_KEYBOARD_LL` (`SetWindowsHookEx` on Windows) siphoning/swallowing keystrokes while a meeting/assessment app is in focus.
4. **Loopback Extension Traffic:** Localhost WebSocket/HTTP server (`127.0.0.1:<port>/ws`, `/dom`) paired with a Manifest V3 browser extension injecting Readability into coding-assessment tabs.
5. **Window / Display Affinity Attributes:** Top-level windows with `NSWindowSharingNone` / `WDA_EXCLUDEFROMCAPTURE` + `NSWindowStyleMaskNonactivatingPanel` / `MA_NOACTIVATE` subclassing.

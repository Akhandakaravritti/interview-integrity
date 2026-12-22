# Technical Comparison: ParakeetAI (`v3.10.124`) vs. Natively (`v3.3.2`)

> **Scope & Evidence Basis:**
> - **ParakeetAI (`v3.10.124`):** Observed via static REA analysis of the shipped Windows installation (`docs/parakeet-investigation.md`, Evidence IDs `ev_f9ca3353...` through `ev_95c4a3db...`).
> - **Natively (`v3.3.2`):** Observed via static source inspection of `targets/natively-cluely-ai-assistant` (`docs/natively-investigation.md`, `SRC-001` through `SRC-009`). Shipped Natively binary verification via REA remains pending.

---

## 1. Executive Summary

Both **ParakeetAI** and **Natively** are Electron + Rust N-API (`napi-rs`) desktop AI interview assistants designed to stay invisible during screen sharing and avoid stealing foreground focus from the browser or IDE. However, they differ sharply in **engineering maturity, OS-level stealth depth, input interception, and hardening**:

- **ParakeetAI (`v3.10.124`)** is a **cloud-first, Electron-API-driven** app. It relies on standard Electron APIs (`setContentProtection`, `setIgnoreMouseEvents`, `setFocusable`, `setAlwaysOnTop`, `globalShortcut.register`), a Unicode Braille-blank executable name (`⠀.exe`), and a lightweight Rust N-API addon for WASAPI audio loopback, active-mic process polling, and `GetWindowDisplayAffinity` verification. All Electron security fuses are left unhardened.
- **Natively (`v3.3.2`)** is a **local-capable, deep-OS-hooked** app. Beyond Electron APIs, its Rust N-API addon (`natively-audio`) invokes private macOS SPIs (`_setPreventsActivation:`, `_LSSetApplicationInformationItem`), sweeps *all* auxiliary OS windows (`NSApp windows` / `EnumWindows`), subclasses Windows `HWND` message loops (`MA_NOACTIVATE`), installs raw OS keyboard taps/hooks (`CGEventTap` / `WH_KEYBOARD_LL`) that swallow keystrokes, guards against hardware/wireless display mirroring, and ships a Manifest V3 browser companion (`natively-browser`) over loopback `127.0.0.1:4123..4134`. It also flips Electron hardening fuses at build time.

---

## 2. Side-by-Side Architecture & Stealth Matrix

| Dimension | ParakeetAI (`v3.10.124`) | Natively (`v3.3.2`) |
| :--- | :--- | :--- |
| **Stack & Bundler** | Electron + Webpack + Rust `napi 3.10.5` (`parakeetai-native.*.node`) | Electron + Vite + TypeScript + Rust `napi 3.8.3` (`natively-audio`) + Swift helpers (`apple-speech`, `parakeet-ane`) |
| **Code Signing** | PE Authenticode (`PARAKEETAI d.o.o.` via `Microsoft ID Verified CS EOC CA 04`); `.node` signed *after* ASAR packing | Developer ID + Hardened Runtime + `notarytool` (`electron-builder.signed.cjs`); `.dmg` rebuilt post-zip via `create-dmg` |
| **Electron Fuses** | **Unhardened** (`RunAsNode=enabled`, `EnableNodeCliInspectArguments=enabled`, `EnableEmbeddedAsarIntegrityValidation=disabled`, `OnlyLoadAppFromAsar=disabled`) | **Hardened** (`scripts/electron-fuses.cjs`: `runAsNode=false`, `enableNodeOptionsEnvironmentVariable=false`, `enableNodeCliInspectArguments=false`, `enableEmbeddedAsarIntegrityValidation=true`, `onlyLoadAppFromAsar=true`) |
| **Process / App Disguise** | Executable named `⠀.exe` (Unicode `U+2800` Braille Pattern Blank); `AppUserModelId("org.parakeetai.ParakeetAI")` | `build.appId: "com.apple.corespeechd"` + live macOS Activity Monitor `LSDisplayName` spoofing via `_LSSetApplicationInformationItem` SPI (`process_name.rs`) |
| **Dock / Taskbar Hiding** | `skipTaskbar: true`, `hiddenInMissionControl: true`, macOS **2000ms** `app.dock.hide()` poll | `skipTaskbar` parity, `skipTransformProcessType: true` (`macDockPolicy.ts`), Dock hidden while `isUndetectable` |
| **Screen-Capture Exclusion** | `mainWindow.setContentProtection(true)` (`isPrivate: true` default) + immediate `GetWindowDisplayAffinity` (`WDA_EXCLUDEFROMCAPTURE = 17`) check | `setContentProtection` across 5 windows on a **500ms idempotent loop** + `capture_exclusion.rs` sweeping non-`BrowserWindow` OS dialogs/popups (`NSWindowSharingNone` / `WDA_EXCLUDEFROMCAPTURE`) |
| **Display Mirroring Guard** | **None observed** (`setContentProtection` only; vulnerable to projector/HDMI/Miracast mirroring) | **Active** (`display_mirror.rs`: `CGDisplayIsInMirrorSet` on macOS, `QueryDisplayConfig` + Miracast check on Windows + `presentationMirrorGuard.ts`) |
| **Z-Order & Workspaces** | `type: "toolbar"` (Win) / `"panel"` (macOS), **1000ms** `setAlwaysOnTop(true, "screen-saver", 1)` loop, `setVisibleOnAllWorkspaces(true, { visibleOnFullScreen: true })` | `setAlwaysOnTop(true, "screen-saver")` on blur/show, `NSWindowCollectionBehavior` (`CAN_JOIN_ALL_SPACES \| FULL_SCREEN_AUXILIARY \| IGNORES_CYCLE`), `hidesOnDeactivate = false` |
| **Click-Through & Focus** | `setIgnoreMouseEvents(true, { forward: true })` toggled every **40ms** via `[data-transparent='true']`; `setFocusable(false)` in live call, flipped to `setFocusable(true)` + `focus()` when chat opens | `setIgnoreMouseEvents(true, { forward: true })` hover-gate; macOS `becomesKeyOnlyIfNeeded = true` + `_setPreventsActivation:`; Windows `setFocusable(false)` + `GWLP_WNDPROC` subclassing returning `MA_NOACTIVATE` (`no_activate_window.rs`) |
| **Keyboard / Hotkeys** | Electron `globalShortcut.register` (`Ctrl/Cmd+Enter`, `Ctrl/Cmd+Shift+Enter`, `Ctrl/Cmd+Alt+Enter`, `Ctrl/Cmd+H`, `Ctrl/Cmd+Shift+Space`, arrows, Backspace) | `KeybindManager.ts` (`globalShortcut.register`) **plus** raw OS keystroke siphoning (`kCGSessionEventTap` on macOS, `WH_KEYBOARD_LL` on Windows) that **unconditionally swallows** typing so overlay never takes key focus |
| **Meeting Detection** | 1000ms `utilityProcess` (`mic-monitor-worker.js`) polling `getActiveAudioInputProcesses()` + `desktopCapturer` window title regexes (18 apps/web services) | `meeting_signals.rs`: CoreAudio `kAudioHardwarePropertyProcessObjectList` (macOS 14+) / `HKCU` Capability Access Manager (Windows) + `CGWindowListCopyWindowInfo` / `EnumWindows` |
| **Audio Capture & STT** | 16 kHz `AudioWorklet` (`pcm-framer`) + WASAPI `OutputLoopbackCapture` / `setDisplayMediaRequestHandler({ audio: "loopback" })`; **cloud STT** (Speechmatics WS / OpenAI Realtime) | `cpal` + `webrtc-vad` + ScreenCaptureKit (`sck.rs`) / CoreAudio / WASAPI; **local & cloud STT** (`LocalWhisperSTT`, `AppleSpeechSTT`, `parakeet-ane`, OpenAI, Deepgram, ElevenLabs, Google, Soniox, etc.) |
| **Screen / Problem Capture** | `desktopCapturer.getSources({ types: ["screen"] })` -> JPEG 85% (max `3840x2160`) on `Ctrl+Alt+Enter` | **Dual-path:** MV3 browser extension (`natively-browser`) extracts coding-problem DOM via Mozilla Readability over `127.0.0.1:4123..4134`; falls back to `desktopCapturer` screenshot + vision |
| **Network & Telemetry** | `www.parakeet-ai.com` (`/api/chat/withTranscript`, `answer-hedge` partition), Sentry EU, Mixpanel EU | Drops/queues PostHog/Axiom/Sentry and disables Hindsight (`api.hindsight.app`) while `isUndetectable` is true; Gumroad license check (`license.rs`) |

---

## 3. Key Behavioral Differences Relevant to Detection

1. **Focus Stealing When Typing Into AI Chat:**
   - **ParakeetAI** toggles `setFocusable(true)` + `mainWindow.focus()` when the user opens the chat input (`Ctrl/Cmd+Shift+Space` or clicking chat), which **causes a real `window.blur` / `!document.hasFocus()` event** in the browser.
   - **Natively** uses `CGEventTap` (macOS) and `WH_KEYBOARD_LL` (Windows) to siphon keystrokes directly at the OS input layer without ever making its overlay the OS key/foreground window. Thus **Natively can accept typed chat input without firing `window.blur` in the browser**.
2. **Browser Extension / Loopback Surface:**
   - **ParakeetAI (`v3.10.124`)** has **no browser extension**; it relies on `desktopCapturer` screenshots.
   - **Natively (`v3.3.2`)** ships `natively-browser` (MV3), which probes `GET http://127.0.0.1:4123..4134/healthz`, opens `ws://127.0.0.1:<port>/ws?t=<token>`, and `POST`s Readability-extracted DOM (`<= 25,000` chars) to `/dom`.
3. **Pointer Dead-Zone Behavior:**
   - **Both** use `setIgnoreMouseEvents(true, { forward: true })` and dynamically disable click-through when the cursor enters interactive UI regions, creating measurable `mousemove` / `pointermove` dead zones in a full-screen browser.
4. **Display Mirroring Vulnerability:**
   - **ParakeetAI** does not check for display mirroring; its overlay remains visible on mirrored/projected outputs.
   - **Natively** actively polls `get_display_mirror_state()` and hides its windows when mirroring is detected.

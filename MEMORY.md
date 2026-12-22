# Project Memory — `interview-integrity`

> **Purpose:** Permanent cross-machine investigation memory for reverse engineering desktop AI interview/cheating assistants (**ParakeetAI**, **Natively**, **Cluely**, **Interview Coder**, and related tools) using **REA** (`https://github.com/morluto/rea`), with the end goal of building **browser-based detection** mechanisms against these tools.

---

## 1. Repository & Environment Layout

- **Repo:** `https://github.com/Akhandakaravritti/interview-integrity.git` (branch `main`)
- **Tracked files:**
  - `README.md` — Repo overview
  - `MEMORY.md` — This permanent investigation memory, target inventory, and finding ledger
  - `PROMPT.md` — Ready-to-use continuation prompt for Antigravity on another machine
  - `docs/natively-investigation.md` — Detailed source-level technical analysis of `natively-cluely-ai-assistant` (`v3.3.2`)
  - `.gitignore` — Excludes `targets/`, raw binaries (`*.asar`, `*.dmg`, `*.exe`, `*.zip`), and large raw `evidence/*.json` bundles
- **Local gitignored workspace (`targets/`):**
  - `targets/natively-cluely-ai-assistant` — Cloned from `https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant` (`--depth 1`, version `3.3.2` observed in `package.json`).

---

## 2. Target Inventory & REA Routing

| Target | Format / Stack | Status | REA Entry Route |
| :--- | :--- | :--- | :--- |
| **Natively** (`Natively-AI-assistant/natively-cluely-ai-assistant`) | Electron + Vite + TypeScript + Rust N-API (`native-module/`, `natively-audio`) + native Swift/macOS helpers (`native/apple-speech`, `native/parakeet-ane`) | Source cloned in `targets/natively-cluely-ai-assistant`; release binaries not yet downloaded | Source: normal repo tools. Shipped `.dmg`/`.exe`/`app.asar` & `.node` binaries: `open_binary`, `inspect_electron_fuses`, `analyze_javascript_application`, `inspect_rust_binary`, `inspect_pe_imports`, `inspect_macho` |
| **Cluely** | Desktop AI overlay (Electron / native wrapper) | Pending acquisition (download release/installer into `targets/cluely/`) | `open_binary` / `analyze_javascript_application` (if ASAR) / `inspect_pe_imports` or `inspect_macho` |
| **Interview Coder** | Desktop coding interview assistant (Electron / native) | Pending acquisition (download release/installer into `targets/interview-coder/`) | `open_binary` / `inspect_electron_fuses` / `analyze_javascript_application` |
| **ParakeetAI** | Desktop AI interview assistant (Electron / native) | Pending acquisition (download release/installer into `targets/releases/parakeet/`) | `open_binary` / `inspect_electron_fuses` / `analyze_javascript_application` / `inspect_pe_imports` or `inspect_macho` |
| **Other related tools** (e.g., FinalRoundAI desktop, etc.) | TBD per target | Pending | Route by artifact type per REA `SKILL.md` |

---

## 3. Observed Architecture: Natively (`v3.3.2`)

*(All facts below were directly observed in `targets/natively-cluely-ai-assistant`.)*

### 3.1 Electron Main & Stealth Controls (`electron/`)
- `electron/main.ts`:
  - Tracks `isUndetectable` state and broadcasts `'undetectable-changed'` across windows.
  - Calls `setContentProtection(this.isUndetectable)` across `windowHelper`, `settingsWindowHelper`, `modelSelectorWindowHelper`, `cropperWindowHelper`, and `notesWindowHelper`.
  - Uses a 500ms idempotent loop while undetectable because `setContentProtection` can be silently undone (e.g. activation-policy flips or late-created windows).
  - Suppresses Dock tile on macOS, tray state on Windows, and remote telemetry sinks (PostHog/Axiom/Sentry) + local Hindsight server / cloud HTTPS egress when undetectable mode is active.
- `electron/SettingsWindowHelper.ts`:
  - Applies `setContentProtection(...)` and notes macOS `NSWindow` activation policy resets `sharingType`.
- Other key files: `electron/WindowHelper.ts`, `electron/activeWindowCapture.ts`, `electron/ScreenshotHelper.ts`, `electron/ipcHandlers.ts`, `electron/preload.ts`, `electron/preloadBridgeGuard.ts`, `electron/nativeArchGate.ts`.

### 3.2 Rust N-API Native Module (`native-module/`, crate `natively-audio`)
- `native-module/Cargo.toml`: `cdylib` built with `napi` (`3.8.3`), `cpal`, `webrtc-vad`, `cidre` (macOS CoreAudio/ScreenCaptureKit/AppKit), `objc2` / `objc2-app-kit`.
- Key native source modules in `native-module/src/`:
  - `stealth_window.rs` — `NSWindow` manipulation (`becomesKeyOnlyIfNeeded`, `hidesOnDeactivate`, `collectionBehavior`, `sharingType`).
  - `capture_exclusion.rs` — OS-level capture exclusion.
  - `no_activate_window.rs` — Non-activating overlay window handling.
  - `keyboard_tap.rs` & `keyboard_hook_windows.rs` — Global keyboard taps/hooks.
  - `process_name.rs` — Process name handling.
  - `meeting_signals.rs` — Meeting/call detection signals.
  - `front_windows.rs` & `front_window_rules.rs` — Active foreground window inspection.
  - `display_mirror.rs` — Display mirroring detection.
  - `microphone.rs`, `speaker/`, `vad.rs`, `silence_suppression.rs` — Audio capture & voice activity.
  - `license.rs` — `machine-uid` + `reqwest` licensing.

### 3.3 Native macOS Helpers (`native/`)
- `native/apple-speech`
- `native/parakeet-ane`

---

## 4. Investigation Checklist & Finding Ledger

### Checklist
- [x] Clone `Natively-AI-assistant/natively-cluely-ai-assistant` source and map stealth/native modules.
- [ ] Download shipped release artifacts for Natively (macOS `.dmg`/`.zip`, Windows `.exe`/NSIS) into `targets/releases/natively/` and run REA binary/ASAR/fuses/import verification.
- [ ] Acquire shipped artifacts for Cluely, Interview Coder, and related tools into `targets/releases/<tool>/`.
- [ ] Use REA to compare shipped binaries vs source (Natively) and reverse engineer closed/packaged tools (Cluely, Interview Coder):
  - [ ] Electron fuses (`inspect_electron_fuses`)
  - [ ] ASAR / JS bundle analysis (`analyze_javascript_application` with `detail: "summary"` + `trace_application_feature`)
  - [ ] Native binaries / `.node` addons (`open_binary`, `inspect_rust_binary`, `inspect_pe_imports`, `inspect_pe_certificates`, `inspect_macho`)
  - [ ] Stealth & detection surface matrix (capture exclusion APIs, global hotkeys, process/window artifacts, network/telemetry behavior, audio capture hooks)
- [ ] Document detection & integrity-verification findings in `docs/findings.md` (distinguishing Observations, Inferences, and Unknowns, with REA Evidence IDs).

### Finding Ledger
| ID | Target | Evidence Type | Summary | Status |
| :--- | :--- | :--- | :--- | :--- |
| `SRC-001` | Natively `v3.3.2` | Source inspection | `isUndetectable` drives `setContentProtection` (500ms loop), Dock/tray hiding, and telemetry/network suppression (`electron/main.ts`). | Observed |
| `SRC-002` | Natively `v3.3.2` | Source inspection | Rust N-API `natively-audio` implements `stealth_window.rs` (`becomesKeyOnlyIfNeeded`, `hidesOnDeactivate`, `_setPreventsActivation:`), `capture_exclusion.rs` (`setSharingType:0` / `WDA_EXCLUDEFROMCAPTURE` sweep), and `no_activate_window.rs` (`MA_NOACTIVATE` subclassing). | Observed |
| `SRC-003` | Natively `v3.3.2` | Source inspection | `package.json` sets `build.appId: "com.apple.corespeechd"` and `native-module/src/process_name.rs` live-spoofs macOS Activity Monitor `LSDisplayName` via `_LSSetApplicationInformationItem` SPI without breaking notarization. | Observed |
| `SRC-004` | Natively `v3.3.2` | Source inspection | `keyboard_tap.rs` (`kCGSessionEventTap`) and `keyboard_hook_windows.rs` (`WH_KEYBOARD_LL`) unconditionally swallow keystrokes when engaged so the overlay never takes key focus. | Observed |
| `SRC-005` | Natively `v3.3.2` | Source inspection | `display_mirror.rs` detects display mirroring (`CGDisplayIsInMirrorSet` / `QueryDisplayConfig`) so `presentationMirrorGuard.ts` hides windows when mirroring bypasses capture exclusion. | Observed |
| `SRC-006` | Natively `v3.3.2` | Source inspection | `meeting_signals.rs` detects active meetings via CoreAudio process input objects (macOS 14+) / HKCU Capability Access Manager (Windows) and visible window enumeration. | Observed |
| `SRC-007` | Natively `v3.3.2` | Source inspection | `natively-browser/` MV3 extension communicates over loopback `ws://127.0.0.1:<port>/ws` & `/dom` to extract coding-problem DOM via Mozilla Readability. | Observed |

---

## 5. REA Cross-Machine Workflow Notes

1. **REA repo:** `https://github.com/morluto/rea` (already configured on your machine).
2. **Summary-first rule:** Always start large JS/ASAR/ELF/binary calls with `detail: "summary"`, then drill down via `inspect_analysis_view` using `parent_evidence_id`.
3. **Transferring REA state between machines:**
   - Export session evidence with `export_evidence_bundle` to `evidence/<target>-bundle.json` (gitignored if large, or commit small markdown summaries to `docs/`).
   - Inspect/resume exported bundles on another machine with `rea inspect-evidence-bundle` or `import_evidence_bundle`.
4. **Evidence discipline:** Every finding must separate **Observed** (with Evidence ID / file path), **Inferred**, and **Unknown**. Never claim runtime execution from static-only analysis.

# interview-integrity

Research and reverse-engineering repository focused on understanding how desktop AI interview assistants (**ParakeetAI**, **Natively**, **Cluely**, **Interview Coder**, and related tools) operate under the hood—and using those findings to design **browser-based detection mechanisms** for online assessments and technical interviews.

## Project Goals

1. **Reverse Engineer Target Tools (with [REA](https://github.com/morluto/rea)):**
   - Analyze shipped binaries, Electron `app.asar` bundles, native `.node` / Rust / Swift / C++ modules, and companion browser extensions for **ParakeetAI**, **Natively**, **Cluely**, **Interview Coder**, and similar software.
   - Map how each tool implements stealth overlays, screen-capture exclusion (`NSWindowSharingNone`, `WDA_EXCLUDEFROMCAPTURE`), process/bundle disguises, global keyboard taps/hooks (`CGEventTap`, `WH_KEYBOARD_LL`), dual-channel audio capture, and browser DOM extraction.
2. **Design Browser-Side Detection:**
   - Translate reverse-engineered side effects into practical signals observable from a **browser context** (e.g., focus/input/keystroke-swallowing anomalies, companion extension / loopback interaction artifacts, display-mirroring/screen-share behavior, and timing/interaction heuristics).

## Repository Structure

- [README.md](README.md) — Project overview and goals
- [MEMORY.md](MEMORY.md) — Permanent investigation memory, target inventory, REA routing, and finding ledger
- [PROMPT.md](PROMPT.md) — Ready-to-use continuation prompt for resuming REA investigations in Antigravity on another machine
- [docs/natively-investigation.md](docs/natively-investigation.md) — Detailed technical analysis of `natively-cluely-ai-assistant` (`v3.3.2`)

## Continuing on Another Machine

1. Pull this repository and ensure [REA](https://github.com/morluto/rea) is configured in Antigravity.
2. Open the repo and paste the prompt from [PROMPT.md](PROMPT.md).
3. Put downloaded binaries/clones in `targets/` and raw REA dumps in `evidence/` (both are gitignored).

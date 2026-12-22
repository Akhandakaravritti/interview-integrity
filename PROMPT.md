# Continuation Prompt for Antigravity (New Machine)

Copy and paste the prompt below into Antigravity after cloning/pulling `interview-integrity` on your other machine:

---

```text
Read MEMORY.md in the current workspace (/path/to/interview-integrity/MEMORY.md) first to restore full project context, target inventory, and the finding ledger.

Context:
- This repo (`interview-integrity`) is for reverse engineering desktop AI interview assistants (`Natively-AI-assistant/natively-cluely-ai-assistant` and related tools like Cluely, Interview Coder, etc.) using REA (https://github.com/morluto/rea), which is already set up on this machine.
- `targets/` is gitignored. If `targets/natively-cluely-ai-assistant` is not present locally, clone it:
  git clone --depth 1 https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant.git targets/natively-cluely-ai-assistant

Tasks:
1. Check `MEMORY.md` §4 (Investigation Checklist) and pick up from the next unchecked item.
2. If shipped release binaries (`.dmg`, `.exe`, `app.asar`, `.node`) for Natively or related tools are not yet in `targets/releases/`, ask me for local paths or download public release artifacts into `targets/releases/<tool>/`.
3. Run REA reverse-engineering workflows (summary-first, citing Evidence IDs, separating Observed / Inferred / Unknown):
   - For Electron/ASAR apps: `inspect_electron_fuses`, `analyze_javascript_application` (`detail: "summary"`), `inspect_analysis_view`, and `trace_application_feature`.
   - For native binaries / `.node` addons (Rust/Mach-O/PE): `open_binary`, `inspect_rust_binary`, `inspect_pe_imports`, `inspect_pe_certificates`, `inspect_macho`, and `analyze_function` where deeper decompilation is needed.
   - Compare shipped behavior vs source for Natively, and map the stealth, capture-exclusion, global hotkey, audio-capture, process/window, and network/telemetry surfaces across Natively, Cluely, Interview Coder, and related tools.
4. Update `MEMORY.md` with new Evidence IDs and findings, and write structured comparison/detection reports to `docs/findings.md` (keeping raw binaries and large evidence JSONs in gitignored `targets/` / `evidence/`).
```

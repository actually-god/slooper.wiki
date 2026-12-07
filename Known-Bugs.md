# Known Bugs

The current bug inventory for [slooper](https://github.com/actually-god/slooper) and the exact tests requested to close each entry. Every entry carries a stable ID (**KB-n** — IDs are permanent; a retired ID is never reused), a status, a repro, and a workaround. This page is the public face of the development board; for symptom-driven lookup see [Troubleshooting](Troubleshooting).

**Last synced:** 2026-12-07 (board + GitHub snapshot — details in [Maintenance](#maintenance)).

**Status vocabulary:** `open` · `blocked-on-hardware` · `fixed-pending-release` (on `main`, not yet in a tagged release) · `wontfix` (by design) · `closed` (historical).

## Bug inventory

### KB-1 · Child-track dividers invisible; v275 thickened the wrong separator

**Status:** `fixed-pending-release` — v280, PR #271 → `main` @ `264061c` (2026-12-07); first tagged release containing it: TBD (board card `t_804a3ae8` done; the fix also has its note in the CHANGELOG `[Unreleased]` fold)
**Symptom:** v275 (PR #266) thickened and retuned the separator *between top-level tracks* but left the dividers *between child tracks* (lanes inside one track) untouched — the original complaint. The top-track band is also heavier than pre-v275.
**Component:** `src/ui.rs` — `TRACK_SEP` band + `COL_SEP_BAR` tones (track-block / lane-row paint).
**Repro:** open any project with child lanes on a track — the child dividers stay nearly invisible, and the top-track separator reads heavier than before v275.
**Workaround:** none (visual only).

### KB-2 · BCS/vizia-class CLAP editors unverified on real-GPU Windows

**Status:** `blocked-on-hardware` (board card `t_1ab1e074`, parked in triage)
**Symptom:** BCS-class CLAP plugins (vizia/baseview editors — e.g. Bus-Channel-Strip) panic on Windows machines without a real GPU driver: upstream baseview `src/gl/win.rs` `wglChoosePixelFormatARB.unwrap()` aborts when the temp context lacks `WGL_ARB_pixel_format`. slooper's ffiguard converts that into a clean refused retire (the host never dies), so the plugin GUI simply does not appear. The Linux side is fixed (v263 embed-refusal law — BCS paints 1300×860 under slooper). On a real-GPU Windows box the extension is normally present and the editor is *expected* to embed and paint — that expectation is UNVERIFIED, which is the whole entry.
**Component:** `src/vstedit/win32.rs` (law marker `show()=false after set_parent=true - kept, verify decides`); upstream `RustAudio/baseview` `gl/win.rs` — issue [#380](https://github.com/RustAudio/baseview/issues/380) open, no maintainer activity as of this sync.
**Repro (GPU-less Windows):** load Bus-Channel-Strip v2.0.0-beta.1 and open its editor → clean refusal, no paint, no host death. Real-GPU behavior: unknown.
**Workaround:** none needed for host stability (crash-guarded). Watch item: BCS still ships nice-plug 0.1.10 (`ext_gui_show` hardcoded false); upstream nice-plug 0.4.2 fixes it — when BCS updates, `show()` becomes honest and the host law stays valid either way.
**Pre-staged evidence:** turnkey runbook `RUNBOOK-windows-real-gpu-bcs-v2.md` (attached to card `t_1ab1e074`) + a current win64 build as CI artifact `windows-asset` (workflow run 47420028254, retention ~2027-03-04; re-dispatch recipe in the runbook).

### KB-3 · Mixer scroll wheel dead over the docked mixer

**Status:** `fixed-pending-release` — v279, PR #269 → `main` @ `4279d3f` (2026-12-06); first tagged release containing it: TBD
**Symptom:** in the default docked/linked configuration the mouse wheel did nothing while hovering the mixer panel (scrollbar bar drag worked), and the mixer's custom 12 px scrollbar did not match the main-GUI idiom.
**Component:** `src/ui.rs` — mixer panel scroll handling + scrollbar widget.
**Repro:** default configuration, hover the mixer, spin the wheel → nothing scrolls.
**Workaround (pre-fix builds):** drag the scrollbar bar, or scroll the main GUI's track stack while the mixer is linked.

### KB-4 · Master spectrum: bars grouped — the log fix was display-only

**Status:** `fixed-pending-release` — v278, PR #270 → `main` @ `a12e860` (2026-12-06); first tagged release containing it: TBD
**Symptom:** v274 (PR #265) redrew the master spectrum with equal-width log bars but left the underlying linear FFT unchanged — multiple bars stayed grouped and low-frequency resolution did not functionally improve ("different points on top of the same functionality").
**Component:** master spectrum capture — variable-resolution band bank; peak-cell indexing.
**Repro:** open the MASTER OUT spectrum over a dense low-frequency mix → grouped bars at pre-v274 resolution.
**Workaround:** none.
**Note:** the v278 fix landed real log-domain sample capture + higher resolution; the merge battery caught and fixed an `enumerate()`-relative cell-indexing regression (`c18c33f`) before it could ship.

### KB-5 · README AGENT-LOCKED golden drift (GitHub issue #179)

**Status:** `closed` — fixed 2026-11-29 via PR #178 (golden re-baseline); issue closed upstream 2026-12-05
**Symptom:** a direct README edit rewrote the AI statement inside the AGENT-LOCKED human header block, drifting the byte-comparison golden → pin `v159_readme_human_header_immutable` failed → `main` CI red.
**Component:** `README.md` header block + `src/readme.rs` golden pin.
**Repro:** historical — any direct edit of the locked block without a golden re-sync.
**Workaround:** n/a. The golden re-baseline derived from the maintainer's own push IS the sign-off (documented repo invariant); the closing test is satisfied (main CI green).

### KB-6 · Plugin editor content is not bitmap-rescaled at high DPI

**Status:** `wontfix` (deferred by design)
**Behavior:** slooper's chrome reserves the plugin's physical pixels exactly (the px-are-truth contract), but a live-paint `WS_CHILD` editor window belongs to the plugin — the host cannot rescale its drawing. At non-100% display scales the editor content paints at 1:1 physical pixels. `docs/INSTALL.md` states this as the deliberate contract.
**Component:** `src/vstedit` (live-paint child embedding). Deferred-item references: `docs/WINDOWS-PORT.md` § W12c log (~line 86) and § honest residuals (~lines 1243–1245), tree `main` @ `a12e860`.
**Workaround:** none by design; DPI-aware plugin UIs scale themselves.

### KB-7 · Remembered floating window rect goes stale after a display-scale change

**Status:** `wontfix` (accepted minor limitation)
**Behavior:** a floating plugin window remembers its rect in points; after a display-scale change the window opens at stale point sizes. The body still clips correctly (same machinery as a plugin resuming at a new `effEditRect`), and first-open default sizes are live-correct.
**Component:** `src/vstedit` float-window rect persistence. Reference: `docs/WINDOWS-PORT.md` § honest residuals (~lines 1246–1249), tree `main` @ `a12e860`.
**Workaround:** re-open or drag the window once after changing the display scale.

### KB-8 · Windows crash filter is not exercisable in-process (coverage limit, not a defect)

**Status:** `wontfix` (design limit — shipped mitigation)
**Behavior:** the Windows crash guard installs a process-level exception filter, which by definition cannot be exercised from inside the process under test. Shipped mitigation: the `SLOOPER_CRASH_ME=panic|fault` self-test switch proves the chain end-to-end (only the Windows `self_test` acts on it; any other value is inert), and the Windows-only pins run CI-only. Recorded here so the coverage gap is not mistaken for a missing guard.
**Component:** crash guard (W12e), pins `w12e_*` (5 of 14 `cfg(windows)`, CI-only). Reference: `docs/WINDOWS-PORT.md` § W12e self-test (~lines 1423–1430), tree `main` @ `a12e860`.

## Known limitations & design decisions (not bugs)

| Item | Source | Why it is not a bug |
| --- | --- | --- |
| No PulseAudio/WASAPI backend on Linux; no yabridge on Windows; no X11 editor rewrite "for symmetry"; no AUR/desktop-file changes for Windows | `docs/WINDOWS-PORT.md` § "Deferred / explicitly NOT doing" (~lines 715–719) | Scope decisions — the project ships these as designed behavior. |
| Plugins that ignore RPN0 hard-wall at ±12 st on the wheel/legacy lane even though the model cap is ±24 st | dev ledger (v228 ceiling verdict) | Vendor-side behavior, documented and not hackable; the per-track bend-range picker (0–24 st) is the mitigation. |
| Maintainer-host vendor quirks: AmplitudeImposer quarantined (vendor segfault), Arturia Analog Lab V license agent + accessibility-bridge kill-switch, Delay Lama `WINELOADER` recipe, lsp-plugins moduleinfo / ADLplug libfmt local package fixes | `docs/host-notes.md` | Host-specific and vendor-owned, each with a documented workaround — not slooper defects. |

## Completeness proof (scanned at sync, not bugs)

| Scanned item | Why it is not in the inventory |
| --- | --- |
| Board card `t_0c0fffb4` — end-to-end audio latency audit | Performance-measurement task, not a defect report. Now **done**: merged as PR #272 “v281: latency audit — measurement rig, pins, budget docs” (`3fcaa53`, 2026-12-07); the audit filed no new defect cards, so there is no inventory entry. |
| Board card `t_90a3fe0c` (running) | This page's maintenance card. |
| Board cards `t_2fb99c86`, `t_aaa96ee4` (archived) | Review-lane card whose parent merged (v89 sampler scrollbar); and the #179 golden re-baseline work (PR #178 merged) — tracked as KB-5. |
| GitHub issues + PRs | **Zero open issues, zero open PRs** at sync (`gh issue list --state open` / `gh pr list --state open`, re-verified 2026-12-07; PR #271 + #272 merged that morning). #179 closed upstream → KB-5. |
| `CHANGELOG.md` | No known-issue notes exist (re-scanned 2026-12-07; the v278–v281 entries are fix notes under `[Unreleased]`, consistent with the fixed-pending-release statuses). |
| All other board cards (267 other done cards at sync) | Each fix shipped with pin tests + green CI as closing evidence; done cards are not current bugs. The inventory lists only what is not yet shipped or closed. |

## Known flaky tests & host quirks

Verification runs that hit one of these should re-run solo/in-isolation before believing a regression — several are byte-identical on untouched `main` and are recorded so nobody re-forensicates them per session.

| Test | Class | Rule |
| --- | --- | --- |
| `chain_window_adds_scanned_plugin_slot` | Maintainer-host display flake (Dragonfly editor probe under this display); fails on release-tagged trees too | CI skips it (no fixture); reproduce on the previous release tag before blaming new work. |
| `v23_probe_child_dies_instead_of_the_host` | e2e pin needs a REAL X server; under an Xvfb/llvmpipe stand-in the probe child exits 0 | Red on untouched `main` too — never on CI. |
| `v102_every_vst2_editor_paints` | SIGSEGVs on the maintainer host right after ADLplug (JUCE 6 / Xwayland zero-CRTC); byte-identical on pristine `main` | Smoke-gated (`SLOOPER_VST_SMOKE=1`), never on CI. |
| `v251_try_send_full_skips_ping` | Asserts a delta of the process-global ping counter; a still-alive worker shifts it +1 | Green solo, red in-suite; re-run to confirm. |
| `v107_mcp_lifecycle_port_busy_keeps_boot` | One-off socket-bind timing flake on Windows (PR #183 round 1); `--failed` re-run green | One more sighting and it joins the documented list. |
| `v210_split_default_heals_and_unbind_clears` | One-off Windows flake (first CI run of v276); green after merging `main` + re-run | One more sighting and it joins the documented list. |
| `v23_patch_reopen` (lib-slow monolith) | Documented deadlock class | Use the chunked filter protocol, never a monolith run. |
| Debug lib-suite "corrupted size vs. prev_size" aborts (~15–30 % of full runs under dlopen load) + `v36_script_fx_editor_resizes` | Boot-environmental class | Re-run isolated; test HEAD before any forensics. |
| e2e random-line failures | Machine-load sensitive | Re-run the suite alone before believing a regression. |

## Requested tests

The exact verification each entry needs to close, per the [host-limitation protocol](#host-limitation-protocol).

### KB-1 — child-track dividers (fixed-pending-release)
1. Merge half — **done**: PR #271 merged 2026-12-07 as `264061c` (v280); CI was 3/3 green on the PR head (Linux lib+clippy, Windows MSVC full suite, gnullvm cross-check).
2. **Requested user-side confirmation** (same bucket as KB-3/KB-4): visual check on **both** OSes at the next tagged release (or on a current `main` build) — a project with child lanes shows visibly wider child dividers, and the top-track separator is restored to its pre-v275 hairline. Any residual behavior → new bug report.
3. **Who closes:** this page flips KB-1 to released at the next tag together with KB-3/KB-4; the user retest rides along.

### KB-2 — BCS/vizia CLAP on real-GPU Windows (blocked-on-hardware)
1. On a **real-GPU Windows machine** (~10 min), run `RUNBOOK-windows-real-gpu-bcs-v2.md` (card `t_1ab1e074` attachment): Option B = unzip the prebuilt `windows-asset` artifact (CI run 47420028254; re-dispatch recipe in the runbook if retention expired) — no Rust install needed.
2. Place `Bus-Channel-Strip.clap` (v2.0.0-beta.1 windows.zip) into `%LOCALAPPDATA%\CLAP`; run slooper with `SLOOPER_VSTEDIT_DEBUG=1`; open the BCS editor.
3. Capture evidence: `bcs-run.log` + a screenshot. Verdict markers: **GREEN** = editor embeds and paints (expected `show()=false … kept, verify decides` then a painted child); **RED-1** = the `gl/win.rs` WGL panic recurs on real hardware; **RED-2** = anything else.
4. **Who closes:** the bug-fixer worker posts the verdict to card `t_1ab1e074` and to this page. RED-1 → hardware evidence goes to [baseview#380](https://github.com/RustAudio/baseview/issues/380) and the host-side pixel-format pre-set option gets re-evaluated (deliberately not pre-implemented without hardware).
5. **Evidence rule:** wine or GPU-less CI substitution is INVALID for this class — see the protocol below.

### KB-3 / KB-4 — mixer wheel, spectrum capture (fixed-pending-release)
- Closing tests already satisfied: v279/v278 pin sets + CI 3/3 including the Windows-native full suite, on both merge commits.
- **Requested user-side confirmation:** retest after the next tagged release (or on a current `main` build): the wheel scrolls the docked mixer, and the spectrum resolves low frequencies without grouped bars. Any residual behavior → new bug report. This page flips to released at the next tag.

### KB-5 — README golden drift (closed)
- Already satisfied: `cargo test v159_readme_human_header_immutable` green on `main`. No action pending.

### KB-6 / KB-7 / KB-8 — wontfix entries
- No test requested (by design / accepted limitation). Re-verify only if the editor-embedding or crash-guard surfaces change.

## Host-limitation protocol

HunterPC (the development host) is Linux-only, and its CI runners are GPU-less. When a fix or a verification needs a platform the host cannot provide natively — a real-GPU Windows box, hardware WASAPI paths, NSIS installer behavior on a real desktop, real drivers — the pipeline standard is:

1. **No guessing, no substitution.** The worker does not fake a verdict and does not silently downgrade the test.
2. **Turnkey runbook.** The worker writes one — prerequisites, exact steps (verbatim commands), evidence to capture (logs, screenshots), GREEN/RED verdict markers — and attaches it to the board card.
3. **Park.** The card blocks with `needs_input` (or parks in triage for a permanent hardware gate).
4. **User runs it.** The user executes the runbook on the target platform and returns the evidence.
5. **Verdict posts twice.** To the board card AND to this page; the entry's status updates at the next sync.

**Standing doctrine:** where the blocker class is hardware/driver, wine and GPU-less CI are NEVER accepted as evidence. Wine's GL proxies Mesa and says nothing about a real Windows GPU driver exposing `WGL_ARB_pixel_format`; the CI `windows-latest` runners are GPU-less — that IS the baseview#380 blocker class, not a workaround for it.

**Worked example:** KB-2 / card `t_1ab1e074` — runbook v2 + CI-built artifact + triage park, with the release condition (user provides a real-GPU Windows box) documented on the card.

**Current HunterPC limitation classes:** no native Windows machine reachable; GPU-less CI runners; Xwayland display quirks that make a handful of editor-probe tests host-flaky (see the flaky table above — those are environment facts, not product regressions).

## Maintenance

**Last synced:** 2026-12-07 ~03:25 EST — board snapshot: kanban DB, all 272 cards classified (268 done / 2 archived / 1 triage = KB-2 / 1 running = this sync card); GitHub snapshot: 0 open issues, 0 open PRs (PR #271 v280 + PR #272 v281 merged 2026-12-07), baseview#380 open (0 comments); `origin/main` @ `3fcaa53`; latest tag still v0.24.0 (2026-11-25) → KB-1/KB-3/KB-4 are fixed-pending-release, first tag TBD.

**Sync history:** 2026-12-06 ~18:10 EST first publish (wiki `0126c77`); 2026-12-07 ~03:25 EST drift resync per the scrum-master step-7 scan (KB-1 → `fixed-pending-release` via PR #271; latency-audit row → done via PR #272; stamps refreshed).

**How this page is maintained:** the scrum-master cron `b7d226d11178` scans the board for drift every 3 hours and routes refreshes through board card `t_90a3fe0c`; the product-services worker is the sole writer of this page. Humans may also comment on that card to request a refresh — or open a [GitHub issue](https://github.com/actually-god/slooper/issues) for anything missing or stale here.

**Sync procedure (for the worker):** re-scan all five sources — (1) open GitHub issues + PRs, (2) every non-done board card, (3) `docs/WINDOWS-PORT.md` deferred/manual-verification items, (4) `docs/host-notes.md` + the dev-ledger known-flake entries, (5) `CHANGELOG.md` known-issue notes — update entries, keep stable IDs (never reuse a retired one), move finished entries out of `open`, refresh the stamp above and here, then push the wiki.
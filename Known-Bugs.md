# Known Bugs

The current bug inventory for [slooper](https://github.com/actually-god/slooper) and the exact tests requested to close each entry. Every entry carries a stable ID (**KB-n** — IDs are permanent; a retired ID is never reused), a status, a repro, and a workaround. This page is the public face of the development board; for symptom-driven lookup see [Troubleshooting](Troubleshooting).

**Last synced:** 2026-12-26 10:05 EST (resync `t_52d306e8`) — measured against `staging` `5b028d32` (145 commits past the previous sync). Twenty-six more pull requests landed on `staging`; the fixes among them are KB-76–KB-92. One pull request is open, the v0.25.0 documentation refresh ([#1219](https://github.com/actually-god/slooper/pull/1219)), and no entry is `open`. The repository history was rewritten on 2026-12-25 (file contents unchanged), so commit hashes on this page differ from earlier revisions. The latest published release is [v0.24.0](https://github.com/actually-god/slooper/releases/tag/v0.24.0); everything marked `fixed-pending-release` is planned for v0.25.0. See [Maintenance](#maintenance) for the snapshot.

**Status vocabulary:** `open` · `partial` (some corrections landed; the remaining work is open) · `blocked-on-hardware` · `fixed-pending-release` (merged to the integration branch — `staging` since 2026-12-08, `main` before that — not yet in a tagged release) · `wontfix` (by design) · `closed` (historical).

## Bug inventory

### KB-1 · Child-track dividers invisible; v275 thickened the wrong separator

**Status:** `fixed-pending-release` — v280, PR #271 → `main` @ `815bd41` (2026-12-07); first tagged release containing it: TBD (board card `t_804a3ae8` done; the fix also has its note in the CHANGELOG `[Unreleased]` fold)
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

**Status:** `fixed-pending-release` — v279, PR #269 → `main` @ `563c5a5` (2026-12-06); first tagged release containing it: TBD
**Symptom:** in the default docked/linked configuration the mouse wheel did nothing while hovering the mixer panel (scrollbar bar drag worked), and the mixer's custom 12 px scrollbar did not match the main-GUI idiom.
**Component:** `src/ui.rs` — mixer panel scroll handling + scrollbar widget.
**Repro:** default configuration, hover the mixer, spin the wheel → nothing scrolls.
**Workaround (pre-fix builds):** drag the scrollbar bar, or scroll the main GUI's track stack while the mixer is linked.

### KB-4 · Master spectrum: bars grouped — the log fix was display-only

**Status:** `fixed-pending-release` — v278, PR #270 → `main` @ `b870109` (2026-12-06); first tagged release containing it: TBD
**Symptom:** v274 (PR #265) redrew the master spectrum with equal-width log bars but left the underlying linear FFT unchanged — multiple bars stayed grouped and low-frequency resolution did not functionally improve ("different points on top of the same functionality").
**Component:** master spectrum capture — variable-resolution band bank; peak-cell indexing.
**Repro:** open the MASTER OUT spectrum over a dense low-frequency mix → grouped bars at pre-v274 resolution.
**Workaround:** none.
**Note:** the v278 fix landed real log-domain sample capture + higher resolution; the merge battery caught and fixed an `enumerate()`-relative cell-indexing regression (`5eaeba3`) before it could ship.

### KB-5 · README AGENT-LOCKED golden drift (GitHub issue #179)

**Status:** `closed` — fixed 2026-11-29 via PR #178 (golden re-baseline); issue closed upstream 2026-12-05
**Symptom:** a direct README edit rewrote the AI statement inside the AGENT-LOCKED human header block, drifting the byte-comparison golden → pin `v159_readme_human_header_immutable` failed → `main` CI red.
**Component:** `README.md` header block + `src/readme.rs` golden pin.
**Repro:** historical — any direct edit of the locked block without a golden re-sync.
**Workaround:** n/a. The golden re-baseline derived from the maintainer's own push IS the sign-off (documented repo invariant); the closing test is satisfied (main CI green).

### KB-6 · Plugin editor content is not bitmap-rescaled at high DPI

**Status:** `wontfix` (deferred by design)
**Behavior:** slooper's chrome reserves the plugin's physical pixels exactly (the px-are-truth contract), but a live-paint `WS_CHILD` editor window belongs to the plugin — the host cannot rescale its drawing. At non-100% display scales the editor content paints at 1:1 physical pixels. `docs/INSTALL.md` states this as the deliberate contract.
**Component:** `src/vstedit` (live-paint child embedding). Deferred-item references: `docs/WINDOWS-PORT.md` § W12c log (~line 86) and § honest residuals (~lines 1243–1245), tree `main` @ `b870109`.
**Workaround:** none by design; DPI-aware plugin UIs scale themselves.

### KB-7 · Remembered floating window rect goes stale after a display-scale change

**Status:** `wontfix` (accepted minor limitation)
**Behavior:** a floating plugin window remembers its rect in points; after a display-scale change the window opens at stale point sizes. The body still clips correctly (same machinery as a plugin resuming at a new `effEditRect`), and first-open default sizes are live-correct.
**Component:** `src/vstedit` float-window rect persistence. Reference: `docs/WINDOWS-PORT.md` § honest residuals (~lines 1246–1249), tree `main` @ `b870109`.
**Workaround:** re-open or drag the window once after changing the display scale.

### KB-8 · Windows crash filter is not exercisable in-process (coverage limit, not a defect)

**Status:** `wontfix` (design limit — shipped mitigation)
**Behavior:** the Windows crash guard installs a process-level exception filter, which by definition cannot be exercised from inside the process under test. Shipped mitigation: the `SLOOPER_CRASH_ME=panic|fault` self-test switch proves the chain end-to-end (only the Windows `self_test` acts on it; any other value is inert), and the Windows-only pins run CI-only. Recorded here so the coverage gap is not mistaken for a missing guard.
**Component:** crash guard (W12e), pins `w12e_*` (5 of 14 `cfg(windows)`, CI-only). Reference: `docs/WINDOWS-PORT.md` § W12e self-test (~lines 1423–1430), tree `main` @ `b870109`.

### KB-9 · CLAP (JUCE) plugin editors showed a blue rectangle and never painted

**Status:** `fixed-pending-release` — v287, PR #276 → `main` @ `ea22be5` (2026-12-08); first tagged release containing it: TBD (card `t_ac31c384` done)
**Symptom:** a JUCE-based CLAP effect (e.g. CHOWTapeModel) opened its editor as a solid blue area over black and never drew the plugin UI.
**Component:** `src/claphost.rs` — host extensions. Cause: the host answered null for `clap.timer-support` and `clap.posix-fd-support`, which JUCE editors need to paint.
**Repro (pre-fix builds):** add a JUCE CLAP effect through the FX chain (+ plugin picker) and open its editor.
**Workaround (pre-fix builds):** none known.

### KB-10 · MIDI MONITOR title overlapped by the float / – / × buttons

**Status:** `fixed-pending-release` — v284, PR #275 → `main` @ `68344dd` (2026-12-08); first tagged release containing it: TBD (card `t_8bd8858b` done)
**Symptom:** on a first-boot default layout the bottom-docked MIDI MONITOR is about 97 px wide and its title ran underneath the titlebar buttons; dragging any floating window narrow did the same.
**Component:** `src/ui.rs` — window titlebar (docked and float).
**Repro (pre-fix builds):** fresh config, look at the docked MIDI MONITOR title.
**Workaround (pre-fix builds):** widen the window.
**Follow-up (2026-12-11 report):** the monitor BODY blanked at the same narrow width — see KB-40 (v339, PR #339).

### KB-11 · Several plugins loaded at once: later chain rows flip to `failed`

**Status:** `fixed-pending-release` — v283, PR #273 → `main` @ `d4b9bc1` (2026-12-07); first tagged release containing it: TBD (card `t_09d5aa4e` done)
**Symptom:** loading four or more hosted plugins back-to-back on one track left later rows marked `failed` although the load log showed each plugin opened. Intermittent (1 hit, 3 non-repro) when filed; root-caused afterwards.
**Component:** `src/ui.rs` — `poll_vst_opens`. Cause: the “verdict landed” flag was per track but consumed per row, so one landed row orphaned a still-loading row.
**Repro (pre-fix builds):** `chain.pick` four plugins in quick succession on one track.
**Workaround (pre-fix builds):** none verified; load plugins one at a time.

### KB-12 · MCP `windows.open` acknowledged windows that do not exist

**Status:** `fixed-pending-release` — v285, PR #274 → `main` @ `71ad0ff` (2026-12-08); first tagged release containing it: TBD (card `t_48258de1` done)
**Symptom:** `windows.open {"id":"synth:N"}` on a track with no synth returned a success ack for a window that never registers, and the auto-open ack echoed a stale or foreign status line. (The reported `windows.close` returning null did not reproduce; a regression pin now locks it.)
**Component:** MCP window tools (`docs/MCP.md` write-ack contract).
**Repro (pre-fix builds):** call `windows.open` with `synth:N` for an unbound track and compare the ack with `windows.list`.
**Workaround (pre-fix builds):** treat `windows.list` as the truth for what is open.

### KB-13 · MASTER OUT spectrum caption collided with the 10k tick

**Status:** `fixed-pending-release` — v282, PR #277 → `main` @ `b6a83cd` (2026-12-08); first tagged release containing it: TBD (card `t_68076090` done)
**Symptom:** the word “spectrum” on the MASTER OUT x-axis overlapped the 10k frequency tick. Cosmetic.
**Component:** `src/ui.rs` — master spectrum axis labels.
**Repro (pre-fix builds):** open the MASTER OUT spectrum.
**Workaround:** none needed (visual only).

### KB-14 · Importing a large rack folder froze the whole GUI (and every MCP call)

**Status:** `fixed-pending-release` — v286, PR #278 → `main` @ `c8ee5c6` plus v288, PR #279 → `main` @ `260de7b` (2026-12-08) and the paint-pass follow-up v316, PR #314 → `staging` @ `06e9264` (2026-12-10); first tagged release containing them: TBD (cards `t_8fc836c2` + `t_907605f6` + `t_f19e15eb` done)
**Symptom:** importing a rack root with about 16,700 files indexed the tree on the UI thread: the GUI stalled for seconds and MCP calls failed with `-32002` (UI-thread timeout). The first fix (v286) moved the import scan to a worker thread; the follow-up (v288) did the same for the in-app file-write rescans that still walked the rack inline.
**Component:** rack indexing / rescan (`src/ui.rs` and the rack index lane).
**Repro (pre-fix builds):** import a folder with 10k+ files into the rack, or write a file into a large rack, and watch the GUI.
**Workaround (pre-fix builds):** import smaller sub-folders.
**Follow-up (2026-12-09 user report, card `t_f19e15eb` done):** the import call itself stopped blocking — the v286 fix held — but the GUI still dropped to ~19 fps for MINUTES while a 16k-file folder indexed: the rack PAINT pass laid out every row of the folder every frame (~45–70 ms of UI-thread work per frame). Fix: v316, PR #314 → `staging` @ `06e9264` (2026-12-10), rack-row virtualization — a 16k-file rack now keeps the frame budget while indexing runs.

### KB-15 · MCP `chain.pick` returned `not_found` on a fresh boot

**Status:** `fixed-pending-release` — v289, PR #281 → `main` @ `5d8b25b` (2026-12-08); first tagged release containing it: TBD (card `t_8174c3d6` done)
**Symptom:** an MCP client that booted slooper and called `chain.pick` got `not_found` for an installed plugin: the plugin scan only started once the MIXER CHAIN window was opened. Now `chain.catalog` / `chain.pick` start the scan themselves, `chain.pick` answers a retryable `busy` while it runs, and `not_found` is returned only after the scan has landed.
**Component:** MCP `chain.catalog` / `chain.pick`.
**Repro (pre-fix builds):** boot slooper with MCP on, call `chain.pick` before opening any chain window.
**Workaround (pre-fix builds):** open the chain window first (`windows.open {"id":"chain:1"}`).

### KB-16 · MCP surface cannot yet drive every hand-only feature

**Status:** `fixed-pending-release` — all four slices merged: slice 1 v290, PR #282 → `main` @ `ad8bb86` (2026-12-08; `transport.*` + `project.*`); slice 2 v292, PR #286 → `main` @ `1eaf339` (mixer solo / mute / record-arm, card `t_45065e92`); slice 3 v291, PR #285 → `main` @ `b377348` (arrangement clips, card `t_2775f909`); slice 4 v293, PR #287 → `main` @ `feccc161` (export/render, automation lanes, MIDI-bindings table, card `t_48c356ad`). Slices 2–4 landed on `main` and were back-merged into `staging` via v311, PR #307 (card `t_1006bee6`). The two MCP gaps filed afterwards also shipped: master-FX-chain addressing v313, PR #309 + same-day restore PR #313 (card `t_5dfd74f9`) and `instrument.bind` v315, PR #311 (card `t_3b5e2c10`). The registry now exposes 73 tools (`docs/MCP.md`, live-generated; re-counted 2026-12-17 against `origin/staging`). First tagged release containing them: TBD.
**Symptom (historical):** agents could not play, seek, save or load a project, edit arrangement clips, or toggle solo/mute/arm over MCP; later, master-FX-chain addressing and instrument instantiation were hand-only as well. All of that is now tool-covered.
**Component:** MCP tool surface (`docs/MCP.md`).
**Repro (historical):** call `tools/list` and compare with the GUI.
**Workaround:** n/a post-fix; pre-fix builds do those actions by hand in the app.

### KB-17 · Piano roll: dragging notes previews the WRONG pitch (old pitch keeps ringing)

**Status:** `fixed-pending-release` — v295, PR #289 → `staging` @ `e874661` (2026-12-08); first tagged release containing it: TBD (card `t_26d68e96` done; user report 2026-12-08)
**Symptom:** dragging notes up/down while holding LMB sometimes previewed the wrong pitch (a C sounding as Bb); releasing and re-clicking fixed it — until the next drag. The held-audition swap left the old pitch ringing.
**Component:** `src/ui.rs` — roll drag gesture (`roll_inner`) audition handling.
**Repro (pre-fix builds):** in the piano roll, drag notes vertically while holding LMB — the previewed pitch can lag the dragged note by a semitone or more.
**Workaround (pre-fix builds):** release and re-click the note to re-arm the preview.

### KB-18 · Pitch-bent notes tank performance; hosted VSTs bend to the wrong note

**Status:** `fixed-pending-release` — v297, PR #292 → `staging` @ `bd06ec3` (2026-12-09); first tagged release containing it: TBD (card `t_3ae5cef9` done; user report 2026-12-08)
**Symptom:** performance dropped dramatically around pitch-bended notes, and hosted VST instruments (e.g. Ultra) bent to the wrong note while the native sampler bent correctly. Root causes: a per-sample event push for every curve move far below 14-bit wire resolution, and wheel handling that ignored the plugin's own bend range.
**Component:** `src/audio/mod.rs` (`note_curve_events`) + the hosted-VST bend path.
**Repro (pre-fix builds):** play a curve-bent note on a hosted VST instrument — frame rate dips around the bend and the pitch lands on the wrong note.
**Workaround (pre-fix builds):** use the native sampler for curve bends, or flatten the curve.
**Re-report (2026-12-11, card `t_497ae33c` done):** the user reported that bends from the piano roll still were not reaching hosted plugins. v297's dedup did not cover the unadopted-range epoch — the host re-announced the bend range on every curve event of the first block after each plugin load, multiplying a dense drawn-curve stream ~7× and overflowing the per-block event pool, which silently ate the bends themselves. Completed by v333, PR #333 → `staging` @ `b126652` (2026-12-11); tracked as KB-38.

### KB-19 · Master spectrum: update rate / jitter depends on frequency — low frequencies responded slowly

**Status:** `fixed-pending-release` — both halves shipped: the update-rate half v294, PR #288 → `staging` @ `4fe2401` (2026-12-08; a power-domain EMA gives every band a uniform update rate, card `t_6975b887` done); the low-frequency-response half v326, PR #325 → `staging` @ `2b88d65` (2026-12-11; deep-band integration retuned, card `t_3538b47b` done; user re-report 2026-12-10). First tagged release containing them: TBD.
**Symptom:** the spectrum's update rate and jitter depended on frequency — lows lagged ~0.7 s and looked near-frozen frame-to-frame, highs jittered (independent short-window periodograms). v294 unified the update rate, but the deep-band integration windows (0.68–1.37 s) were left in place, so low frequencies still responded visibly slower than highs. v326 retuned the deep band: bass bursts now surface in ~0.5 s instead of ~1.4 s.
**Component:** master spectrum capture — per-band window bank + integration time constants.
**Repro (pre-fix builds):** open the MASTER OUT spectrum over a bass-heavy mix — low-band content responds to changes slower than the high bands.
**Workaround (pre-fix builds):** none.
**Note:** v326's trade-off is bounded and pinned: the spectrum's bottom quarter is slightly coarser in frequency (plateau floor 115 → 230 Hz); the two-tone separation and provenance guarantees were verified intact.

### KB-20 · Piano-roll "quantize" floored notes to the grid instead of snapping

**Status:** `fixed-pending-release` — v303, PR #298 → `staging` @ `f208555` (2026-12-09); first tagged release containing it: TBD (card `t_cc08ded0` done; found by SWEEP-R2 ROLL)
**Symptom:** the roll's quantize button used `div_euclid`, so note starts AND lengths always rounded DOWN — a note played slightly late was pulled a whole grid step early instead of to the nearest line.
**Component:** `src/midipat.rs` (`Pattern::quantize_grid`).
**Repro (pre-fix builds):** place a note just past a 16th-grid line and quantize — it jumps a full step early.
**Workaround (pre-fix builds):** nudge the note manually after quantizing.

### KB-21 · MCP `windows.resize` / `windows.move` acked rects the floating window never took

**Status:** `fixed-pending-release` — v305, PR #302 → `staging` @ `6aea30b` (2026-12-10); first tagged release containing it: TBD (card `t_34178526` done; found by SWEEP-R2 ROLL)
**Symptom:** on a floating dynamic window (roll, drums) the tools returned an ack carrying the requested rect, but the window never changed — `windows.list` and the screen disagreed with the ack. MASTER OUT only half-applied.
**Component:** MCP window tools (`windows.resize` / `windows.move`) → floating-window geometry application.
**Repro (pre-fix builds):** `windows.open {id:"roll"}` then `windows.resize {w:900,h:600}` — the ack says 900×600 while `windows.list` and the screen keep the old rect.
**Workaround (pre-fix builds):** resize by dragging the window; treat the ack as intent, not effect.

### KB-22 · Piano-roll Ctrl+wheel time-zoom was not pointer-anchored

**Status:** `fixed-pending-release` — v305, PR #300 → `staging` @ `707e710` (2026-12-09); first tagged release containing it: TBD (card `t_2f922cf4` done; found by SWEEP-R2 ROLL)
**Symptom:** Ctrl/Cmd+wheel over the roll changed `px_per_beat` without adjusting the scroll offset, so the zoom anchored at the LEFT edge — the bar under the cursor jumped away on every step.
**Component:** `src/ui.rs` — roll canvas wheel-zoom handling.
**Repro (pre-fix builds):** Ctrl+wheel over the roll with the pointer on a bar — the bar slides away as the view zooms.
**Workaround (pre-fix builds):** zoom with the pointer near the left edge, or re-center after each step.

### KB-23 · Roll: same-pitch overlapping notes were silently truncated on save+reload (data loss)

**Status:** `fixed-pending-release` — v308, PR #303 → `staging` @ `67c13b8` (2026-12-10); first tagged release containing it: TBD (card `t_a953b980` done; found by SWEEP-R2 ROLL)
**Symptom:** the in-memory pattern could hold two same-pitch notes with overlapping spans (Ctrl+V paste at the playhead, MCP `midi.note.set`); a .mid round trip cannot represent that, so after save+reload the earlier note was silently shortened and the song played differently from the one edited.
**Component:** pattern overlap policy — paste, `midi.note.set`, drag commit, and the .mid save/load path.
**Repro (pre-fix builds):** note C3 at tick 0 len 480; Ctrl+C/Ctrl+V at the playhead (same pitch, overlapping); save; reload — the earlier note is truncated.
**Workaround (pre-fix builds):** avoid same-pitch overlaps before saving; v308 enforces one overlap rule across paste / `midi.note.set` / drag commit.

### KB-24 · MCP `midi.get` returned a literal "{PPQ}"; `midi.note.set` silently grew patterns

**Status:** `fixed-pending-release` — v309, PR #304 → `staging` @ `e16cbc5` (2026-12-10); first tagged release containing it: TBD (card `t_0a8ebd86` done; found by SWEEP-R2 ROLL)
**Symptom:** `midi.get`'s tick documentation carried an unformatted `{PPQ}` placeholder (agents never saw the real PPQ = 480), and `midi.note.set` beyond the pattern end was accepted with an ack that never mentioned the pattern grew (e.g. to 53 bars / 106 s).
**Component:** MCP MIDI tools (`midi.get`, `midi.note.set`).
**Repro (pre-fix builds):** `midi.get` — read the literal `{PPQ}` in the ack; `midi.note.set` with a start past the pattern end — the pattern grows with no echo.
**Workaround (pre-fix builds):** PPQ is 480; after an out-of-range `note.set`, re-read `midi.get` to see the new length. v309 returns the real PPQ, echoes growth, and caps at 64 bars.

### KB-25 · Roll performance: select-all on a 10k-note pattern painted ~337 ms/frame

**Status:** `fixed-pending-release` — v319, PR #318 → `staging` @ `49d2afd` (2026-12-10); first tagged release containing it: TBD (card `t_02e5426a` done; SWEEP-R2 ROLL→PERF hand-over)
**Symptom:** with all 10k notes of a dense pattern selected, each frame cost ~337 ms (debug build; ~6× the unselected 57 ms) — per-note end-cap decoration dominated the paint pass.
**Component:** `src/ui.rs` — roll note painting (selection end-caps).
**Repro (pre-fix builds):** 10k-note pattern, zoomed to density, Ctrl+A — frame time jumps ~6×.
**Workaround (pre-fix builds):** deselect before heavy edits; v319 caps per-note end-cap decoration on dense views.

### KB-26 · Plugin scan double-counted bundles behind symlinked scan roots

**Status:** `fixed-pending-release` — v310, PR #306 → `staging` @ `469ae9da` (2026-12-10); first tagged release containing it: TBD (card `t_5a939624` done; found by SWEEP-R2 PLUGINS)
**Symptom:** `chain.catalog` listed the same plugin bundle multiple times when scan roots overlapped through symlinks (e.g. `/usr/lib64` → `lib`: 68 catalog entries for 61 unique plugins — 7 dupes).
**Component:** plugin scan / catalog de-duplication + the `chain.pick` name rule.
**Repro (pre-fix builds):** a host with symlinked VST3 roots — count `chain.catalog` entries by basename vs total.
**Workaround (pre-fix builds):** none needed for stability; the duplicates were cosmetic in the picker. v310 de-dupes bundles reached via symlinked roots.

### KB-27 · LIGHT theme: fixed-literal tones fell far below the 3:1 contrast floor

**Status:** `fixed-pending-release` — v317, PR #315 → `staging` @ `3a1a159` (2026-12-10); first tagged release containing it: TBD (card `t_ec6abdf8` done; found by SWEEP-R2 UI)
**Symptom:** switching to the light theme flipped the panels but a set of colors stayed fixed dark-theme literals: the hamburger menu (1.6:1), REC/preview/kind badges (1.3–2.2:1) and dim captions (2.1–2.9:1) — all far below the 3:1 floor.
**Component:** theme layer — LIGHT palette tones for fixed-literal UI colors.
**Repro (pre-fix builds):** Settings ▸ theme → light; inspect the hamburger icon and badge contrast.
**Workaround (pre-fix builds):** stay on the dark theme; v317 clears the 3:1 floor for the swept literals.

### KB-28 · minimal theme: frameless buttons fused into run-on text

**Status:** `fixed-pending-release` — v320, PR #317 → `staging` @ `3d80d28` (2026-12-10); first tagged release containing it: TBD (card `t_7088e9b2` done; found by SWEEP-R2 UI)
**Symptom:** the `minimal` theme set `button_frame=false` with tight spacing, so adjacent action buttons lost every affordance and read as one run-on sentence ("Save Save as Load More…", "Cancel Export").
**Component:** theme layer — minimal-theme button tones (resting fill).
**Repro (pre-fix builds):** Settings ▸ theme → minimal; look at any button row.
**Workaround (pre-fix builds):** use the default theme; v320 gives minimal buttons a quiet resting fill.

### KB-29 · minimal theme: drum step grid — unlit cells were invisible

**Status:** `fixed-pending-release` — v314, PR #310 → `staging` @ `8258bca` (2026-12-10); first tagged release containing it: TBD (card `t_b516be0d` done; found by SWEEP-R2 UI)
**Symptom:** with the `minimal` theme the DRUM MACHINE window showed the pad rows but the 16 step cells painted as a blank black area — `button_frame=false` swallowed the explicit step fill (hover tooltips and clicks still worked; nothing was visible).
**Component:** theme layer — minimal-theme drum step-grid paint.
**Repro (pre-fix builds):** Settings ▸ theme → minimal; open the DRUM MACHINE window.
**Workaround (pre-fix builds):** use the default theme; v314 makes the step grid visible under minimal / frameless themes.

### KB-30 · minimal theme: the mixer strip tail row was clipped away

**Status:** `fixed-pending-release` — v312, PR #308 → `staging` @ `7e43f2c0` (2026-12-10); first tagged release containing it: TBD (card `t_171f4c92` done; found by SWEEP-R2 UI)
**Symptom:** with the bundled `minimal` theme, every docked MIXER strip lost its whole bottom row — the synth chip, **Route**, **SC** and the "+" lane button — at the default strip height (a 2–3 px sliver remained). Two spacing causes: the theme's `button_padding.y` was pinned next to the built-in interact-size pin, and `text.scale` grew the widget heights past the frozen row height. Any theme setting `spacing.button_padding` hit this.
**Component:** `src/ui.rs` — `mixer_strip` tail-row layout under theme spacing / text.scale.
**Repro (pre-fix builds):** select the `minimal` theme at default strip height — the tail row is clipped.
**Workaround (pre-fix builds):** use the default theme or grow the strip height; v312 fits the tail row inside the strip for any theme spacing.

### KB-31 · Master spectrum froze frequently and refreshed at an inconsistent rate

**Status:** `fixed-pending-release` — v324, PR #322 → `staging` @ `fc3f83d` (2026-12-10); first tagged release containing it: TBD (card `t_edcb0e30` done; user report 2026-12-10)
**Symptom:** the MASTER OUT spectrum froze frequently and updated at an inconsistent rate (user report: "frequently freezing and not updating at a consistent rate").
**Component:** master spectrum display refresh — tier-paced refresh + full-drain catch-up.
**Repro (pre-fix builds):** watch the MASTER OUT spectrum during playback — visible stalls and uneven cadence.
**Workaround (pre-fix builds):** none.

### KB-32 · INPUTS/OUTPUTS pickers listed only the dummy sink

**Status:** `fixed-pending-release` — v322, PR #324 → `staging` @ `f1cac0d` (2026-12-10); first tagged release containing it: TBD (card `t_f69fcfb4` done; user report 2026-12-10)
**Symptom:** the I/O pickers showed only the dummy sink. Diagnosis (verified live — not a VM artifact): all ALSA cards sat on `Active Profile: off` (a stale WirePlumber default profile), so slooper's deliberate hidden-device filter hid every client on an off card — correctly, but nothing ever SAID so, leaving exactly the dummy sink, silently.
**Component:** `src/ports` device filtering + the I/O picker UI.
**Repro (pre-fix builds):** a host whose sound cards are profile-off (common after a WirePlumber profile change) — open INPUTS/OUTPUTS.
**Workaround (pre-fix builds):** re-enable the card profile at the system level. v322 adds a dummy-only banner + an "N disabled devices hidden" row with per-card Enable, so the state is honest and recoverable in-app.

### KB-33 · Master-spectrum analysis tools: hold-click readout + peak-keep gaps (audit done)

**Status:** `fixed-pending-release` — audit + fix shipped: v328, PR #327 → `staging` @ `26a93eb` (2026-12-11; card `t_9e97f5cb` done), plus the audit's frame-cost follow-up v329, PR #328 → `staging` @ `019c7ed` (card `t_b8e71eeb` done). First tagged release containing them: TBD. User report 2026-12-10: "analysis tools either don't work, are buggy, aren't present (no toggle for displaying permanent peak, etc), or also cause freezing."
**Symptom:** the audit (live captures, both themes, production pump) verdict: the hold-click frequency+level readout works; the peak-hold trace works but was undiscoverable — its only affordance was a bare "pk" glyph, there was no labelled keep-peaks toggle and no one-click clear; LINE-mode drawing was a frame-eater (1023 bezier shapes per curve per frame). The freeze half of the report was already fixed under KB-31 / v324.
**Component:** master spectrum inspect tools (hold-click readout, peak hold/keep, trace-row controls).
**Repro (pre-fix builds):** hold-left-click on the spectrum; look for a keep-peaks toggle; exercise the tools during playback.
**Workaround (pre-fix builds):** none. v328 adds a labelled keep-peaks checkbox + a one-click clear button (clear wipes the held peaks without disarming hold) and retires the bare "pk" glyph; v329 batches LINE-mode curves into one mesh per curve.

### KB-34 · Window headbar: pressing a tab or header control flashed the blue dock preview

**Status:** `fixed-pending-release` — v321, PR #321 → `staging` @ `4807c50` (2026-12-10); first tagged release containing it: TBD (card `t_0e25f705` done; user report 2026-12-10)
**Symptom:** pressing a tab or any header control on a window flashed the blue dock-preview overlay even when no drag was happening.
**Component:** `src/ui.rs` — window header press handling (the dock carry is now armed on travel/hold only).
**Repro (pre-fix builds):** press any tab/header button on a dockable window — a blue flash paints.
**Workaround (pre-fix builds):** none needed (visual only).

### KB-35 · Settings listed "theme issues (N)" where diagnostics do not belong

**Status:** `fixed-pending-release` — v323, PR #319 → `staging` @ `6c07a9b` (2026-12-10); first tagged release containing it: TBD (card `t_ee4574f7` done; user report 2026-12-10)
**Symptom:** Settings ▸ GUI carried a "theme issues (N)" collapsible list (right above the latency row) — theme diagnostics do not belong in Settings; users read it as a settings feature.
**Component:** `src/ui.rs` — Settings window; theme diagnostics moved to the status echo.
**Repro (pre-fix builds):** open Settings ▸ GUI on a host with theme diagnostics.
**Workaround (pre-fix builds):** n/a. v323 retires the list; diagnostics stay reachable through the status echo.

### KB-36 · Settings version row misread as "v130" (frozen dev-chain row)

**Status:** `fixed-pending-release` — v325, PR #323 → `staging` @ `671a5cb` (2026-12-10); first tagged release containing it: TBD (card `t_3b671b9d` done; user report 2026-12-10)
**Symptom:** the Settings footer rendered the frozen `INTERNAL_VERSION` constant ("v130", frozen since v217 to stop renumbering churn) under the label "dev chain:", promising a chain number it no longer carried — the row read as a stale version (stale by ~191 dev passes at filing). Lineage: first mitigated at v91, frozen at v217 (card `t_e894ae51`), demoted at v262 — the freeze is only honest if the row stops claiming to be the chain.
**Component:** `src/ui.rs` settings footer + `src/lib.rs` `INTERNAL_VERSION`.
**Repro (pre-fix builds):** open Settings — the version row reads "v130" / a frozen dev-chain number on any current build.
**Workaround (pre-fix builds):** judge freshness from the build stamp / release page, not the dev-chain row. v325 retires the frozen row; the build-stamp base carries the truth.

### KB-37 · Piano synth: above D6 the default piano jumped multiple octaves up

**Status:** `fixed-pending-release` — v332, PR #330 → `staging` @ `1efe10a` (2026-12-11); first tagged release containing it: TBD (card `t_a4500f4a` done; user report 2026-12-11)
**Symptom:** user report, verbatim: "Above D6, the default piano synth suddenly jumps multiple octaves up incorrectly." Every key above D6 on the built-in piano synth sounded ~4.6 octaves sharp. Root cause: the soundfont builder measured the top-zone sample's natural pitch with a candidate range that stopped below the sample's true fundamental, locked onto a noise component, and stored the wrong pitch; the player's rate law then transposed every high key from that wrong value.
**Component:** `synths/piano.rs` sample-blob pitch data + `tools/build_piano.py` measurement.
**Repro (pre-fix builds):** play any key above D6 (e.g. F6, C7, C8) on a track bound to the default piano synth — the pitch jumps multiple octaves up; keys at or below D6 are unaffected.
**Workaround (pre-fix builds):** none; stay at or below D6, or use another instrument.

### KB-38 · Pitch bend from the piano roll not reaching hosted plugins (re-report of KB-18)

**Status:** `fixed-pending-release` — v333, PR #333 → `staging` @ `b126652` (2026-12-11); first tagged release containing it: TBD (card `t_497ae33c` done; user re-report 2026-12-11 of the KB-18 family)
**Symptom:** user re-report, verbatim (typo kept): "for some reason, pitch bend MIDI commands specifically aren't being sent to plugins and/or receieved properly; initial guess is it's caused by recent changes to pitch bend logic in the piano roll." KB-18's v297 fix was incomplete: on the first block after each plugin load the host re-announced the bend range on EVERY curve event, multiplying a dense drawn-curve stream ~7× and overflowing the per-block event pool — the overflow silently ate the bends themselves (and anything after them in the block). A float-rounding defect also announced one semitone too much range for integer-boundary curves.
**Component:** `src/vsthost.rs` bend-range mirror (RPN0 announce) + the hosted-plugin per-block event queues.
**Repro (pre-fix builds):** with a freshly loaded hosted instrument, draw a steep pitch curve (or a glide) on a note and play — the plugin receives little or no bend.
**Workaround (pre-fix builds):** none verified.

### KB-39 · Project assets emptied themselves ~2 s after every recording

**Status:** `fixed-pending-release` — v339, PR #337 → `staging` @ `60687b9` (2026-12-12); first tagged release containing it: TBD (card `t_5aa12cff` done; user report 2026-12-11)
**Symptom:** user report, verbatim: "Project assets instantly empty themselves soon after being added, causing the project assets to always be empty." The pinned project-assets section inferred membership from `dirty` + "file absent from the rack"; a committed take is written into the record folder inside a rack folder, so the 2 s rack fingerprint poll absorbed the file and the filter dropped the row. Loaded projects lost their takes the same way.
**Component:** `src/ui.rs` — `rack_body` project-assets filter + the `Asset.project` membership flag (saved in the project file).
**Repro (pre-fix builds):** record a take (or bounce / merge in the piano roll) while the record folder sits inside a rack folder; the project-assets section empties about 2 s later.
**Workaround (pre-fix builds):** the take file stays on disk in the rack folder — reach it from the rack list. Projects saved before v339 load their old takes as non-project (membership cannot be rebuilt from disk); only takes made on v339+ carry the flag.

### KB-40 · MIDI MONITOR body rendered blank when the window was too narrow (body half of KB-10)

**Status:** `fixed-pending-release` — v339, PR #339 → `staging` @ `a808138` (2026-12-12); first tagged release containing it: TBD (card `t_b548bab9` done; user report 2026-12-11)
**Symptom:** user report, verbatim: "The MIDI monitor just shows empty if it doesn't have enough horizontal space to fully render everything." Each log row was one non-wrapping line; the fixed timestamp + event-name prefix (~141 px) overflowed the ~90 px stock body, so every trailing label was clipped away. KB-10 fixed the title; this is the body of the same narrow window.
**Component:** `src/ui.rs` — `midi_msg_row` (the one row painter for the last-message frame and the log).
**Repro (pre-fix builds):** fresh config, receive MIDI with the monitor at its stock docked width — the panel looks empty although entries exist.
**Workaround (pre-fix builds):** widen the monitor window.

### KB-41 · Mouse wheel went to the piano roll (or timeline) through a window covering it

**Status:** `fixed-pending-release` — v385, PR #393 → `staging` @ `3f4a706` (2026-12-13); first tagged release containing it: TBD (card `t_c3d6ff65` done; user report 2026-12-13)
**Symptom:** user report, verbatim: "some subwindows are always winning, like if piano roll is open under the synth selector, scrollwheel always interacts with the piano roll instead." The roll's wheel router tested raw rect containment, not which window is on top at the pointer; the timeline Ctrl-zoom / Shift-pan claims and automation-node wheel bends had no "is a window covering me" test either.
**Component:** `src/ui.rs` — wheel-ownership helpers (`wheel_over` / `wheel_layer_owns` / `wheel_uncovered`) used by the roll router, the global wheel pre-pass, the timeline claims and the automation manager.
**Repro (pre-fix builds):** open the piano roll, open a synth/picker window over part of it, wheel over the picker — the roll zooms/scrolls instead.
**Workaround (pre-fix builds):** move or close the piano roll while using the covering window.

### KB-42 · Confirm dialogs did not block keyboard shortcuts behind them

**Status:** `fixed-pending-release` — v356, PR #358 → `staging` @ `5c4ae3d` (2026-12-13); first tagged release containing it: TBD (card `t_e816e1c2` done; sweep finding, P3)
**Symptom:** with a destructive "are you sure?" dialog open (e.g. *Remove child track?*, *Delete asset?*), Space started the transport and Delete/Backspace, Ctrl+S and clipboard keys still acted behind it — only Esc was intercepted.
**Component:** `src/ui.rs` — `handle_shortcuts` and the piano-roll key block (both now return while a confirm is pending).
**Repro (pre-fix builds):** trigger *Delete asset?*, press Space — playback starts behind the dialog.
**Workaround (pre-fix builds):** answer the dialog with the mouse before using the keyboard.

### KB-43 · MCP `transport.set` seconds/bar silently seeked to sample 0 before the audio engine was ready

**Status:** `fixed-pending-release` — v346, PR #346 → `staging` @ `ee021ce` (2026-12-12); first tagged release containing it: TBD (card `t_30d44b78` done; sweep finding, P3)
**Symptom:** while the engine sample rate was unknown (boot window, or a null-audio run) `transport.set` with `seconds` or `bar` moved the playhead to sample 0 (bar N → sample N-1) and the ack echoed it as observed; `playing:true` and the sibling `clips.move` / `clips.split` position inputs already refused with `busy`.
**Component:** `src/ui/mcp_transport.rs` — the `transport_set` rate guard, now also covering seconds/bar.
**Repro (pre-fix builds):** call `transport.set{seconds: 5}` right after launch, before the audio engine reports a rate.
**Workaround (pre-fix builds):** retry the seek once the app has finished starting.

### KB-44 · Snap 1/N entry row committed a half-typed denominator on focus loss

**Status:** `fixed-pending-release` — v1052, PR #777 → `staging` @ `1231df5` (2026-12-19); first tagged release containing it: TBD (card `t_16c03439` done; found by the 2026-12-13 batch's snap-fractions audit hunt)
**Symptom:** typing a denominator into the custom-snap `1/N` entry row and then clicking a built-in or saved grid row (e.g. *eighth note*) saved and selected the typed `1/N` instead of the row you clicked: the entry row committed on focus loss, after the row loop of the same frame had already run.
**Component:** `src/ui.rs` — the snap `1/N` entry row. It now commits only on Enter or the save button, as the field's own hover text already said; picking a built-in or saved row discards the abandoned draft.
**Repro (pre-fix builds):** type `7` in the `1/N` box, then click *eighth note* — the grid becomes 1/7 and a stray fraction is saved.
**Workaround (pre-fix builds):** re-pick the intended grid row afterwards and delete the stray saved fraction from the selector.
**Note:** after an outside-click close the typed text stays in the shared field buffer as inert scratch — there is no commit path without Enter or the save button.

### KB-45 · Analog column mixer: the identity tape and end cheeks painted under the floating window

**Status:** `fixed-pending-release` — v1056, PR #779 → `staging` @ `cf8449c` (2026-12-19); first tagged release containing it: TBD (card `t_b0be63af` done; found by the 2026-12-13 batch's cables audit hunt)
**Symptom:** with the bundled `analog` theme, a floating column-view mixer never showed the colored track tape or the walnut end cheeks — both were drawn on the background layer, beneath the mixer window. The docked strip tape always painted.
**Component:** `src/theme/overlay.rs` — layer routing for the column-mixer head and column surfaces (they now ride the mixer window's own layer, like the docked strip).
**Repro (pre-fix builds):** Settings ▸ theme → analog, float the column-view mixer — no tape, no cheeks.
**Workaround (pre-fix builds):** dock the mixer; the docked strip tape painted correctly. Visual only.

### KB-46 · Master-spectrum hover legend named "teal", which the analog ramp does not contain

**Status:** `fixed-pending-release` — v1053, PR #772 → `staging` @ `ea2e78c` (2026-12-18); first tagged release containing it: TBD (card `t_72e54bdc` done; found by the 2026-12-13 batch's analog-theme audit hunt)
**Symptom:** the spectrum hover help read `teal = quiet · warm = loud` on every theme, but the analog theme's spectrum ramp runs amber → cream — the legend named a hue that is not on the panel. The text was one fixed string, so a theme author could not correct it.
**Component:** `src/ui.rs` — the spectrum hover text shared by both spectrum placements. It now reads `dim = quiet · bright = loud`, which holds on any ramp.
**Repro (pre-fix builds):** switch to the analog theme and hover the MASTER OUT spectrum.
**Workaround (pre-fix builds):** none needed (copy only).

### KB-47 · Shift+wheel over docked panels panned the arrangement timeline behind them

**Status:** `fixed-pending-release` — v1057, PR #776 → `staging` @ `c2ece01` (2026-12-19); first tagged release containing it: TBD (card `t_80caad3d` done; found by the 2026-12-13 batch's wheel audit hunt)
**Symptom:** Shift+wheel over a docked rack, MIDI bindings, MIDI monitor, master, automation, chain or synths-picker panel still panned the arrangement timeline, contradicting the documented rule that the wheel goes to the window under the cursor. The Ctrl/Cmd+wheel half of the leak had already been closed on 2026-12-14; this entry is the Shift half. The floating-window case is KB-41.
**Component:** `src/ui.rs` — the wheel pre-pass router's Shift branch now yields to any visible docked window.
**Repro (pre-fix builds):** dock the rack (or any panel above), hold Shift and wheel over it — the timeline pans.
**Workaround (pre-fix builds):** none verified.

### KB-48 · Overlap cleanup could redirect a selected pitch-curve point to another note

**Status:** `fixed-pending-release` — v1062, PR #782 → `staging` @ `2756af8` (2026-12-19); first tagged release containing it: TBD (card `t_f304a315` done; follow-up to the index-based note-deletion fix `t_b89a1a36`, v1001)
**Symptom:** after the roll's overlap cleanup removed a note, a selected pitch-curve point kept its old note index and could end up selecting a point on a different note, with stale curve dots left painted.
**Component:** `src/ui.rs` — `roll_fix_overlaps`. The selection now follows its note through the cleanup (and is dropped when its note is removed), and the curve-dot paint cache is cleared.
**Repro (pre-fix builds):** select a curve point, then run an edit whose overlap cleanup removes a note — the selection can land on another note's point.
**Workaround (pre-fix builds):** none verified; re-select the point after any overlap cleanup.

### KB-49 · Automation paste and duplicate landed one sample off the custom snap line

**Status:** `fixed-pending-release` — v999, PR #755 → `staging` @ `8b3360e` (paste) and v1000, PR #759 → `staging` @ `e348b92` (duplicate), both 2026-12-17; first tagged release containing them: TBD (cards `t_5ea63549` + `t_1751c15d` done)
**Symptom:** with a custom `1/N` snap on, pasted automation nodes truncated the snapped position instead of rounding it (custom 1/7 at 44.1 kHz / 121 BPM: sample 12,495 instead of the 12,496 grid line), and Ctrl+D duplicate stepped by a rounded unit, so chained duplicates drifted off the grid (seven from zero reached 87,472 instead of line 7 at 87,471). Canvas placement and arrow-key nudge already used the custom lines.
**Component:** `src/ui.rs` — `auto_paste_nodes_at` and `auto_duplicate_node`. Built-in snaps, snap-off, bars mode and the 10 ms fallback are unchanged.
**Repro (pre-fix builds):** set custom 1/7, copy a node and paste it; or Ctrl+D a node repeatedly — positions miss the snap lines by a sample.
**Workaround (pre-fix builds):** place or arrow-nudge nodes on the canvas, which used the custom lines.

### KB-50 · Roll sweep hover omitted the legacy-glide case

**Status:** `fixed-pending-release` — v1054, PR #770 → `staging` @ `cbb1632` (2026-12-18); first tagged release containing it: TBD (card `t_f94e8b7f` done; found by the in-app copy audit `t_758d69ae`)
**Symptom:** the roll hint's hover said Shift+right-drag sweeps away "every note the pointer crosses", but the sweep also deletes legacy glides it crosses in the legacy glide lane (the status echo already counted them, and `docs/USAGE.md` documented it).
**Component:** `src/ui.rs` — the roll hint hover text; the hover now names the legacy-glide case.
**Repro (pre-fix builds):** read the roll hint hover; sweep across a legacy glide.
**Workaround (pre-fix builds):** none needed (copy only).

### KB-51 · Space Echo native GUI: knob captions overlapped their neighbours at the default window width

**Status:** `fixed-pending-release` — v1068, PR #797 → `staging` @ `daf14d4` (2026-12-19); first tagged release containing it: TBD (card `t_aa6b2b50` done; found by the v1066 native-FX measure pass `t_82fc8c0e`)
**Symptom:** the Space Echo effect's custom-GUI knob captions overlapped along the knob row at the default window width — e.g. `time 380ms 0.38 s` painted at x=14.4..99.6 px over `feedbk 62% 0.62` at x=80.5..155.5 px (~19 px), and `feedbk` under `tone 3.6kHz 3600.00 Hz` (~30 px): the knobs sit on a 64 px pitch but the captions are 70-110 px wide, so neighbours collide across the row.
**Component:** `effects/space_echo.rs` — layout only: the odd knobs now sit one caption line (15 px) lower so the host captions no longer collide; the canvas, preset row and `want_height` follow. Audio is untouched. Pin `v1068_space_echo_knob_captions_never_overlap` asserts pairwise non-overlap of the painted caption glyph meshes.
**Repro (pre-fix builds):** open the Space Echo effect at the default window width — adjacent knob captions overlap.
**Workaround (pre-fix builds):** none needed (cosmetic only).

### KB-52 · Windows popup listed unchecked rows for closed plugin windows that could not be reopened

**Status:** `fixed-pending-release` — v1083, PR #822 → `staging` @ `8fd2fa50` (2026-12-20); first tagged release containing it: TBD (card `t_d703de12` done; filed from card `t_2d56f83b`)
**Symptom:** the top-bar **Windows** popup kept an unchecked row for every closed effect, VST and VST-effect window. Ticking such a row did nothing, because those windows need a live plugin instance to reopen. The separate Ctrl+K palette already left these closed targets out.
**Component:** `src/ui.rs` — one shared predicate (`win_unreachable()`: closed and not reopenable) now decides the roster for both the popup and the Ctrl+K palette. Open rows keep their close checkbox; closed rows that can be reopened (chain, synth, synths) stay listed. Pins `v1083_*` drive a real popup frame and the single-home predicate, and were proven red before the fix.
**Repro (pre-fix builds):** open an effect or plugin window, close it, then open the top-bar Windows popup — an unchecked row for it is still listed and ticking it does not reopen the window.
**Workaround (pre-fix builds):** none verified; the dead row is a roster defect, so leave it unticked.

### KB-53 · Native kit synth: `+ add pad` was clipped out of view at the default window size

**Status:** `fixed-pending-release` — v1086, PR #825 → `staging` @ `2df62a82` (2026-12-20); first tagged release containing it: TBD (card `t_a17e16ce` done — the native-synth overlap sweep; same class as KB-51)
**Symptom:** on the native synth windows' kit view the `+ add pad` button sat inside the clipped pad list, so it never painted in the open frame at the 490×430 default (the sweep measured the add row landing below the synth body's clip edge).
**Component:** `src/ui.rs` kit preset toolbar — `+ add pad` now follows `stock kit` in the toolbar, outside the clipped list, through the shared renderer. The 16-pad cap, tooltip, status echo and preset behavior are unchanged. Pin `v1086_*` drives real frames at 490×430, 853×600 and 560×380 and checks toolbar order, disjoint bounds and that a click adds a pad. The sweep's post-fix survey (24 synth, sampler and drum cases) found no overlapping visible glyph pair.
**Repro (pre-fix builds):** open a native kit synth at the default window size — `+ add pad` is not visible.
**Workaround (pre-fix builds):** none verified (the sweep found the button unpainted at every size it checked).

### KB-54 · Native `fm` synth kit: the `100` pad velocity value is cut off at the synth body's lower edge

**Status:** `fixed-pending-release` — v1106, PR #858 → `staging` @ `c0f508e7` (2026-12-20); first tagged release containing it: TBD (card `t_e64e83c3` done; found by the native-synth overlap sweep `t_a17e16ce`; the fix built on the scroll containers of PR #846, v1093, merged 2026-12-20 @ `a542536c`)
**Symptom:** at the 490×430 default window size the pad's `100` velocity value was clipped at the lower edge of the synth body. At the minimum window part of the kit pad list sat in a dead zone that no scroll position could bring into view.
**Component:** `src/ui.rs` kit list sizing (native synth windows). The kit pad list's inner scroll area now never claims more height than the room the body offers (capped slot, `min_scrolled_height` set to match, one pad row as the floor), so the last row's readout can be scrolled fully into view. Pins `v1106_*` drive real frames at the default and minimum sizes. Since v1248 ([#1069](https://github.com/actually-god/slooper/pull/1069), `staging` only) that inner scroll area is gone: the window's single scrollbar moves the pad list.
**Repro (pre-fix builds):** open the native `fm` synth at its default 490×430 size and look at the kit pad row — the `100` velocity is cut at the bottom edge.
**Workaround (pre-fix builds):** none verified.

### KB-55 · Sample editor: shortening the output, then dragging the fade-out ring, jumps the fade to almost the full length

**Status:** `fixed-pending-release` — v1152 / [#911](https://github.com/actually-god/slooper/pull/911) on `staging` (`3b2d2127`); audit G1 (`t_0d6bf7f1`).
**Symptom:** with the sample shortened by stretch (×0.50, 100 → 50 ms, Keep pitch off), press the 20 ms fade-out ring on the sample canvas and drag it 14 pt right: the fade should shorten to ~17.87 ms, but it commits **67.87 ms** — it covers the whole 50 ms output. The same drag on an unstretched sample shortens normally.
**Component:** `src/ui.rs` — the fade-ring drag in `sample_edit_window`: the drag used the longer of the source and edited lengths; v1152 measures the fade from the same edited endpoint used to paint the ring.
**Repro (pre-fix):** Edit sample on a 100 ms sample → stretch ×0.50, Keep pitch off → drag the fade-out ring right by 14 pt (at 1080×640 and at the 780×480 minimum).
**Workaround:** type the fade-out value in the numeric field.
**Evidence limit:** headless egui frames on a scratch project (real *Edit sample* window, 48 kHz WAV); no native input or audio claim.

### KB-56 · Sample editor: overlapping or near-miss fade grips pick the wrong edit

**Status:** `fixed-pending-release` — v1154 / [#915](https://github.com/actually-god/slooper/pull/915) (`b6d06e63`) separates overlapping grips; v1153 / [#912](https://github.com/actually-god/slooper/pull/912) (`0291dd04`) requires the initial press to hit. Both are on `staging` (audit G2/G3).
**Symptom:** (a) with 50 ms fades on a 100 ms sample both rings paint at the same spot — dragging left only ever changes the fade-in (50 → 40.09 ms); at the painted grip of a 2 ms *Flat* fade, a 65 pt vertical drag changes its **duration** (to 1 ms) instead of its **shape**. (b) a press that misses a ring is correctly ignored, but the first held mouse move that crosses the ring arms it mid-drag, and the release commits a fade change (35 ms ring → 27.38 ms) that the user never grabbed.
**Component:** `src/ui.rs` — the fade-ring and shape-grip hit testing in `sample_edit_window`. Colliding grips are separated and the nearest painted target wins; a held move alone cannot capture it.
**Repro (pre-fix):** (a) Edit sample on a 100 ms sample, set both fades to 50 ms, drag the shared ring left. (b) Press 15 pt right of the 35 ms fade-in ring, move left onto the ring, release.
**Workaround:** use the numeric fade fields (and the shape picker) instead of the canvas grips.
**Evidence limit:** headless egui only (1080×640 and 780×480); no native pointer input.

### KB-57 · Sample editor: Keep pitch can make a rightward stretch come out shorter than the source

**Status:** `fixed-pending-release` — v1156 / [#938](https://github.com/actually-god/slooper/pull/938) on `staging` (`2d515e71`); audit G9. The 96,000-frame sine at ×1.1509 renders 110,486 frames with Keep pitch in the fix evidence (previously 89,088).
**Symptom:** dragging the stretch marker right from a 2.00 s sample to ×1.1509 with the default **Keep pitch** on releases at 89,088 frames (**1.86 s**) — shorter than the source, with the marker left of where it started. The identical gesture with Keep pitch off gives 110,487 frames (2.30 s).
**Component:** `src/sample_edit.rs` — the WSOLA time-stretch path can stop before the requested length (distinct from the held-drag marker lag and viewport reach noted under the observations below).
**Repro (pre-fix):** a 96,000-frame 48 kHz sine (deterministic fixture) → Edit sample at the 780×480 minimum → drag the stretch marker from x674 to x778 with Keep pitch on.
**Workaround:** turn Keep pitch off if preserving the pitch is not needed. Entering the same ratio in the slider does not bypass the pitch-preserving renderer.
**Evidence limit:** one deterministic sine fixture; not a claim about other material or about audio quality.

### KB-58 · Sample editor: clip vs. sample edit scope was unclear

**Status:** `fixed-pending-release` — [#939](https://github.com/actually-god/slooper/pull/939) corrected `docs/USAGE.md` on `staging` (`6ca2abd6`). The separate clip-name and Sample-caption hover update, v1158 / [#923](https://github.com/actually-god/slooper/pull/923) (`0913c15dd6`), also landed on `staging`. It distinguishes clip-only gain and fades from shared Sample-tool edits and keeps the right-click hint. It does not change the envelope attack hover.
**Symptom:** the old guide said other clips kept their own view of a shared sample. Sample edits actually affect all clips using that asset; clip gain and clip fades are independent. The historical envelope attack hover also pointed to an “attack skip below” that sat above it. The shared ADSR hover on `staging` now says “NOT attack skip” without a direction (v1142 / [#899](https://github.com/actually-god/slooper/pull/899)).
**Component:** `docs/USAGE.md` § Editing samples; clip-name/Sample-header hovers in `src/ui.rs`; shared ADSR hover in `src/ui/sample_envelope_controls.rs`.
**Repro:** use two clips that share one sample. Compare what the clip-gain/fade controls and Sample tools affect, then read the header hovers and the guide for that build.
**Workaround:** use the corrected staging guide to distinguish clip-only gain and fades from shared sample edits. Neither changes the original audio file on disk.

### KB-59 · Native FM kit: the sound picker and velocity controls sit below the pad name

**Status:** `fixed-pending-release` — v1135 / [#891](https://github.com/actually-god/slooper/pull/891) on `staging` (`0e2466dc`). Headless baseline: `9ee2f474` and `19932d18` (alignment sweep `t_93d0f95b`).
**Symptom:** in the first kit pad row, the sound picker sits 9.0 egui points below the name field and note chip; the velocity controls sit about 4.3 points below. This is a row alignment problem, separate from the velocity clipping in KB-54.
**Component:** the pad rows in the native synth window (`src/ui.rs`).
**Repro:** On a build of either staging commit above, bind the bundled **fm** synth to a track from its **♪ synth** picker and open its parameter window. Float it at its default size (490×430). On the first pad row, compare the vertical centres of the name field, sound picker and velocity slider/value. In a 1440×853 headless viewport the sweep measured y=392.50 / 401.50 / 396.75 respectively; the expected difference is at most 1 egui point. Use the visible portion of the row (scroll if needed).
**Workaround:** none verified; this is a layout issue.
**Evidence limit:** before/after measurements are headless, not native Linux or Windows desktop results. The v1135 pins cover the adjacent FM preset, sampler and drum alignment observations too. KB-54 is the separate kit-list clipping fix.

### KB-60–KB-71 · Additional verified findings

KB-60–KB-71 have fixes on `staging`. The repros below describe builds without those fixes; the latest tagged release does not include them.

| ID | Component and symptom | Status | Repro / workaround |
| --- | --- | --- | --- |
| KB-60 | **F9 can be learned for an action it never triggers** (Keyboard bindings) | `fixed-pending-release` — [#980](https://github.com/actually-god/slooper/pull/980) (`5324dd36`) | Before the fix, learn F9 for Toggle Snap, then press it: mixer layout changes instead. Use a different key. Follow-up v760 / [#566](https://github.com/actually-god/slooper/pull/566) (`e7c564c608`) is also on `staging` only: Escape dismisses one menu or dialog at a time, and reserved F9 and a separate mixer-layout binding work with the piano roll focused when no other widget or learn mode owns the key. |
| KB-61 | **Right-clicking the side mixer volume rail changes the level** (Side mixer) | `fixed-pending-release` — [#985](https://github.com/actually-god/slooper/pull/985) (`31afaa24`) | Before the fix, right-click a volume rail at unity and release to open its exact-entry menu: the level can drop to zero. Use the primary control to restore it if that occurs. |
| KB-62 | **Piano-roll pitch curves snap to a note at the same time but a different pitch** (Piano-roll pitch curves) | `fixed-pending-release` — [#988](https://github.com/actually-god/slooper/pull/988) (`7f852dfb`) | Before the fix, Z-drag from MIDI note 60 to empty row 70 at the same time as note 63. The curve ends at +300¢ instead of +1,000¢. No workaround verified. |
| KB-63 | **Piano-roll marker labels assume 4/4** (Piano-roll ruler and marker feedback) | `fixed-pending-release` — [#993](https://github.com/actually-god/slooper/pull/993) (`ee312220`) | Place a clip in a 3/4 section and click the painted bar 2 line. The status says `bar 1 beat 4`; use the painted ruler rather than the echo. |
| KB-64 | **Same-name hosted plugins can show the previous plugin’s presets** (Hosted plugin Params window) | `fixed-pending-release` — [#994](https://github.com/actually-god/slooper/pull/994) (`dc63aed1`) | Inspect two different hosted entries with the same display name and distinct preset lists; the second can show the first list. No workaround verified. |
| KB-65 | **Loud waveforms obscure seconds labels** (Sample-editor time ruler) | `fixed-pending-release` — [#995](https://github.com/actually-god/slooper/pull/995) (`d0fa4b5f`) | At minimum window size, open a sample with loud and quiet sections; waveform columns obscure captions over the loud section. No workaround verified. |
| KB-66 | **Batch export can write to the parent of a dotted folder** (Batch export and MCP overwrite check) | `fixed-pending-release` — [#996](https://github.com/actually-god/slooper/pull/996) (`7c00d120`) | Select an existing folder named `take.1` for a batch export; the files can land one level up. Use a folder without a dot and check the resulting paths. |
| KB-67 | **Live-take waveform shows peaks at the wrong times** (Arrangement recording waveform) | `fixed-pending-release` — [#997](https://github.com/actually-god/slooper/pull/997) (`fecc53e7`) | Keep the start of a quiet live take in view as a loud section arrives off-screen; the visible quiet part can suddenly show loud peaks. No workaround verified. |
| KB-68 | **An in-flight sampler drop can pick a different asset after removal** (Rack drag / sampler map) | `fixed-pending-release` — [#998](https://github.com/actually-god/slooper/pull/998) (`b90d384b`) | In a headless run, drag snare from the rack, remove the preceding asset before release, then drop on a sampler layer. The layer can receive kick. Avoid changing the asset list during a drag. |
| KB-69 | **Offline export can read a stale project state** (Offline mix and stem export) | `fixed-pending-release` — [#999](https://github.com/actually-god/slooper/pull/999) (`23e21534`) | In the device-less repro, drain an older queued project update after export starts; the live render can temporarily lose a clip. No workaround verified. |
| KB-70 | **Theme canvas decoration can cover protected controls** (Foreground theme overlays) | `fixed-pending-release` — [#1003](https://github.com/actually-god/slooper/pull/1003) (`7abe9ee4`) | Use a foreground overlay that crosses a protected control via an allowed anchor or `mixer.view` clip. Rejecting protected anchor names does not stop that overlap. Edit the theme to keep decoration clear of the control. |
| KB-71 | **Dock-corner badges can cover Asset Rack text** (Dock-corner badge paint and hover) | `fixed-pending-release` — [#987](https://github.com/actually-god/slooper/pull/987) (`e0030c9d`) | Before the fix, show dock-corner badges with a docked Asset Rack; a badge can cover the rack caption or file rows. No workaround verified. |

### KB-72 · An MCP tool panic can close slooper

**Status:** `fixed-pending-release` — v830 / [#579](https://github.com/actually-god/slooper/pull/579) (`2324c6c461`) is on `staging`. Both MCP error handlers now run with the guard that lets them catch a panic without closing the app. The app-hook check below is still requested.
**Symptom:** if an MCP tool panics, the app can exit instead of returning JSON-RPC error `-32000` and staying open. The app's panic hook aborts before the MCP error handlers can run; ordinary lib tests do not install that hook.
**Component:** app panic hook (`src/main.rs`) and MCP request dispatch (`src/mcp/rpc.rs`, `src/mcp/mod.rs`).
**Repro:** maintainer regression fixture only (see [requested check](#kb-72--mcp-tool-panic-containment-fixed-pending-release)); no ordinary tool invocation is known to trigger this on demand.
**Workaround:** none verified for a tool panic. If a particular MCP action repeatedly closes the app, avoid that action and save before retrying.

### KB-73 · Drum machine: pads that share a step play only one sound

**Status:** `fixed-pending-release` — v1280, [#1092](https://github.com/actually-god/slooper/pull/1092) → `staging` @ `621aa2da` (2026-12-24, train [#1093](https://github.com/actually-god/slooper/pull/1093)); not in a tagged release yet (card `t_e7194f20`).
**Symptom:** when two or more pads have a hit on the same step, you hear only one of them: the last in pad order.
**Component:** `src/ui.rs` — the Drum machine step clock (`drum_win_body`). Before the fix it started each pad's sound separately, and the preview engine keeps only one voice; v1280 mixes the pads of one step into one sound. A later step still cuts off the tail of the step before it.
**Repro (pre-fix builds):** open **Drum machine** from the **Windows** menu, put hits on the same step for two pads with different sounds, then start the transport and press **play** in that window. v0.24.0 has the same playback code.
**Workaround (pre-fix builds):** none verified.
**Evidence limit:** reproduced before the fix by a headless test on `staging` `d2697a17` (`v1280_two_pads_on_one_step_both_sound`); not checked by ear.

### KB-74 · `fm` synth: the sub oscillator does not sound an octave below the note

**Status:** `fixed-pending-release` — v1293, [#1105](https://github.com/actually-god/slooper/pull/1105) → `staging` @ `9b4a074f` (2026-12-24, train [#1134](https://github.com/actually-god/slooper/pull/1134)); not in a tagged release yet (card `t_198b00cb`).
**Symptom:** raising **sub** adds harmonics at the note's own pitch and a DC offset, with nothing an octave below. The factory default is 0.2.
**Component:** `synths/fm.rs` — before the fix the sub was read from the carrier phase, which wraps every cycle; it now has its own phase. v0.24.0 has the old code.
**Repro (pre-fix builds):** bind the bundled **fm** synth, set **mod index** to 0 and **sub** to 1, hold a note and watch the MASTER OUT spectrum: there is no peak at half the note's frequency.
**Workaround (pre-fix builds):** set **sub** to 0. This removes the extra harmonics and offset, but gives no octave-below layer.
**Evidence limit:** measured on a copy of the synth loop (and by the fix's headless pin), not by ear. The fix changes the sound of existing `fm` projects with **sub** above 0.

### KB-75 · `fm` synth: **mod index** barely modulates, and its depth varies with pitch and sample rate

**Status:** `fixed-pending-release` — v1301, [#1107](https://github.com/actually-god/slooper/pull/1107) → `staging` @ `64983c15` (2026-12-25, train [#1141](https://github.com/actually-god/slooper/pull/1141)); not in a tagged release yet (card `t_16666bbb`).
**Symptom:** **mod index** has much less effect than its value suggests (about 0.09 rad of modulation at index 3, 220 Hz, 48 kHz), and the same patch has a different spectrum at different pitches and sample rates.
**Component:** `synths/fm.rs` — before the fix the modulation depth was scaled by frequency divided by sample rate; **mod index** now sets it directly, in radians. v0.24.0 has the old code.
**Repro (pre-fix builds):** play the same `fm` patch with **mod index** 3 at 48 kHz and 96 kHz and compare the sidebands. In a copy of the synth loop (ratio 2) the 3rd-harmonic level relative to the carrier was 0.041 at 48 kHz and 0.021 at 96 kHz.
**Workaround (pre-fix builds):** none verified.
**Evidence limit:** measured on a copy of the synth loop (and by the fix's headless pins), not in the app or by ear. With the fix, existing `fm` patches sound much brighter, including the default (**mod index** 3); lower **mod index** to get closer to the old sound.

### KB-76–KB-92 · Plugin, piano-roll and audio fixes of 12-25 and 12-26

KB-76–KB-92 have fixes on `staging`. The repros describe builds without those fixes; the latest published release does not include them.

| ID | Component and symptom | Status | Repro / workaround |
| --- | --- | --- | --- |
| KB-76 | **Slooper could close with "exception not rethrown" when the audio connection restarted** (Linux audio) | `fixed-pending-release` — v1560, [#1187](https://github.com/actually-god/slooper/pull/1187) (`44a05ea5`) | Restart PipeWire/JACK while a slow plugin is processing. No workaround verified. |
| KB-77 | **The mouse pointer disappeared over some plugin windows** (Plugin windows, Linux) | `fixed-pending-release` — v1521, [#1191](https://github.com/actually-god/slooper/pull/1191) (`4028f39c`) | Open Analog Lab V through yabridge and move the pointer over it. No workaround verified. |
| KB-78 | **A plugin that stalled for more than two seconds dropped the JACK connection** (Linux audio) | `fixed-pending-release` — v1550, [#1193](https://github.com/actually-god/slooper/pull/1193) (`bd99d423`) | A plugin call that blocks the audio thread shows "JACK server lost". Remove the plugin that stalls. |
| KB-79 | **Sound made inside a VST3 window was silent** (Hosted VST3) | `fixed-pending-release` — v1530, [#1194](https://github.com/actually-god/slooper/pull/1194) (`9b4e11bf`) | Press a preview button or on-screen key in a VST3 window. Play the notes from slooper instead. |
| KB-80 | **Piano-roll previews ignored the preset loaded in a hosted instrument** (Piano roll) | `fixed-pending-release` — v1520, [#1195](https://github.com/actually-god/slooper/pull/1195) (`59010b94`) | Load a preset in the plugin, then click a piano-roll key: another sound plays. Play the clip instead. |
| KB-81 | **VST2 instruments with more than two outputs did not load** (Hosted VST2) | `fixed-pending-release` — v1561, [#1199](https://github.com/actually-god/slooper/pull/1199) (`63a9fa69`) | Bind a multi-output VST2: it is refused. No workaround verified. |
| KB-82 | **The full Cardinal CLAP crashed slooper** (Hosted CLAP) | `fixed-pending-release` — v1570, [#1201](https://github.com/actually-god/slooper/pull/1201) (`a7195a7d`) | Load the full Cardinal CLAP. Use Cardinal Synth or Cardinal FX. |
| KB-83 | **Saving with a VST3 window open could lose the latest change** (Hosted VST3) | `fixed-pending-release` — v1590, [#1202](https://github.com/actually-god/slooper/pull/1202) (`1e984c91`) | Add a cable in Cardinal, save with its window open, reload: the cable is gone. No workaround verified. |
| KB-84 | **Removed VST3 plugins stayed in memory until slooper closed** (Hosted VST3) | `fixed-pending-release` — v1580, [#1204](https://github.com/actually-god/slooper/pull/1204) (`839045d8`) | Add and remove a large VST3 several times: memory keeps growing. Restart slooper to free it. |
| KB-85 | **Only the first plugin in a multi-plugin VST3 file was listed** (Plugin scan) | `fixed-pending-release` — v1570, [#1206](https://github.com/actually-god/slooper/pull/1206) (`f88e66a6`) | Scan LSP Plugins as VST3: one entry shows instead of 198. No workaround verified. |
| KB-86 | **Scrolling the piano roll changed note velocities** (Piano roll) | `fixed-pending-release` — v1620, [#1207](https://github.com/actually-god/slooper/pull/1207) (`09dcdd9f`) | Scroll so a note passes under a still pointer: its velocity drops. No workaround verified. |
| KB-87 | **Seek and Stop could leave hosted notes hanging or mute the next note** (Hosted instruments) | `fixed-pending-release` — v1650, [#1209](https://github.com/actually-god/slooper/pull/1209) (`9837b2cd`) | Seek onto a note during playback with a hosted synth. No workaround verified. |
| KB-88 | **Piano-roll previews always played at velocity 100** (Piano roll) | `fixed-pending-release` — v1640, [#1210](https://github.com/actually-god/slooper/pull/1210) (`8fbf006f`) | Click a quiet note: it previews loud. Play the clip to hear it correctly. |
| KB-89 | **Quick clicks in the piano roll were silent** (Piano roll) | `fixed-pending-release` — v1630, [#1211](https://github.com/actually-god/slooper/pull/1211) (`752a4778`) | Click a piano-roll key very briefly. Hold it a little longer. |
| KB-90 | **Piano-roll previews ignored the selected track** (Piano roll) | `fixed-pending-release` — v1660, [#1212](https://github.com/actually-god/slooper/pull/1212) (`aeb53051`) | Select one track and click a roll key: the piano or an earlier pick plays. Pick the track in **preview:**. |
| KB-91 | **Menus taller than the window could not be scrolled** (Menus) | `fixed-pending-release` — v1490, [#1182](https://github.com/actually-god/slooper/pull/1182) (`c8501ec9`) | In a short window, open **move to** with many folders: the last ones are out of reach. Enlarge the window. |
| KB-92 | **The master spectrum readout vanished while the button was still held** (Master out) | `fixed-pending-release` — v1500, [#1186](https://github.com/actually-god/slooper/pull/1186) (`19a469fe`) | Hold left click on the spectrum: the readout goes away after about a second, or when you move. Click again. |

## Staging merges pending release

The 2026-12-22 → 12-26 merge waves: 528 commits past the 12-22 sync baseline (`a3386af26`); latest `staging` at this sync is `5b028d32`, latest published release still [v0.24.0](https://github.com/actually-god/slooper/releases/tag/v0.24.0). Every merge commit below was verified present on fetched `origin/staging` (`git merge-base --is-ancestor`) — merged PR state alone was not accepted as evidence. All of these are pending the next tagged release; user-side confirmation rides the next release like the other pending-release entries, and no hardware-gated test is involved.

| PR | What landed | Kind | Merge commit on `staging` |
| --- | --- | --- | --- |
| [#1016](https://github.com/actually-god/slooper/pull/1016) | Main toolbar action icons wrap instead of running off the bar | fix | `508589c7` |
| [#1017](https://github.com/actually-god/slooper/pull/1017) | Pristine-sample Reset availability: both Reset buttons stay visible, disabled with "Already at defaults" until the sample has edits (v1217 follow-up; see the Clarity F9 row) | fix | `7a7f0a55` |
| [#1031](https://github.com/actually-god/slooper/pull/1031) | Top-bar diagnostics stay after the playhead | fix | `2b09ab38` |
| [#1035](https://github.com/actually-god/slooper/pull/1035) | Dock-corner controls reject corner picks that cannot be painted (v1237 — the dock-corner no-op class) | fix | `d3075cc1` |
| [#1061](https://github.com/actually-god/slooper/pull/1061) | Synth picker uses one scrolling viewport (v1250) | fix | `c83acfc6` |
| [#1054](https://github.com/actually-god/slooper/pull/1054) | Dock-corner controls moved into the top-bar right-click (header) menu (v1242) | feature | `21a3aa58` |
| [#1039](https://github.com/actually-god/slooper/pull/1039) | Limiter ceiling hits show on a level history (v1225; train #1059) | feature | `15af112f` |
| [#1055](https://github.com/actually-god/slooper/pull/1055) | Auto Pan position shows over time (v1245; train #1059) | feature | `a718871c` |
| [#1056](https://github.com/actually-god/slooper/pull/1056) | Filter response and detector history show (v1228; train #1059) | feature | `aaa31441` |
| [#1058](https://github.com/actually-god/slooper/pull/1058) | Live signal shows on the Wave Shaper curve (v1246; train #1059) | feature | `8d2d1fb1` |
| [#1041](https://github.com/actually-god/slooper/pull/1041) | Toolbar right-click opens the arranger tool picker (v1235; train #1062) | feature | `74d31e4f` |
| [#1060](https://github.com/actually-god/slooper/pull/1060) | Spread output shows as a stereo vectorscope (v1247; train #1062) | feature | `0cfedeb5` |
| [#1064](https://github.com/actually-god/slooper/pull/1064) | Live vocoder key envelopes show (v1243; train #1066) | feature | `686498b3` |
| [#1049](https://github.com/actually-god/slooper/pull/1049) | Built-in effect windows on tracks show their sidechain controls and sources (v1234; train #1082) | feature | `9dc435ae` |
| [#1067](https://github.com/actually-god/slooper/pull/1067) | The FX chain window has one scrollbar (v1249; train #1068) | fix | `84a37d77` |
| [#1070](https://github.com/actually-god/slooper/pull/1070) | Right-clicking the top bar also lists the Windows menu entries (v1255; train #1073) | feature | `60be69a7` |
| [#1072](https://github.com/actually-god/slooper/pull/1072) | The piano roll has its own icon toolbar; **Paint notes** moved there (v1254; train #1074) | change | `3e446dde` |
| [#1071](https://github.com/actually-god/slooper/pull/1071) | Arranger **Paint** tool places copies of the selected asset along a lane (v1252; train #1082) | feature | `d3cfa28f` |
| [#1078](https://github.com/actually-god/slooper/pull/1078) | Piano-roll velocity-curve switch is now a toolbar icon (v1260; train #1084) | change | `bccf3886` |
| [#1075](https://github.com/actually-god/slooper/pull/1075) | **Quantize clips** tool on the main toolbar (v1253; train #1086) | feature | `b92d1752` |
| [#1080](https://github.com/actually-god/slooper/pull/1080) | Piano-roll quantize button is now a toolbar icon (v1256; train #1086) | change | `62467aa1` |
| [#1085](https://github.com/actually-god/slooper/pull/1085) | The mixer **SC** popup and cable chooser list every effect whose sidechain is on (v1276; train #1088) | fix | `8258f8fd` |
| [#1069](https://github.com/actually-god/slooper/pull/1069) | Synth, sampler and Drum machine windows have one scrollbar each (v1248; train #1089) | fix | `11b7cae3` |
| [#1087](https://github.com/actually-god/slooper/pull/1087) | Right-clicking any blank part of a window header opens its menu (v1277; train #1089) | change | `c3b0e1f9` |
| [#1092](https://github.com/actually-god/slooper/pull/1092) | Drum pads that share a step play together (v1280, KB-73; train #1093) | fix | `621aa2da` |
| [#1083](https://github.com/actually-god/slooper/pull/1083) | With the arranger **Paint** tool on, a right-button drag deletes every clip it crosses (v1275; train #1096) | change | `6f25953d` |
| [#1090](https://github.com/actually-god/slooper/pull/1090) | Right-clicking a blank part of the arranger track header opens the track menu; left-click selects the track (v1278; train #1097) | change | `6ed28855` |
| [#1091](https://github.com/actually-god/slooper/pull/1091) | The Drum machine window shows the output waveform / spectrum (v1279; train #1099) | feature | `61335469` |
| [#1095](https://github.com/actually-god/slooper/pull/1095) | Right-clicking a blank part of a mixer column opens the track menu; left-click selects the track (v1281; train #1099) | change | `6dc83419` |
| [#1098](https://github.com/actually-god/slooper/pull/1098) | Projects can store a name for each track (v1282, data only; train #1099) | change | `5ac8d7e5` |
| [#1100](https://github.com/actually-god/slooper/pull/1100) | Rename a track from the arranger track header: **Rename…** in the track menu, or double-click the name (v1283; train #1101) | feature | `3e2b890a` |
| [#1102](https://github.com/actually-god/slooper/pull/1102) | Custom track names in sidechain surfaces (v1292; train #1104) | change | `1f7b512d` |
| [#1103](https://github.com/actually-god/slooper/pull/1103) | Custom track names in the mixer (v1289; train #1134) | change | `f26ec1e6` |
| [#1105](https://github.com/actually-god/slooper/pull/1105) | `fm` sub oscillator sounds an octave below the note (v1293, KB-74; train #1134) | fix | `9b4a074f` |
| [#1108](https://github.com/actually-god/slooper/pull/1108) | The `fm` synth window shows its operator routing (v1284; train #1134) | feature | `6e9a48f2` |
| [#1109](https://github.com/actually-god/slooper/pull/1109) | Custom track names in menus and dialogs (v1292; train #1134) | change | `21713464` |
| [#1111](https://github.com/actually-god/slooper/pull/1111) | Custom track names in status messages and hovers (v1294; train #1134) | change | `5f99e744` |
| [#1115](https://github.com/actually-god/slooper/pull/1115) | The `granular` synth window shows its grain window (v1303; train #1134) | feature | `de4feb78` |
| [#1117](https://github.com/actually-god/slooper/pull/1117) | The `tri_osc` synth window shows its oscillator mix (v1304; train #1134) | feature | `de638356` |
| [#1120](https://github.com/actually-god/slooper/pull/1120) | Usage guide: effect and instrument visualizers, sidechain row (train #1134) | docs | `5368cd44` |
| [#1125](https://github.com/actually-god/slooper/pull/1125) | Previews play through every selected track (v1307; train #1136) | fix | `a981346c` |
| [#1113](https://github.com/actually-god/slooper/pull/1113) | The `additive` synth window shows its partial levels (v1302; train #1137) | feature | `1fc7b4e1` |
| [#1130](https://github.com/actually-god/slooper/pull/1130) | Live input monitors through every selected track (v1306; train #1137) | change | `8c4bd18b` |
| [#1135](https://github.com/actually-god/slooper/pull/1135) | Parametric EQ has a symmetric, labelled dB scale (v1314; train #1137) | change | `ecfb9e60` |
| [#1129](https://github.com/actually-god/slooper/pull/1129) | Parametric EQ controls no longer overlap (v1309; train #1138) | fix | `df9852e5` |
| [#1110](https://github.com/actually-god/slooper/pull/1110) | Custom track names in routing surfaces (v1291; train #1139) | change | `deb35ab2` |
| [#1107](https://github.com/actually-god/slooper/pull/1107) | `fm` **mod index** sets the real modulation depth (v1301, KB-75; train #1141) | fix | `64983c15` |
| [#1124](https://github.com/actually-god/slooper/pull/1124) | One record button arms every selected track (v1305; train #1141) | feature | `41bb71bb` |
| [#1127](https://github.com/actually-god/slooper/pull/1127) | Shift+left-drag paints arranger clips; Shift+click no longer range-selects lane clips (v1310; train #1144) | change | `fca0be45` |
| [#1140](https://github.com/actually-god/slooper/pull/1140) | Shift+right button deletes arranger clips (v1311; train #1144) | feature | `65bf6f6a` |
| [#1142](https://github.com/actually-god/slooper/pull/1142) | Live MIDI plays every selected track (v1313; train #1144) | fix | `b495ffb8` |
| [#1112](https://github.com/actually-god/slooper/pull/1112) | Custom track names in editor window titles and track pickers (v1290; train #1145) | change | `791eaf58` |
| [#1123](https://github.com/actually-god/slooper/pull/1123) | Parametric EQ controls stay in place across node types (v1308; train #1148) | fix | `27fbb12b` |
| [#1143](https://github.com/actually-god/slooper/pull/1143) | Write automation records on every armed track (v1312; train #1148) | change | `36e3b701` |
| [#1146](https://github.com/actually-god/slooper/pull/1146) | Each selected tool shows its own pointer (v1320; train #1149) | feature | `6c745613` |
| [#1147](https://github.com/actually-god/slooper/pull/1147) | Matching MIDI takes on every selected track (v1321; train #1149) | fix | `15d79b9c` |
| [#1150](https://github.com/actually-god/slooper/pull/1150) | A time section marker is always shown at bar 1 (v1350; train #1153) | feature | `0354e927` |
| [#1152](https://github.com/actually-god/slooper/pull/1152) | The top-bar bar.beat readout follows time sections (v1340; train #1159) | fix | `f4616c2d` |
| [#1154](https://github.com/actually-god/slooper/pull/1154) | The first time section takes any beat value and keeps it (v1380; train #1161) | fix | `ba3ab202` |
| [#1155](https://github.com/actually-god/slooper/pull/1155) | Ctrl+F search in the asset rack (v1370; train #1161) | feature | `2d947b83` |
| [#1160](https://github.com/actually-god/slooper/pull/1160) | Usage guide: the 2026-12-22 interface changes (train #1163) | docs | `34872b10` |
| [#1162](https://github.com/actually-god/slooper/pull/1162) | New application icon (v1400; train #1165) | change | `15adb26f` |
| [#727](https://github.com/actually-god/slooper/pull/727) | The **Load project** folder note no longer clips on a small window (v1033; train #1168) | fix | `88440b2d` |
| [#1151](https://github.com/actually-god/slooper/pull/1151) | Asset rack rows name each file's folder (v1360; train #1170) | feature | `4193a788` |
| [#1157](https://github.com/actually-god/slooper/pull/1157) | Asset type ticks filter the asset rack (v1390; train #1170) | feature | `0c598efe` |
| [#1167](https://github.com/actually-god/slooper/pull/1167) | Parametric EQ gain axis zooms out to -120 dB (v1420; train #1170) | feature | `83f147c0` |
| [#1169](https://github.com/actually-god/slooper/pull/1169) | Custom effect windows receive the mouse wheel and Ctrl (v1430; train #1170) | feature | `58e97c7d` |
| [#1171](https://github.com/actually-god/slooper/pull/1171) | `Ctrl` + wheel zooms the Parametric EQ gain axis (v1440; train #1172) | feature | `b084a4d7` (train merge `a22ccd3e`) |
| [#1164](https://github.com/actually-god/slooper/pull/1164) | The Linux packages install the hicolor application icon sizes (v1410; train #1173) | change | `1deca2b5` (train merge `b44dae66`) |
| [#1174](https://github.com/actually-god/slooper/pull/1174) | Loading animation (v1450; train #1175) | feature | `72c41a1d` |
| [#1176](https://github.com/actually-god/slooper/pull/1176) | The application icon has a transparent background (v1460; train #1178) | change | `303cf070` |
| [#1179](https://github.com/actually-god/slooper/pull/1179) | Asset rack rows no longer show a folder label (v1470; train #1181) | change | `8fb78c55` |
| [#1182](https://github.com/actually-god/slooper/pull/1182) | Menus taller than the window could not be scrolled (v1490; KB-91; train #1183) | fix | `c8501ec9` |
| [#1177](https://github.com/actually-god/slooper/pull/1177) | The loading animation uses the theme background (v1480; train #1185) | change | `7d77c696` |
| [#1180](https://github.com/actually-god/slooper/pull/1180) | **intro animation** setting (v1490; train #1185) | feature | `4073e47e` |
| [#1184](https://github.com/actually-god/slooper/pull/1184) | No empty bars in the Parametric EQ spectrum (v1510; train #1188) | fix | `1c9f8983` |
| [#1186](https://github.com/actually-god/slooper/pull/1186) | The master spectrum readout vanished while the button was still held (v1500; KB-92; train #1188) | fix | `19a469fe` |
| [#1187](https://github.com/actually-god/slooper/pull/1187) | Slooper could close with "exception not rethrown" when the audio connection restarted (v1560; KB-76; train #1189) | fix | `44a05ea5` |
| [#1190](https://github.com/actually-god/slooper/pull/1190) | VST3 plugins are no longer loaded twice on open (v1540; train #1192) | performance | `a1ff0c93` |
| [#1191](https://github.com/actually-god/slooper/pull/1191) | The mouse pointer disappeared over some plugin windows (v1521; KB-77; train #1196) | fix | `4028f39c` |
| [#1193](https://github.com/actually-god/slooper/pull/1193) | A plugin that stalled for more than two seconds dropped the JACK connection (v1550; KB-78; train #1196) | fix | `bd99d423` |
| [#1195](https://github.com/actually-god/slooper/pull/1195) | Piano-roll previews ignored the preset loaded in a hosted instrument (v1520; KB-80; train #1196) | fix | `59010b94` |
| [#1197](https://github.com/actually-god/slooper/pull/1197) | Plugin guide: check Analog Lab V licensing when it is silent under Wine (train #1200) | docs | `ccd116c1` |
| [#1198](https://github.com/actually-god/slooper/pull/1198) | Parametric EQ spectrum bars no longer overlap (v1562; train #1200) | fix | `c6efaec3` |
| [#1199](https://github.com/actually-god/slooper/pull/1199) | VST2 instruments with more than two outputs did not load (v1561; KB-81; train #1203) | fix | `63a9fa69` |
| [#1201](https://github.com/actually-god/slooper/pull/1201) | The full Cardinal CLAP crashed slooper (v1570; KB-82; train #1205) | fix | `a7195a7d` |
| [#1194](https://github.com/actually-god/slooper/pull/1194) | Sound made inside a VST3 window was silent (v1530; KB-79; train #1214) | fix | `9b4e11bf` |
| [#1202](https://github.com/actually-god/slooper/pull/1202) | Saving with a VST3 window open could lose the latest change (v1590; KB-83; train #1214) | fix | `1e984c91` |
| [#1207](https://github.com/actually-god/slooper/pull/1207) | Scrolling the piano roll changed note velocities (v1620; KB-86; train #1215) | fix | `09dcdd9f` |
| [#1209](https://github.com/actually-god/slooper/pull/1209) | Seek and Stop could leave hosted notes hanging or mute the next note (v1650; KB-87; train #1215) | fix | `9837b2cd` |
| [#1210](https://github.com/actually-god/slooper/pull/1210) | Piano-roll previews always played at velocity 100 (v1640; KB-88; train #1215) | fix | `8fbf006f` |
| [#1204](https://github.com/actually-god/slooper/pull/1204) | Removed VST3 plugins stayed in memory until slooper closed (v1580; KB-84; train #1216) | fix | `839045d8` |
| [#1212](https://github.com/actually-god/slooper/pull/1212) | Piano-roll previews ignored the selected track (v1660; KB-90; train #1216) | fix | `aeb53051` |
| [#1206](https://github.com/actually-god/slooper/pull/1206) | Only the first plugin in a multi-plugin VST3 file was listed (v1570; KB-85; train #1217) | fix | `f88e66a6` |
| [#1211](https://github.com/actually-god/slooper/pull/1211) | Quick clicks in the piano roll were silent (v1630; KB-89; train #1218) | fix | `752a4778` |

Trains #1059, #1062, #1066, #1068, #1073, #1074, #1082, #1084, #1086, #1088, #1089, #1093, #1096, #1097, #1099, #1101, #1104, #1134, #1136, #1137, #1138, #1139, #1141, #1144, #1145, #1148, #1149, #1153, #1159, #1161, #1163, #1165, #1168, #1170, #1172, #1173, #1175, #1178, #1181, #1183, #1185, #1188, #1189, #1192, #1196, #1200, #1203, #1205, #1214, #1215, #1216, #1217 and #1218 landed the batches above through the merge train; each train PR passed the required checks on the combined tree.

**One pull request is open** at this sync (re-verified via `gh` on 2026-12-26): [#1219](https://github.com/actually-god/slooper/pull/1219), documentation only.

Open GitHub issues remain **zero**. The hardware-gated Windows real-GPU verification of BCS/vizia CLAP editor embedding stays listed under KB-2 / card `t_1ab1e074` (parked in triage; TESTING REQUESTED — needs a real-GPU Windows box).

## Sample-editor audit observations

The 2026-12-20 gesture audit (`t_0d6bf7f1`) used headless frames. The control-clarity audit (`t_53e50abb`) read the code. The filing pass (`t_19a5971f`) is done; staging changes and remaining follow-ups are below. Native pointer confirmation is separate from headless or CI coverage.

| Audit item | Staging verdict or remaining check |
| --- | --- |
| Gesture G4 | v1151 / [#916](https://github.com/actually-god/slooper/pull/916) (`efb9e263`) commits the final coordinate when movement and button-up share a frame. This fixes the synthetic case; native delivery still needs confirmation. |
| Gesture G5 | v1160 / [#924](https://github.com/actually-god/slooper/pull/924) leaves duration grips reachable at 0 ms; the curve and shape grip still need a positive fade. |
| Gesture G6 (= clarity F3) | v1162 / [#926](https://github.com/actually-god/slooper/pull/926) shows “(on release)” beside the pending stretch ratio. The waveform and measured duration still reflect the last committed render until release. |
| Gesture G7 | v1161 / [#925](https://github.com/actually-god/slooper/pull/925) gives duration/stretch and shape grips distinct resize cursors; empty canvas keeps the default cursor. |
| Gesture G8 | v1163 / [#930](https://github.com/actually-god/slooper/pull/930) (`d6320cd4`) reaches ×0.25 and ×4.00 by dragging inside the viewport. This does not verify tracking outside the window. |
| Clarity F1 / F2 | v1157 / [#922](https://github.com/actually-god/slooper/pull/922) distinguishes stretch from measured duration; v1164 / [#931](https://github.com/actually-god/slooper/pull/931) standardizes seconds and the source-to-edited readout. |
| Clarity F4 / F7 | v1165 / [#928](https://github.com/actually-god/slooper/pull/928) gives clip gain and fades their dB/ms units; v1166 / [#929](https://github.com/actually-god/slooper/pull/929) distinguishes the automatic envelope curve from an explicit choice. v1167 / [#933](https://github.com/actually-god/slooper/pull/933) labels the sample fade curve picker. |
| Clarity F8 | v1171 / [#946](https://github.com/actually-god/slooper/pull/946) explains which edits export to WAV and which stay in the project. This is separate from [#923](https://github.com/actually-god/slooper/pull/923). The audit did not reproduce a same-name overwrite. |
| Clarity F9 | v1169 / [#934](https://github.com/actually-god/slooper/pull/934) adds confirmation before clearing explicit sampler settings. The opt-in **Reset sample** header action (v1148 / [#906](https://github.com/actually-god/slooper/pull/906)) is already on `staging`. The separate v1217 follow-up [#1017](https://github.com/actually-god/slooper/pull/1017) has landed on `staging` (`7a7f0a55`, merged 2026-12-22; pending release). It keeps both Reset buttons visible but disabled with “Already at defaults” until the sample has edits. |
| Clarity F10 | v1139 / [#905](https://github.com/actually-god/slooper/pull/905) explains disabled audition. v1168 / [#1005](https://github.com/actually-god/slooper/pull/1005) (`03e62d8f`) is on `staging`, pending release: hover Play in the clip header or sample editor to see how many seconds will play when the edited sample exceeds the preview length in Settings → Asset Preview. |
| Clarity F11 / F12 | v1170 / [#935](https://github.com/actually-god/slooper/pull/935) separates saved Keep pitch at ×1.00 from an active edit; v1159 / [#921](https://github.com/actually-god/slooper/pull/921) reports effective as well as requested sampler trim when clamped. |
| Header envelope copy | v1211 / [#1007](https://github.com/actually-god/slooper/pull/1007) (`efb03071`) is on `staging`, pending release. Right-click the audio clip header’s **Sample** caption and enable **Apply to all**; it is off by default. The button uses the same eligibility and confirmation as the sample editor. It copies only Attack, Decay, Sustain, Release and Curve to eligible recordings; Cancel changes nothing. This is separate from the scope clarification in KB-58. |

## Known limitations & design decisions (not bugs)

| Item | Source | Why it is not a bug |
| --- | --- | --- |
| No PulseAudio/WASAPI backend on Linux; no yabridge on Windows; no X11 editor rewrite "for symmetry"; no AUR/desktop-file changes for Windows | `docs/WINDOWS-PORT.md` § "Deferred / explicitly NOT doing" (~lines 715–719) | Scope decisions — the project ships these as designed behavior. |
| Plugins that ignore RPN0 hard-wall at ±12 st on the wheel/legacy lane even though the model cap is ±24 st | dev ledger (v228 ceiling verdict) | Vendor-side behavior, documented and not hackable; the per-track bend-range picker (0–24 st) is the mitigation. |
| The full Cardinal plugin makes no sound when first loaded | card `t_5f31f553` | Its default rack has no cables. Wired up, it sounds. |
| LSP A/B Tester makes no sound when first loaded | card `t_33f40694` | Its *Channel selector* defaults to no input. A separate VST3 host gives the same result. |
| Stochas cannot play another instrument | card `t_5f102ac3` (triage) | It only makes MIDI notes, and slooper does not route a plugin's notes to other tracks. This is a missing feature, not lost audio. |
| Odin2 fails to open on a bare test display | card `t_864a5481` | Test setup only: with the display prepared as a desktop does, it scans and sounds. |
| Maintainer-host vendor quirks: AmplitudeImposer quarantined (vendor segfault), Arturia Analog Lab V license agent + accessibility-bridge kill-switch, Delay Lama `WINELOADER` recipe, lsp-plugins moduleinfo / ADLplug libfmt local package fixes | `docs/host-notes.md` | Host-specific and vendor-owned, each with a documented workaround — not slooper defects. |

## Completeness proof (scanned at sync, not bugs)

| Scanned item | Why it is not in the inventory |
| --- | --- |
| Board card `t_0c0fffb4` — end-to-end audio latency audit | Performance-measurement task, not a defect report. Now **done**: merged as PR #272 “v281: latency audit — measurement rig, pins, budget docs” (`7d3f005`, 2026-12-07); the audit filed no new defect cards, so there is no inventory entry. |
| Board card `t_90a3fe0c` (done) | This page's former maintenance card. A DONE card cannot be released, so its five accumulated drift scans (12-08 15:00 → 12-10 15:40) were handed to successor owner card `t_a4b1fcc1`, which performed that sync. The 12-23 sync (`t_53e13d63`) consumed the two later drift reports on the same original owner card (12-22 15:00 and 12-23 03:00); the `t_8e41adf2` sync covered the 12-23 → 12-24 merges, `t_a8f95bec` the later 12-24 morning merges, `t_dd84ccc8` the 12-24 → 12-25 merges and the 12-25 history rewrite, `t_85157f00` the two later 12-25 merges, and this one (`t_52d306e8`, the v0.25.0 docs refresh) the 12-25 evening → 12-26 merges. |
| Board card `t_71aeed6d` — SWEEP-USER full functionality sweep (done) | The test pass that *found* KB-9 … KB-15; each finding is its own inventory entry. |
| Board cards `t_3e3621e6` (SWEEP-R2 ROLL), `t_3ddeb5b8` (SWEEP-R2 PLUGINS), `t_0e80ee5d` (SWEEP-R2 UI), `t_bf4d7793` (SWEEP-R2 PERF) (done) | The 2026-12-09 test passes that *found* KB-20 … KB-30 (KB-25 via the ROLL→PERF hand-over); each finding is its own inventory entry. The PERF sweep's observability gap (`t_e6a5b12f` — xrun count / DSP load not exposed programmatically) shipped as the v306 `backend.stats` MCP tool, PR #301 — a capability addition, not a defect. |
| Board cards `t_366a7630`, `t_01ccae82`, `t_081378bb` (done) | Documentation refresh cards (wiki core pages, wiki workflow pages, repo docs); no defect content. |
| Board card `t_2c3ed81c` (done) — in-app copy freshness sweep | Documentation task, not a defect report. |
| Board cards `t_0d6bf7f1` (gesture audit), `t_53e50abb` (control clarity), `t_19a5971f` (filing pass, done) | KB-55–KB-58 and the [audit observations](#sample-editor-audit-observations) track the results. The separate toolbar wrap (#877) does not resolve them. |
| Board card `t_93d0f95b` — native instrument alignment sweep | KB-59 covers the FM kit pad offset; v1135 (#891) is on `staging`. KB-54 remains the separate kit-list clipping fix (#858). |
| Board card `t_1ab1e074` (triage) | The hardware-gated BCS/vizia verification — tracked as KB-2. |
| Board cards `t_2fb99c86`, `t_aaa96ee4` (archived) | Review-lane card whose parent merged (v89 sampler scrollbar); and the #179 golden re-baseline work (PR #178 merged) — tracked as KB-5. |
| Board cards `t_0b753966` / `t_f90cff4d` / `t_fdd2a34f` / `t_2e04a33a` / `t_f71d844f` / `t_1d2e9636` (THEME-1 … THEME-6, done) | The custom-theme feature series (design → engine → chrome wiring → bundled "minimal" example → authoring docs → T4 element/skin design); feature work, not defect reports — its theme DEFECTS are KB-27 … KB-30. |
| Board cards `t_4b38360f` (movable playback bar, v296 PR #290), `t_3cb0674a` (dock corner priority, v299 PR #294), `t_d39f0571` / `t_e8ac217a` / `t_96fc12ea` / `t_d73a6666` (inter-instance routing graph: design, Linux detection, window+button, Windows adaptation — v298/v301/v318) (done) | Feature requests from the 2026-12-08 user batch, all shipped; not defect reports. |
| Board cards `t_ef7c20a4`, `t_61687f01`, `t_d06cda58`, `t_943c0c14` (done) + `t_a4c0609e` (running) + `t_5c1e5f9c`, `t_76bb6854`, `t_1403f4be`, `t_4fd7b076`, `t_17b1db96` (blocked) — the 2026-12-10 user batch's FEATURE requests (interactable scaling on track resize, track-color prominence, modifier-key cursors, F9 mixer-window flip, per-dock geometry memory, 24-EDO font pack, THEME-7 engine, "analog" theme + patch wires, docs sweep) | Feature work, not defect reports. Four shipped since the last sync: v327, PR #326 → `staging` @ `6b20188` (interactables keep fixed size/position; proportional scaling survives only behind the `layout.scale_interactables` theme opt-in), v330, PR #329 → `staging` @ `1dd334f` (track color washes the whole track), v334, PR #332 → `staging` @ `39bfb85` (modifier-key awareness), v331, PR #331 → `staging` @ `b82594b` (THEME-7 custom-element engine). One running, five blocked at sync; the batch's DEFECT cards are KB-31 … KB-36, and the 2026-12-11 user bugs are KB-37 … KB-38. |
| 2026-12-11 → 12-13 user-batch FEATURE / gap cards, all merged and done: `t_7915a9b0` (main-GUI horizontal timeline scrollbar, v340, PR #340), `t_8d973f5d` (docked MIDI BINDINGS grows to any size, v342, PR #342), `t_fee57d58` (dock-corner owner chips; per-corner independence verified by a 16-configuration probe, no defect found, v344, PR #345), `t_d6c53d5c` (piano-roll Ctrl+X, v359, PR #360), `t_7cc00c74` (Delete/Backspace reach bound rows, automation nodes, drum steps, roll glides, v365, PR #369), `t_07fb45bd` (arrow-key nudge, v363, PR #367), project undo/redo (v377, PR #365), roll Shift+drag paint / Shift+RMB sweep (v386, PR #396), velocity-lane curve-draw (v382, PR #392), analog-theme patch cables / skins (PRs #377, #395, #397), and the 2026-12-13 batch's analog overhaul S1–S7 + custom snap fractions a–e (analog: clip/layer #399, seam vars #404, paint[]/replace #412, replacing skins #427, knob-seam #419, data tokens #403, spectrum/meter skins #424; snap: unit math #400, config #406, header entry #411, roll/dock selectors #416, delete #417 — v388–v398, all merged 2026-12-13 → 12-14) | Feature requests and capability gaps, not defect reports; the page does not track them. Their wording lives in `docs/USAGE.md` and `CHANGELOG.md`. |
| 2026-12-13 batch's bug-finding half: 13 audit-hunt cards — cables `t_3bc6be68`, analog-theme `t_cae9834b`, wheel `t_ef96e5e5`, roll-edit `t_380a1b3a`, snap-fractions `t_9ef28133`, UI bugs `t_2d36976f`, UI optimization `t_487d3e50`, UI deprecated `t_0d321c65`, UI gaps `t_962b403b`, cfg bugs `t_870d7319`, cfg optimization `t_27684321`, cfg deprecated `t_07c697ad`, cfg gaps `t_d27c0a7f` — all done | Report-only hunts: every finding was filed as its own `refind-*` fix card, not as a KB entry. Per the refind-docs ruling (card `t_25a7d6d0`), shipped refind fixes join this inventory once merged. At this sync the 38 refind cards listed on `t_25a7d6d0` plus four related fix cards are all done (board-verified). The 2026-12-17 → 12-19 resync adds the user-visible fixes named on the scrum-master drift scan — KB-44 … KB-50 (#777, #779, #772, #776, #782, #755 + #759, #770). The 2026-12-20 resync adds the two merged UI-sweep fixes (KB-52, KB-53) and the sweep's finding KB-54 (fixed by #858, resynced 2026-12-20 later the same day). The wave's earlier-merged fixes (e.g. #693, #694, #696, #700, #702, #714, #484 / #493 / #494, all merged 2026-12-14 → 12-16) are outside this resync's scope and are not individually inventoried here. An unmerged fix PR is not evidence of a fix on staging. |
| Hardening / hygiene PRs after #333 (#357 + #387 theme-overlay and `theme::resolve` panic guards, #380 audio-picker memoisation, #378 NSIS GPL-2.0 license page, #348 rpm leg on a supported Fedora, plus dead-code, dedup and CI-guard refactors) | No user-visible defect: internal robustness, performance or packaging. |
| Board card `t_1006bee6` (done) | Branch-sync housekeeping: `main` carried v291–v293 (the MCP slices) that `staging` lacked; resolved by the v311 back-merge (PR #307). Repo hygiene, no user-facing defect. |
| Board card `t_9308b6a8` (done) | Same-day regression caught on `staging`: the PR #310 (v314) merge clobbered the v313 master-chain MCP surface; restored by PR #313 the same day. Internal to the integration branch, fixed within hours, no released-build impact. |
| GitHub issues + PRs | **Zero open issues**; **one open PR** at this sync, [#1219](https://github.com/actually-god/slooper/pull/1219) (documentation). #179 remains recorded under KB-5. Feature, documentation and CI pull requests are not defect entries. |
| `CHANGELOG.md` | Rechecked at `staging` `5b028d32`; no dedicated Known Issues section. The latest published release is [v0.24.0](https://github.com/actually-god/slooper/releases/tag/v0.24.0) (2026-11-25 UTC); `main` `e0fa3d8e` is a post-tag commit, not the version of record. |
| Board snapshot (12-26: 1359 done / 3 blocked / 1 running / 2 triage, read from the board database; archived not counted) | Blocked: the two remaining release cards and the Odin2 test-setup card `t_864a5481`. Triage: KB-2 / `t_1ab1e074` (TESTING REQUESTED) and Stochas MIDI routing `t_5f102ac3`. The MCP repair is tracked under KB-72, with app-hook verification still requested. |

## Known flaky tests & host quirks

Verification runs that hit one of these should re-run solo/in-isolation before believing a regression — several are byte-identical on untouched `main` and are recorded so nobody re-forensicates them per session.

| Test | Class | Rule |
| --- | --- | --- |
| `chain_window_adds_scanned_plugin_slot` | Maintainer-host display flake (Dragonfly editor probe under this display); fails on release-tagged trees too | CI skips it (no fixture); reproduce on the previous release tag before blaming new work. |
| `v23_probe_child_dies_instead_of_the_host` | e2e pin needs a REAL X server; under an Xvfb/llvmpipe stand-in the probe child exits 0 | Red on untouched `main` too — never on CI. |
| `v102_every_vst2_editor_paints` | SIGSEGVs on the maintainer host right after ADLplug (JUCE 6 / Xwayland zero-CRTC); byte-identical on pristine `main` | Smoke-gated (`SLOOPER_VST_SMOKE=1`), never on CI. |
| `v251_try_send_full_skips_ping` | Asserts a delta of the process-global ping counter; a still-alive worker shifts it +1 | Green solo, red in-suite; re-run to confirm. |
| `v1074_synth_pick_overflow_polarity` (older `staging` trees) | Local-gate pin: the synth picker paints the folder path, so under a long scratch `TMPDIR` (~86 chars) the 560 px open overflowed horizontally and the "tall open fits" assert failed; passed under a short `/tmp` path and on CI. Fixed test-side by v1089, PR #829 → `staging` @ `80b0928f` (card `t_4a347c93`); no window behavior changed | On a pre-#829 tree, run the gate with a short `TMPDIR` or rebase onto `staging`. |
| `v358_cables_density_fallback_and_budget` | Frame-budget pin, load-sensitive: flaked on the Windows runner (2.026 ms vs the 2.0 ms budget on PR #412's first Windows run; rerun green) and under local machine load (2.263 ms loaded vs 1.455 ms solo, card `t_d807fa3f`) | Re-run solo before believing a regression. |
| `v107_mcp_lifecycle_port_busy_keeps_boot` | One-off socket-bind timing flake on Windows (PR #183 round 1); `--failed` re-run green | One more sighting and it joins the documented list. |
| `v210_split_default_heals_and_unbind_clears` | One-off Windows flake (first CI run of v276); green after merging `main` + re-run | One more sighting and it joins the documented list. |
| `v23_patch_reopen` (lib-slow monolith) | Documented deadlock class | Use the chunked filter protocol, never a monolith run. |
| Debug lib-suite "corrupted size vs. prev_size" aborts (~15–30 % of full runs under dlopen load) + `v36_script_fx_editor_resizes` | Boot-environmental class | Re-run isolated; test HEAD before any forensics. |
| e2e random-line failures | Machine-load sensitive | Re-run the suite alone before believing a regression. |

## Requested tests

The exact verification each entry needs to close, per the [host-limitation protocol](#host-limitation-protocol).

### KB-1 — child-track dividers (fixed-pending-release)
1. Merge half — **done**: PR #271 merged 2026-12-07 as `815bd41` (v280); CI was 3/3 green on the PR head (Linux lib+clippy, Windows MSVC full suite, gnullvm cross-check).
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

### KB-9 … KB-15 — sweep-era fixes (fixed-pending-release)
Closing evidence already on `main`: each fix merged with its own `vNNN_` pin set (sabotage-proved where noted on the card) and CI 3/3 green, including the Windows-native full suite (1914/0 at v283 up to 1938/0 at v289). Requested user-side confirmation at the next tagged release (or on a current `main` build), on **both** OSes unless noted:
- **KB-9:** add a JUCE CLAP effect (e.g. CHOWTapeModel) to an FX chain and open its editor — the plugin UI paints (no blue block). **Windows confirmation is requested** (the fix is covered by a Linux pixel-census pin and the Windows-native suite, not by a real Windows desktop check).
- **KB-10:** fresh config — the docked MIDI MONITOR title ends in “…” before the buttons; drag a float window narrow and the same holds.
- **KB-11:** load four or more plugins back-to-back on one track — every row ends `ready`.
- **KB-12:** over MCP, `windows.open {"id":"synth:N"}` on an unbound track returns a typed `not_found`, not a success ack.
- **KB-13:** MASTER OUT x-axis — the “spectrum” caption does not overlap the 10k tick.
- **KB-14:** import a 10k+ file folder into the rack — the GUI stays responsive; an MCP `assets.list` right after the import answers instead of `-32002`; then write a file into the large rack and check again.
- **KB-15:** boot with MCP on, call `chain.pick` immediately — it returns `busy` while scanning, then resolves; `not_found` only for plugins that are not installed.
- **Who closes:** this page flips these entries to released at the next tag; any residual behavior becomes a new KB entry.

### KB-14 follow-up — rack-row virtualization (fixed-pending-release)
- Closing evidence: the v316 pins + CI 3/3 on PR #314. Requested user-side confirmation at the next tag: import a 10k+ file folder — the call returns immediately AND the GUI keeps its frame rate while indexing finishes (pre-fix: ~19 fps for minutes).

### KB-17 / KB-18 / KB-20 … KB-32 / KB-34 … KB-36 — the 12-08→12-10 fix batch (fixed-pending-release)
Closing evidence already on `staging`: each fix merged with its own pin set and CI 3/3 green on the PR head (Linux lib+clippy, Windows MSVC full suite, gnullvm cross-check — re-verified at this sync). Requested user-side confirmation at the next tagged release (or on a current `staging` build), on **both** OSes unless noted:
- **KB-17:** drag notes vertically in the piano roll — the previewed pitch always matches the dragged note.
- **KB-18:** curve-bend a note on a hosted VST instrument — no frame-rate dip around the bend, correct bend target (the 2026-12-11 re-report — fresh-load bend flood — is KB-38 / v333; confirm both).
- **KB-20:** quantize a slightly-late note — it snaps to the NEAREST grid line.
- **KB-21:** over MCP, `windows.resize` / `windows.move` on a floating window — the window actually changes and `windows.list` agrees with the screen.
- **KB-22:** Ctrl+wheel the roll with the pointer on a bar — the bar stays under the cursor while zooming.
- **KB-23:** paste a same-pitch overlap, save, reload — no note is silently truncated.
- **KB-24:** `midi.get` reports the real PPQ; an out-of-range `midi.note.set` echoes the growth and respects the 64-bar cap.
- **KB-25:** select-all a 10k-note dense view — frame time stays near the unselected cost.
- **KB-26:** `chain.catalog` on a symlinked-roots host — no duplicate plugin basenames.
- **KB-27 / KB-28 / KB-29 / KB-30:** the light theme clears the 3:1 floor on the swept literals; minimal-theme buttons keep a resting fill; the drum step grid paints; the mixer strip tail row stays visible under minimal. **Windows confirmation is requested** for these four (pin-covered + Windows-native suite, not a real-desktop theme check).
- **KB-31:** watch the MASTER OUT spectrum during playback — steady cadence, no freezes.
- **KB-32:** on a host with profile-off sound cards, the pickers show the dummy-only banner + an "N disabled devices hidden" row with per-card Enable.
- **KB-34:** press tabs / header controls on dockable windows — no blue dock-preview flash.
- **KB-35:** Settings ▸ GUI no longer carries a "theme issues" list; diagnostics ride the status echo.
- **KB-36:** the Settings version row no longer reads "v130" or a frozen dev-chain number.
- **Who closes:** this page flips these entries to released at the next tag; any residual behavior becomes a new KB entry.

### KB-37 / KB-38 — the 2026-12-11 user-batch fixes (fixed-pending-release)
Closing evidence already on `staging`: each fix merged with its own pin set (sabotage-proved red pre-fix) and CI 3/3 green on the PR head (Linux lib+clippy, Windows MSVC full suite with every new pin log-verified individually on MSVC). Requested user-side confirmation at the next tagged release (or on a current `staging` build), on **both** OSes:
- **KB-37:** play keys across the old boundary (D6 and above — e.g. F6, C7, C8) on a track bound to the default piano synth — every key sounds at the played pitch; keys at or below D6 unchanged.
- **KB-38:** with a freshly loaded hosted instrument, draw a steep pitch curve (or a glide) and play — the plugin receives the full bend at the expected depth, with no dropped events. If the original report was about a HARDWARE wheel rather than the roll: wheel bends sit behind the MPE toggle by design (v42-era, not recent) — that is a separate design decision; file a new report naming the controller.
- **Who closes:** this page flips these entries to released at the next tag; any residual behavior becomes a new KB entry.

### KB-39 … KB-43 — the 2026-12-11 → 12-13 user-report + sweep fixes (fixed-pending-release)
Closing evidence already on `staging`: each fix merged (PRs #337, #339, #393, #358, #346) with its own pin set (v339 ×5 + the retargeted v225 matrix, the v339 monitor-width pin, v385 ×5, v356 ×2, v346 ×2) and CI 3/3 SUCCESS on the PR head. Requested user-side confirmation at the next tagged release (or on a current `staging` build), on **both** OSes:
- **KB-39:** record a take (and bounce/merge one in the roll) — it stays in the project-assets section, also after save + reload of a project saved on a v339+ build.
- **KB-40:** shrink the MIDI MONITOR to its narrowest width while MIDI arrives — the timestamp/event name still render (stacked or truncated with “…”), never an empty panel.
- **KB-41:** with the piano roll open under a synth/picker window, wheel over the picker — the picker gets it; wheel over the uncovered roll — the roll gets it.
- **KB-42:** open a *Delete asset?* / *Remove child track?* dialog and press Space, Delete, Ctrl+S — nothing acts behind it; Esc still cancels.
- **KB-43:** over MCP, `transport.set{seconds|bar}` before the engine is up answers `busy` instead of seeking.
- **Who closes:** this page flips these entries to released at the next tag; any residual behavior becomes a new KB entry.

### KB-44 … KB-50 — the 2026-12-17 → 12-19 refind-wave fixes (fixed-pending-release)
Closing evidence already on `staging`: each fix merged (PRs #777, #779, #772, #776, #782, #755, #759, #770) with its own pin set and the merge train's 3 required checks green on the combined tree. Requested user-side confirmation at the next tagged release (or on a current `staging` build), on **both** OSes:
- **KB-44:** type a denominator in the snap `1/N` box, then click a built-in or saved row — the clicked row is selected and nothing is saved; Enter or the save button still commits.
- **KB-45:** analog theme, float the column-view mixer — the colored track tape and walnut end cheeks show; the docked strip is unchanged. **Windows confirmation is requested** (pin-covered, not a real-desktop theme check).
- **KB-46:** hover the MASTER OUT spectrum on the analog theme — the legend reads `dim = quiet · bright = loud`.
- **KB-47:** Shift+wheel over a docked rack / bindings / MIDI monitor / master / automation / chain / synths-picker panel — the timeline does not pan; over the timeline itself it still pans.
- **KB-48:** select a pitch-curve point, trigger overlap cleanup — the selection stays on its own note's point (or clears if that note was removed) and no stale dots remain.
- **KB-49:** custom `1/N` snap — pasted and Ctrl+D-duplicated automation nodes sit on the same sample lines as canvas placement.
- **KB-50:** the roll hint hover mentions the legacy-glide case.
- **Who closes:** this page flips these entries to released at the next tag; any residual behavior becomes a new KB entry.

### KB-51 — Space Echo knob-caption overlap (fixed-pending-release)
- Layout-only fix (v1068, PR #797), pin-covered (`v1068_space_echo_knob_captions_never_overlap`) and merged through the train with its 3 required checks green on the combined tree. Requested user-side confirmation at the next tagged release (or on a current `staging` build), on **both** OSes: open the Space Echo effect at the default window width — no two knob captions overlap (pre-fix they collided by up to ~30 px). No hardware-gated test is involved.

### KB-52 / KB-53 — the 2026-12-20 UI-sweep fixes (fixed-pending-release)
- Both are layout/roster fixes, pin-covered (`v1083_*`, `v1086_*`) and merged through the train with the 3 required checks green on the combined tree (PRs #822, #825). Requested user-side confirmation at the next tagged release (or on a current `staging` build), on **both** OSes:
  - **KB-52:** open an effect or plugin window, close it, then open the top-bar Windows popup — the closed row is no longer listed; the open window keeps its close checkbox, and closed chain / synth / synths rows still reopen.
  - **KB-53:** open a native kit synth at the default window size — `+ add pad` is visible after `stock kit` in the kit toolbar and adds a pad (16-pad cap unchanged).
- No hardware-gated test is involved.

### KB-54 — fm kit pad velocity clipped (fixed-pending-release)
- Fixed by v1106 PR #858 (merged to `staging` 2026-12-20, `c0f508e7`; pins `v1106_*`). Requested user-side confirmation at the next tagged release (or on a current `staging` build), both OSes: open the native `fm` synth at 490×430 and at the minimum window size — the `100` pad velocity can be scrolled fully into view, and the kit pad list scrolls over its whole length. No hardware-gated test is involved.

### KB-55–KB-58 — sample-editor audit fixes and native checks

Use a build containing the cited staging merges, or the first tagged release containing them. Repeat the canvas checks with a real pointer on Linux and Windows, at 1080×640 and at the 780×480 minimum. Record the build, OS, window size and before/after values; passing headless pins do not establish native input behavior.

- **KB-55 (v1152):** Use a 100 ms, 48 kHz sample. Turn Keep pitch off, stretch ×0.50, set a 20 ms fade-out, and drag its ring 14 points right. Expect about 17.87 ms, not a value exceeding the 50 ms output. Repeat without shortening as a control.
- **KB-56 (v1154/v1153):** Use a 100 ms sample with two 50 ms fades; drag each duration ring independently. A vertical drag on the short Flat shape grip changes shape, not duration. Press off the 35 ms fade-in ring and move onto it before release: the fade stays at 35 ms.
- **KB-57 (v1156):** Use a 96,000-frame 48 kHz sine and request ×1.1509 with the stretch control and Keep pitch on. Expect lengthening to about 110,486 frames with a non-silent tail at the original pitch, not 89,088 frames. This fixture does not establish quality on other material. Use the ratio control for this check: G8 changed how a given pointer distance maps to a ratio.
- **KB-58 (v1158 / #923):** With two clips sharing a sample, check that the clip-name and Sample-caption hovers match the scope explained in the corrected guide (#939): Sample-tool edits affect both clips, while gain and fades stay local. The Sample caption should still hint at right-click. Separately, confirm the ADSR attack hover distinguishes attack skip without pointing above or below.

### Sample-header envelope copy — staging follow-up

- The v1211 headless pin checks that **Apply to all** is off by default, is disabled without eligible recordings, and matches the sample editor’s confirmation. It also checks that Cancel changes nothing and Apply copies only the five envelope fields, including automatic settings. [The merge train passed all three CI checks](https://github.com/actually-god/slooper/actions/runs/51049407514).
- For native confirmation on Linux and Windows, use a build containing #1007 and a disposable project with two eligible recordings. Enable the button from the **Sample** picker. Compare the prompts in the header and editor; Cancel first, then Apply. Record the build and OS, whether the prompts match, and whether only the target recording’s envelope changed. Report desktop results separately from CI.

### G4 / G8 — native pointer checks still requested

- **G4 (v1151):** Drag an armed fade or stretch grip and move while releasing the primary button. Compare with a drag to the same final point that pauses before release. The committed value should agree. Capture a short recording and report if the native event sequence could be observed; the headless check is specifically for motion and button-up in one frame.
- **G8 (v1163):** At 780×480, use separate drags from the stretch grip toward the visible left and right edges: reach ×0.25 and ×4.00 without leaving the window. Check smooth intermediate values and return to the grab point for ×1.00. Do not treat this as proof of out-of-window tracking.

### KB-59 — native instrument row alignment (fixed-pending-release)

- Six `v1135_` pins cover the alignment on `staging` (PR #891), including the default and 853×600 float sizes and scrollbar clearance and reach at minimum size. In the local headless fix check the first FM kit row’s name, sound and velocity centres all measured y=392.50.
- On live Linux and Windows builds containing the fix, repeat at the default and narrower float sizes: the kit controls should share a centre line, the FM preset and sampler controls should align with their existing columns, and drum labels should align without moving the step grid. At minimum size, scroll to both ends without covering the content.

### KB-60–KB-71 — additional findings

These fixes are on `staging`; the [combined tree passed all three required CI checks](https://github.com/actually-god/slooper/actions/runs/51026589206). Repeat the checks on a build containing the cited merge (or the first release that includes it). Use Linux and Windows for desktop confirmation unless the check is explicitly headless; report native desktop or audio observations separately.

| ID | Requested check |
| --- | --- |
| KB-60 | v1192: learn rejects F9 without replacing the old binding; legacy F9 loads unbound; F9 still switches mixer layout. For v760 / #566, open a context menu over a dialog and press Escape twice: the menu closes first, then the dialog. With the roll focused, check F9 and an alternate mixer-layout binding. |
| KB-61 | v1201: at 1080×640 and 780×480, right-click opens the menu without changing the displayed or engine level. Primary and focused keyboard edits still work. |
| KB-62 | v1203: empty-row release keeps +1,000¢; releasing over a different note still snaps to that note. |
| KB-63 | v1204: bar 2 in 3/4 reads `bar 2 beat 1`; scrub in 7/8 and confirm the labels agree with the ruler. Keep the start-section rule and 4/4 fallback. |
| KB-64 | v1197: switch between same-name fixtures and check both factory programs and discovered CLAP presets against the current plugin. |
| KB-65 | v1206: at 780×480 check labels over full-scale waveform columns, with the quiet half as a control; confirm positions and gestures stay unchanged. |
| KB-66 | v1199: write into the chosen dotted folder; confirm the MCP precheck checks the same destination and single-file export is unchanged. |
| KB-67 | v1196: the loud tail stays out of the initial view and appears at its actual onset when panned into view. |
| KB-68 | v1198: remove a preceding asset and still drop snare; remove snare itself and the drop cancels. Verify ordinary drops still work. |
| KB-69 | v1194: single-file and stem renders use the state at export start despite the queued update. Check arrangement, sampler audio and selection offsets. |
| KB-70 | v1208: for both clip modes, the protected control remains legible and clickable while decoration in adjacent gaps still paints. #992 records the same gap; it is not a second fix. |
| KB-71 | v1191: check at 1080×640 and 780×480 that badges leave visible rack text clear and still appear where unobstructed. |

### KB-72 — MCP tool panic containment (fixed-pending-release)

- Maintainers: on a build containing #579, run `cargo test v830_mcp_tool_panic_hook_stands_down_inside_the_firewall`. Verify on Linux and Windows that both MCP error handlers work under the app's panic-hook policy: a fixture panic returns `-32000`, a subsequent request gets a response, and ordinary panic handling outside MCP is unchanged. A test of `catch_unwind` alone does not cover the app hook.
- The [train CI run](https://github.com/actually-god/slooper/actions/runs/51085265374) passed all three required checks. Record the app-hook verification and tested commit on the repair card separately.

### KB-73 — drum hits on the same step (fixed-pending-release)
- On a build containing #1092, on **both** Linux and Windows: put two pads with clearly different sounds on one step and press play. Both should be heard, each at its own velocity. Auditioning one rack file and then another should still replace the first.
- Not part of this fix: a later step still cuts off the tail of the step before it.

### KB-74 / KB-75 — `fm` synth (fixed-pending-release)
On a build containing #1105 and #1107, on **both** Linux and Windows:
- **KB-74:** **mod index** 0, **sub** 1, hold a note — the MASTER OUT spectrum shows a peak an octave below the note.
- **KB-75:** raising **mod index** clearly adds sidebands, and the same patch gives the same spectrum at 44.1, 48 and 96 kHz.

### KB-76–KB-92 — plugin, piano-roll and audio fixes (fixed-pending-release)

On a build containing the cited merge, or the first release that includes it. Check on Linux and Windows unless the row says otherwise. Each fix has automated tests; a check by hand on a desktop is still requested.

| ID | Requested check |
| --- | --- |
| KB-76 | Restart the audio server several times during playback with plugins loaded: slooper stays open and reconnects. Linux only. |
| KB-77 | The pointer stays visible over the editor, and a plugin that hides it while you drag a knob still can. Linux only. |
| KB-78 | Load a plugin that stalls: sound resumes afterwards with no "JACK server lost". Stopping the real server is still reported. Linux only. |
| KB-79 | Preview buttons and on-screen keys in a VST3 window are heard, also with the transport stopped; mute and solo still silence them. |
| KB-80 | Clicked keys and pattern preview use the loaded preset for VST2, VST3 and CLAP. Clip notes and held keys keep sounding. |
| KB-81 | The instrument loads and its main pair is heard. Extra outputs are not routed; that is a limit, not a failure. |
| KB-82 | It loads and runs. A new Cardinal rack is silent until you wire it; see [Troubleshooting](Troubleshooting). |
| KB-83 | Change something that is not a slider, save with the window open, reload: the change is there and sounds. |
| KB-84 | Remove or replace a VST3 several times: memory levels off, other plugins keep playing, and slooper quits cleanly. Ultra still grew by about 6.5 MiB each time when measured; that is not explained yet. |
| KB-85 | Rescan, then open several different entries from one bundle: each opens its own plugin and window, and is still the same after a save and reload. |
| KB-86 | Scroll over notes with a still pointer: velocities stay. Move onto a note, then wheel: its velocity changes. |
| KB-87 | Seek and stop during held notes: nothing hangs, and the note at the new position is heard. |
| KB-88 | Place, paint, click and drag notes of different velocities: each previews at its own. The piano keys stay at 100. |
| KB-89 | A quick click is heard and its note-off comes at 100 ms. After a longer hold, releasing ends the note at once. |
| KB-90 | Previews follow the selected track or tracks. A pick in **preview:** holds until you select a track again. |
| KB-91 | In a short window, long menus and submenus scroll and the last item can be clicked. |
| KB-92 | Hold and move: the frequency and level stay until you let go, in both layouts. |

### KB-19 — spectrum update rate / low-frequency response (fixed-pending-release)
- Both halves are pin-covered and CI-green (v294 PR #288; v326 PR #325 — Windows-native full suite with the 10 new/retargeted pins log-verified individually on MSVC). Requested user-side confirmation at the next tagged release (or on a current `staging` build): on a bass-heavy mix the low bands respond as fast as the highs (bass bursts surface in ~0.5 s, not ~1.4 s). This page flips KB-19 to released at the next tag.

### KB-33 — spectrum analysis-tools audit (fixed-pending-release)
- Audit done + fix shipped (v328 PR #327; frame-cost follow-up v329 PR #328 — CI 3/3 on both heads). Requested user-side confirmation at the next tagged release (or on a current `staging` build) on **both** OSes: the hold-click frequency+level readout reports the cursor position; the labelled keep-peaks checkbox toggles the permanent-peak trace and the clear button wipes held peaks without disarming hold; LINE-mode drawing stays at frame budget. No hardware-gated test is involved.

### KB-16 — MCP surface (fixed-pending-release)
- All four slices + the two follow-up gap cards merged with their own pin sets; CI 3/3 green on every cited PR head. Requested user-side confirmation at the next tag: `tools/list` covers the documented surface (73 tools at this sync) and `chain.pick` / `instrument.bind` / `windows.resize` behave per `docs/MCP.md`. No hardware-gated test is involved.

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

**Last synced:** 2026-12-26 10:05 EST — resync `t_52d306e8`, measured against `origin/staging` @ `5b028d32`. Snapshot: 0 open issues; 1 open PR (#1219, docs); `origin/main` @ `e0fa3d8e`, latest published tag `v0.24.0`; board 1359 done / 3 blocked / 1 running / 2 triage (board database; archived not counted; running is this card). Previous wiki revision: `07ce4ef` (`t_85157f00`).

**Sync history:** 2026-12-26 (`t_52d306e8`): added KB-76–KB-92 as fixed pending release with their requested checks; recorded 26 pull requests as landed on `staging`; added the plugin findings that are not slooper faults to the limitations table; refreshed the snapshot and stamps; 2026-12-25 (`t_85157f00`): recorded #1164 and #1171 as landed on `staging`, emptied the open-PR list, and refreshed the snapshot and stamps; 2026-12-25 (`t_dd84ccc8`): moved KB-74 and KB-75 to fixed pending release; recorded 36 pull requests as landed on `staging`; replaced commit hashes that predate the 2026-12-25 history rewrite with the matching current commits; refreshed the open-PR list, snapshot and stamps; 2026-12-24 (`t_a8f95bec`): moved KB-73 to fixed pending release; added open KB-74 and KB-75 (`fm` synth) and their requested checks; recorded #1083, #1090, #1091, #1092, #1095, #1098 and #1100 as landed on `staging`; refreshed the open-PR list, snapshot and stamps; 2026-12-24 (`t_8e41adf2`): added open KB-73 and its requested check; recorded #1049, #1067, #1069, #1070, #1071, #1072, #1075, #1078, #1080, #1085 and #1087 as landed on `staging`; refreshed the open-PR list, snapshot and stamps; replaced merge hashes that predate the 2026-12-16 history rewrite with the matching current commits; 2026-12-23 (`t_53e13d63`): recorded the 12-22 → 12-23 staging merge wave (#1016, #1017, #1031, #1035, #1039, #1041, #1054, #1055, #1056, #1058, #1060, #1061, #1064 + trains #1059/#1062/#1066) in a new staging-merges section, moved #1017 from queued to landed, refreshed the open-PR list (#1067/#1049/#727), the board snapshot and all stamps; 2026-12-22 (`t_210d5300`): marked KB-72 and the KB-58 hover follow-up fixed pending release, recorded the #566 keyboard follow-up and the #1017 Reset queue state, and refreshed the snapshot; 2026-12-22 (`t_b276cf21`): recorded #1007 on `staging`, added open KB-72, and refreshed the snapshot; 2026-12-22 (`t_11e058c2`): marked KB-63–KB-70 fixed pending release, recorded the F10 preview-length disclosure, and refreshed the snapshot; 2026-12-22 (`t_a9e7b917`): reconciled KB-55–KB-59 and the sample-editor checks, added KB-60–KB-71 from the verified drift, and refreshed the snapshot; 2026-12-20 native instrument alignment resync (`t_f20c47a1`): added KB-59 with the headless baseline and local fix check; refreshed completeness and snapshots; 2026-12-20 resync per the sample-editor audit (owner card `t_9cd69d80`): KB-55 … KB-58 added `open`; requested-tests block and pending-verification table added; completeness, open-PR and board-count snapshots refreshed; stamps refreshed; 2026-12-20 resync per the KB-54 fix merge (owner card `t_bda7c5bf`): KB-54 moved `open` → `fixed-pending-release` (v1106 / PR #858); requested-tests block updated; open-PR and board-count snapshots + completeness rows refreshed; stamps refreshed; 2026-12-20 resync per the 12-19 → 12-20 sweep fixes (owner card `t_cb28d967`): KB-52 / KB-53 added `fixed-pending-release` (v1083 / PR #822, v1086 / PR #825), KB-54 added `open`; requested-tests blocks added; flaky-table row for the PR #829 test fix; open-PR and board-count snapshots + completeness rows refreshed; stamps refreshed; 2026-12-19 resync per the 12-19 Space Echo caption-overlap fix (owner card `t_cb1e7b59`): KB-51 added `fixed-pending-release` (v1068 / PR #797); requested-test note added; open-PR and board-count snapshots + completeness rows refreshed; stamps refreshed; 2026-12-19 resync per the 12-17 → 12-19 merged fixes (owner card `t_e91b6e05`): KB-44 … KB-50 added `fixed-pending-release`; requested-tests block added; refind-wave completeness row, open-PR and board-count snapshots refreshed; stamps refreshed; 2026-12-17 resync per the 2026-12-13 batch (owner card `t_21fe6a8e`): no entry moved (no tag since v0.24.0; the batch's 12 PRs are features; its audit findings are in-flight refind work); completeness proof extended (analog overhaul S1–S7 + snap fractions a–e; sweep half named with its 13 hunt cards); open-PR / board-count / tool-count snapshots refreshed; `v358_cables_density_fallback_and_budget` added to the flaky table; stamps refreshed; 2026-12-14 resync per the 2026-12-11 → 12-13 batch (owner card `t_b896825b`): KB-39 … KB-43 added as `fixed-pending-release`, KB-10 follow-up pointer, completeness table + stamps refreshed; 2026-12-13 batch verdict check (stamp only, no entry moves — superseded by the 12-14 resync); 2026-12-06 ~18:10 EST first publish (wiki `0126c77`); 2026-12-07 ~03:25 EST drift resync per the scrum-master step-7 scan (KB-1 → `fixed-pending-release` via PR #271; latency-audit row → done via PR #272; stamps refreshed); 2026-12-08 ~12:20 EST resync per the 12-08 03:00/06:00/09:00 scans (sweep-era findings KB-9 … KB-15 added as fixed-pending-release; KB-16 added as `partial`; completeness table extended; stamps refreshed); 2026-12-10 ~16:30 EST resync per the accumulated 12-08 15:00 → 12-10 15:40 drift scans (successor owner card `t_a4b1fcc1`): KB-17 … KB-36 added (sweep-era + 12-08/12-10 user-batch defects; all `fixed-pending-release` except KB-19 `partial` and KB-33 `open`); KB-14 extended with the v316 paint-pass follow-up; KB-16 → `fixed-pending-release` (all MCP slices + gap cards merged, 68 tools); completeness table extended; stamps refreshed; 2026-12-11 ~08:40 EST resync per the scrum-master drift scan (owner card `t_d9595c62`): KB-37 (piano D6 octave jump) + KB-38 (pitch-bend re-report of the KB-18 family) added as `fixed-pending-release` (v332 / v333, both merged 2026-12-11); KB-19 → `fixed-pending-release` (deep-band half v326, PR #325); KB-33 → `fixed-pending-release` (audit fix v328, PR #327 + frame-cost follow-up v329, PR #328); KB-18 carries the re-report pointer; completeness table + stamps refreshed.

**How this page is maintained:** the scrum-master cron `b7d226d11178` scans the board for drift every 3 hours and routes refreshes through the CURRENT Known-Bugs owner card — a DONE owner card cannot be released, so each resync cycle files a successor (chain so far: `t_90a3fe0c` → `t_a4b1fcc1` → `t_d9595c62` → `t_b896825b` → `t_21fe6a8e` → `t_e91b6e05` → `t_cb1e7b59` → `t_cb28d967` → `t_bda7c5bf` → `t_9cd69d80` → `t_f20c47a1` → `t_a9e7b917` → `t_11e058c2` → `t_b276cf21` → `t_210d5300` → `t_53e13d63` → `t_8e41adf2` → `t_a8f95bec` → `t_dd84ccc8` → `t_85157f00` → `t_52d306e8`); the product-services worker is the sole writer of this page. Humans may also comment on the current owner card to request a refresh — or open a [GitHub issue](https://github.com/actually-god/slooper/issues) for anything missing or stale here.

**Sync procedure (for the worker):** re-scan all five sources — (1) open GitHub issues + PRs, (2) every non-done board card, (3) `docs/WINDOWS-PORT.md` deferred/manual-verification items, (4) `docs/host-notes.md` + the dev-ledger known-flake entries, (5) `CHANGELOG.md` known-issue notes — update entries, keep stable IDs (never reuse a retired one), move finished entries out of `open`, refresh the stamp above and here, then push the wiki.
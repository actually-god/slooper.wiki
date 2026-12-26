Work down the symptom. If your case isn't here, open an
[issue](https://github.com/actually-god/slooper/issues) — include the status
line text, the Settings footer version + build stamp, and (Windows) the crash
folder named in the report box. For the standing bug inventory and the tests
requested to close each entry, see [Known Bugs](Known-Bugs).

## Launch & audio

| Symptom | Fix |
| --- | --- |
| "no JACK server" on Linux | Start PipeWire or `jackd` — slooper never spawns one (by design). With PipeWire running, install `pipewire-jack` (`jackd2` on Ubuntu 22.04, `pipewire-jack-audio-connection-kit-libs` on Fedora). |
| Engine shows ready, no sound | ☰ settings → tick **output** ports → **Apply Selection**. Selections persist, but hardware changes need a re-apply. On Windows, no device selection means silence by design — no error spam either. |
| A track is silent everywhere | Check its **Route** popup in the mixer: if every destination is unticked (**None** in the badge) the track feeds nothing — live, in exports and in stems — while its sidechain sends keep keying. Re-tick MASTER (or a bus) and the audio returns bit-for-bit. That state is a routing choice, never a mute. |
| Nothing sounds but the meters move | A **solo** is armed. Solo plays the union of the soloed tracks (mute still wins over solo); clear them with **Unsolo all** in the track-head menu or by clicking the solos off. Recordings and per-track stem exports are never filtered by solo. |
| No input | Same panel, **INPUTS** — and confirm the port you ticked is actually your mic/interface's *output*. slooper's own outputs are never captured (an old wiring that fed the mix back into an input is refused at apply, with a named notice). |
| Only a dummy device is listed (Linux) | Your sound cards are switched off in the system. In ☰ settings → **AUDIO PORTS**, expand **disabled devices hidden** and press **Enable** (after v0.24.0). On v0.24.0, turn the card on in your system sound settings. |
| Pops/clicks, dropouts | You're outrunning your buffer under load: raise your server's block size (QjackCtl / WirePlumber / your ASIO panel). The status line reports xruns. |
| Record button does nothing | Takes write into your **recordings folder** before they can become clips: the folder marked **use for recordings**, else the primary (first) rack folder's top sub-folder. If you removed every folder, press **+ folder**; the status line names the reason. |
| Recorded take starts late/early | Settings → MONITORING → **latency (ms)**; also check auto-quantize/snap for grid drift you can *hear*. With auto-quantize off the clip lands at the arm position with the full captured length; with it on, the first transient still lands on the grid but the tail you watched is never trimmed. |
| A recording arrived as several blank clips | Only inputs that actually captured signal produce clips — a connected-but-silent input is dropped instead of placed. If you *want* one clip per device, tick just that device. |
| VST/CLAP editor window doesn't open | The plugin refused (the status line says so), its GUI needs a helper (yabridge on Linux for VST2), or the window failed the paint deadline — in which case slooper keeps the honest automatic **parameter window** instead of a blank one, and says which case you're in. A crashing vendor window is isolated by the crash guard; the session survives either way. |
| Sound died when the audio server went down (Linux) | USB-DAC unplug, device-profile switch or a PipeWire crash: the status line reads **JACK server lost — reconnecting…**, and slooper rebuilds its client by itself — port choice and MIDI links come back automatically and it echoes **JACK server recovered — audio restored** (server name and sample rate appended). A server that keeps *refusing* gets three rebuilds and then stops; re-pick your ports in ☰ settings to retry immediately. |
| The whole UI freezes for a moment on a big import | Fixed after v0.24.0: rack folders are scanned in the background. On v0.24.0, add the folder in batches. |

## MIDI

| Symptom | Fix |
| --- | --- |
| Controller "not seen" | Watch the bottom **MIDI monitor** while moving a knob: no events → connection problem (Linux: connect your device to `slooper:midi_in`; Windows: ☰ settings → **MIDI INPUTS**). Events visible but actions don't fire → bind them (settings → MIDI + KEYBOARD BINDINGS, or the per-project MIDI BINDINGS window for values). |
| Takes full of junk notes | You're recording unbound traffic — that's by design (MREC = every unbound message). Bind the noisy controls, or unarm MREC. |
| VSTi plays nothing | Check the track's **♪** binding actually loaded (the status line reports failures); re-run **Rescan Plugins** in the chain window after installs. A MIDI clip on a track with no instrument bound renders nothing — bind one (the bundled piano is the default fallback for audio-free tracks). |
| A knob moved in a plugin's own window doesn't stick | Values set inside a vendor GUI persist with the project; if the editor was closed mid-burst, wait for the change-burst to settle before saving. |
| Pitchy/off-key playback of a synth | Check the sampler's root note / key map mode (a chromatic map pitches one sample per key; split maps don't) — and check ☰ settings → **Tuning**: a non-12 EDO retunes the whole keyboard on purpose. |
| Notes sound bent / a slide leaks into the next note | Fixed after v0.24.0: bends are per-note now, and the channel hands back to centre the instant a bent note's life ends. On an older build, redraw the curve or clear it (Shift+right-click the note). |

## Timeline & clips

| Symptom | Fix |
| --- | --- |
| Clips skip at the loop wrap | Length doesn't divide the grid: select the asset → **Quantize**, or enable **auto-quantize**. |
| Overlapping clips on one lane sound phasey | They're crossfading — that's the intended blend. Pick a different curve (or linear) from the track head's **Clip crossfade**; child lanes always stack additively. |
| Paste landed "somewhere else" | Paste targets the track nearest your **last click**, at the playhead — click the intended track first. The view always scrolls to the pasted clips. |
| A clip looks dark at the end | That's a **silent extension** you dragged past the asset end — the amber marker is where real audio stops; drag the edge back. |
| Trim won't go past a point | Trimming windows the asset; drag the head **outward** to re-expose what you cut earlier. |
| I removed a child lane and lost clips | Removing a lane that still holds clips asks first now (what is lost, what is kept, Cancel by default). On an older build the clips went with the lane — the assets were always safe in the rack. |
| Deleted an asset's file by mistake | **Remove** in the rack never touches the file on disk, and now confirms first. If *you* deleted the file, slooper re-finds it by name in the project's audio folder or any rack folder. |
| My edited sample "reset" after a save/reopen | Fixed after v0.24.0: edits ride the project file and the source take stays pristine in the project's audio folder, so a reopen re-derives what you heard. Rows carrying a project-side edit wear a violet **edit** chip. |
| Sampler map / drum kit loads full of `(missing)` | Only a genuinely gone file does that — maps and kits resolve their samples through your rack folders even after a restart or a moved folder (slots re-point automatically). The load message names each missing slot: re-add that folder or re-pick that sample. |
| A dragged window jumped out of its dock | Fixed after v0.24.0: carrying a docked window keeps it docked until you release away from every edge, and a plain header press no longer rewrites saved window sizes. |

## Effects, synths & plugins

| Symptom | Fix |
| --- | --- |
| Every script effect/synth lists as rejected, "rustc not found" | The bundled suite is **compiled on your machine** like any script — install Rust (rustup; on Windows also the MSVC Build Tools, since `rustc` needs the MSVC linker). slooper notices a new or repaired toolchain while running, so no restart is needed; audio, recording, routing and hosted binary plugins work without it. |
| A script effect says "compile failed" | The error text is in the chain window — fix the script, hit **Rescan**. |
| The first launch after install is slow to show effects | Cold boots compile the bundled scripts in parallel (a second or two on a normal machine); warm starts reuse the content-stamped cache and skip the compiler entirely. |
| A plugin slot says *not loaded* | Its file moved or the vendor update broke it; the slot keeps its position until the next rescan. Fix the file, rescan. |
| Loading several plugins at once marks later ones *failed* | Fixed after v0.24.0 (each row tracks its own load). On an older build, rescan the chain window. |
| An `fm`, `tri_osc` or `pad` track sounds different after updating | Expected after v0.24.0: **fm** is brighter at the same *mod index* (lower it) and its *sub* is now a real octave below; the filters in **tri_osc** and **pad** no longer boost around the cutoff. |
| A MIDI knob stopped moving volume, gain or pan after updating | Those bindings moved. Bind them again in the **MIDI bindings** window; they are saved with the project. |
| The full Cardinal plugin is silent | Its default patch has no cables. Cable an oscillator to inputs 1 and 2 of its **Audio** module, or use Cardinal Synth. |
| Stochas plays nothing | It only makes MIDI notes, and slooper can't send one plugin's notes to another instrument yet. |
| LSP A/B Tester is silent | Its *Channel selector* starts at no input. Pick a channel. |
| MP3/OGG export does nothing | Install **ffmpeg** (WAV/FLAC need nothing). |
| Batch export wrote fewer files than tracks | Empty tracks are skipped by design and the status line counts what was written. |
| No **program** picker in a plugin's PARAMETERS window | Only plugins that expose factory programs show one (VST2/VST3 — the plugin decides). CLAP's v1 ABI has no factory list; plugin-side preset loads still echo and persist. |
| A CLAP editor shows a blank/blue rectangle | Fixed after v0.24.0 (the host now answers the CLAP timer and posix-fd capabilities JUCE editors need). See [Known Bugs](Known-Bugs) for the Windows/GPU watch item. |
| Export sounds different from playback | It can't, by construction — compare the same span: export renders the boundaries you chose, tails included. One deliberate difference: only **Whole project** export runs the master chain. |

## Agent automation (MCP)

| Symptom | Fix |
| --- | --- |
| The bridge prints `no usable endpoint file` | slooper isn't running with MCP enabled — tick it in ☰ settings → **AUTOMATION** (filter `mcp`); the bridge picks the file up per request, so no client change is needed. |
| `401 Unauthorized` | The token rotated (every server start minting a new one). The bridge re-reads automatically; direct HTTP clients must re-read `mcp-endpoint.json`. |
| A write is refused with `-32003` | The **read-only** latch is ticked. Untick it to allow writes; reads keep working either way. |
| `405 Method Not Allowed` | It is `POST /mcp` only — no GET, no SSE. |
| An agent says a window opened but it isn't there | Fixed after v0.24.0: opening a synth window on a track with no bound instrument (or a hosted-plugin instrument) now answers with a typed error naming the binding path instead of a false ack. |
| `chain.pick` of a hosted plugin returns `busy` on a fresh boot | The plugin scan is still running. Wait a moment and pick again; `not_found` means the plugin isn't installed. |

## Where files live

Linux: config `~/.config/slooper/`, data `~/.local/share/slooper/`, projects
`~/slooper-projects/` (all settings, all movable). Windows:
`%APPDATA%\slooper\`, `%LOCALAPPDATA%\slooper\`, projects under your profile.
The full table is in [Projects & Export](Projects-and-Export).

<!-- 2026-12-26 (t_52d306e8), staging 5b028d32: update rows from the
     CHANGELOG fold; Cardinal t_5f31f553, Stochas t_d2236277 / t_5f102ac3,
     LSP t_33f40694; rack scan KB-14; chain.pick busy KB-15.
     verification notes: origin/main adfaf90, 2026-12-08. Rows marked "fixed
     on main" cite the CHANGELOG [Unreleased] fold: route-to-nowhere (R0),
     solo/Unsolo-all, per-input clips + silent-input drop, own-output
     refusal, ghost-clip exactness, child-lane removal confirm, sample-edit
     persistence + violet edit chip, docked-drag hold, per-row chain load
     status, MCP synth-open typed refusals. rustc requirement for the whole
     scripted suite: src/fx.rs:1549 + live probe (0 effects/0 synths without
     it, 24/9 with it). Parallel cold-boot compiles: src/scriptbuild.rs.
     CLAP paint fix: v287 (PR #276, main adfaf90) + Known-Bugs KB-2 for the
     Windows/GPU watch item. chain.pick scan gate: card t_8174c3d6. Large-
     folder import freeze: card t_8fc836c2 (open). Master chain only in
     whole-project export: docs/USAGE.md "Export". Crash folder:
     src/crash.rs:1-32 + src/paths.rs:211. -->
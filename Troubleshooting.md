Work down the symptom. If your case isn't here, open
an [issue](https://github.com/actually-god/slooper/issues) — include the
status line text and (Windows) the crash dump listed in the report
window.

## Launch & audio

| Symptom | Fix |
| --- | --- |
| "no JACK server" on Linux | Start PipeWire or `jackd` — slooper never spawns one (by design). With PipeWire running, install `pipewire-jack`. |
| Engine shows ready, no sound | ☰ settings → tick **output** ports → **Apply Selection**. Selections persist, but hardware changes need a re-apply. |
| No input | Same panel, **INPUTS** — and confirm the port you ticked is actually your mic/interface's *output*. |
| Pops/clicks, dropouts | You're outrunning your buffer under load: raise your server's block size (QjackCtl / WirePlumber / your ASIO panel). The status line reports xruns. |
| Record button does nothing | Takes write into the **primary (first) rack folder** before they can become clips — if you removed every folder, press **+ folder**; the status line names the reason. |
| Recorded take starts late/early | Settings → **latency (ms)**; also check auto-quantize/snap for grid drift you can *hear*. |
| VST editor window doesn't open | The plugin refused (the status line says so) or its GUI needs a helper (yabridge on Linux). The session survives either way — the audio slot keeps working. |
| Sound died when the audio server went down (Linux) | USB-DAC unplug, device-profile switch or a PipeWire crash: the status line reads **JACK server lost — reconnecting…**, and slooper rebuilds its client by itself — port choice and MIDI links come back automatically and it echoes **JACK server recovered — audio restored** (server name and sample rate appended). A server that keeps *refusing* gets three rebuilds and then stops; re-pick your ports in ☰ settings to retry immediately. |

## MIDI

| Symptom | Fix |
| --- | --- |
| Controller "not seen" | Watch the bottom **MIDI monitor** while moving a knob: no events → connection problem (Linux: connect your device to `slooper:midi_in`; Windows: ☰ settings → **MIDI INPUTS**). Events visible but actions don't fire → bind them (settings → MIDI bindings). |
| Takes full of junk notes | You're recording unbound traffic — that's by design (MREC = every unbound message). Bind the noisy controls, or unarm MREC. |
| VSTi plays nothing | Check the track's ♪ binding actually loaded (status line reports failures); re-run **Rescan Plugins** after installs. |
| Pitchy/off-key playback of a synth | Check the sampler's root note / key map mode — a chromatic map pitches one sample per key; split maps don't. |

## Timeline & clips

| Symptom | Fix |
| --- | --- |
| Clips skip at the loop wrap | Length doesn't divide the grid: select the asset → **Quantize**, or enable **auto-quantize**. |
| Paste landed "somewhere else" | Paste targets the track nearest your **last click**, at the playhead — click the intended track first. The view always scrolls to the pasted clips. |
| A clip looks dark at the end | That's a **silent extension** you dragged past the asset end — the amber marker is where real audio stops; drag the edge back. |
| Trim won't go past a point | Trimming windows the asset; drag the head **outward** to re-expose what you cut earlier. |
| Deleted an asset's file by mistake | **Remove** in the rack never touches the file on disk; if *you* deleted the file, slooper re-finds it by name in the project's audio folder or any rack folder. |
| Sampler map / drum kit loads full of `(missing)` | Only a genuinely gone file does that — maps and kits resolve their samples through your rack folders even after a restart or a moved folder (slots re-point to the new location automatically). The load message names each missing slot: re-add that folder or re-pick that one sample. |

## Effects & plugins

| Symptom | Fix |
| --- | --- |
| Script effect "compile failed" | The error text is in the chain window — fix the script, hit **Rescan**. Missing rustc entirely → install Rust — slooper notices a new or repaired toolchain while running (no restart needed); the bundled suite still works without Rust. |
| A plugin slot says *not loaded* | Its file moved or the vendor update broke it; the slot keeps its position until the next rescan. Fix the file, rescan. |
| MP3/OGG export does nothing | Install **ffmpeg** (WAV/FLAC need nothing). |
| No **program** picker in a plugin's PARAMETERS window | Only plugins that expose factory programs show one (VST2/VST3 — the plugin decides). CLAP's v1 ABI has no factory list; plugin-side preset loads still echo and persist. |
| Export sounds different from playback | It can't, by construction — if it *seems* different, compare the same span: export renders the full loop region/selection boundaries you chose, tails included. |

## Where files live

Linux: config `~/.config/slooper/`, data `~/.local/share/slooper/`,
projects `~/.local/share/slooper-projects/` (all settings, all
movable). Windows: `%APPDATA%\slooper\`, `%LOCALAPPDATA%\slooper\`.
The full table is in [Projects & Export](Projects-and-Export).

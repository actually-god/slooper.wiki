Two separate wiring systems share the mixer: **routing** (where a track's
*sound* goes) and **sidechain** (which tracks *key* an effect's
detector). They never touch each other — changing a route never moves a
sidechain key, and a sidechain pick never routes audio. Both are edited
on the mixer strip or column: **Route** and **SC**. With the bundled
**analog** theme you can also drag a cable from one track's jack to another.

## Routing — where a track's sound goes

A track's **destination set** is **Master** and/or any subset of the
other tracks. Default: Master only. There is no separate "bus" object — a
**bus is just a track** (typically one with no clips): it already has a
fader, pan, mute, FX chain and strip, so routing into it, renaming it,
or chaining bus → bus needs nothing new.

### The Route popup

- Opens from the strip's **Route** button. **Master** is listed first,
  then every other live track by name.
- A plain click toggles an entry; **Shift-click** turns a run on — the
  same as in the SC popup.
- An entry that would close a loop is **disabled** with a hover reason
  (*would create a cycle with track N*). The graph is always a DAG; a
  hand-edited project file that contains a cycle loads with the loop
  edges dropped and the status line says `dropped N routing edge(s) —
  cycle`.
- **None** (listed first, selected exactly while nothing is picked) —
  routes the track **nowhere**. It feeds no master and no bus, so it
  goes silent everywhere routing decides (live, exports and stems) while
  its sidechain sends keep keying. Re-pick Master (or any bus) and the
  audio returns bit-for-bit; it is a routing choice, never a mute.
- The badge beside **Route** names the destinations whenever the set isn't
  the default (`Master, T2`; **`None`** = nowhere). Hover it for the full
  list. Every change echoes a status line (`route 3 → master off`).
- Saved with the project. An **old project** with no routing data loads
  every track routed to Master; an **explicit empty set** means nowhere.

### What actually travels down a route

A routed edge carries the sender's **pre-effect-chain signal** — its
clips and instrument after the **vol × gain** trim, **mono, before its
own chain and before pan** — straight into the **destination's chain
input**. So:

- the **destination's effects process everything it receives** (an
  effect chain can span several tracks), and its **pan** shapes it;
- a cascade A → B → C forwards each node's material *before* that node's
  own chain, so C's chain hears A raw;
- **fan-out is a unity copy** — routing to three places does not
  attenuate by a third, and there are no per-route send knobs;
- the **destination's fader never rides material it received** (each
  source's level was baked at its own trim); its chain, pan and mute
  **do** apply — muting a bus mutes everything it received;
- the **sender's own pan does not** ride the edge, and a track still
  adds its own processed output to Master exactly as before when Master
  is in its set (a Master-only project is bit-identical to older
  releases);
- delivery is **sample-aligned, zero added latency**.

Meters keep showing a strip's own signal, not what it received. Routes
never change what a **take** records — takes stay raw. Exports follow
the same graph, so what you hear is what renders.

## The master channel

**Master** is a real processing channel: every track routed to it
contributes its post-chain, post-fader output, the sum passes through the
master's **own effect chain**, and *then* the master fader, the meters
and the output ports. Open it with **FX · N** in the MASTER OUT window
(`MIXER CHAIN — MASTER`). Today the master chain takes **script effects
only** (plugin hosting there is a documented follow-up), has **no
sidechain input** (its slots read silence) and no automation targets, and
carries no instrument. An empty chain is bit-identical to releases
without it. The **full-project export** runs it; per-track stem and
selection exports do not. Details: [Mixer & Master Out](Mixer-and-Master-Out).

## Sidechain — listening, not sending

Sidechain processing lets one signal control a *different* signal's
processor: the classic pump is a compressor on the pad whose detector is
driven by the kick. In slooper, source selection is **the listener's
decision and nothing else** — there is no sender-side control, and a
source track's strip never shows who keys off it.

### The SC popup (track level)

The **SC** button on the **listening** track's strip opens a popup of
the other tracks (a track never keys itself). Click toggles a source,
**Shift+click** turns on a run, **none** clears them all. Each **ON**
source row carries its own **receive level** — a **0–200 %** slider with
a `nnn %` readout — so one target can mix several keys (50 % kick +
100 % bass); the status line echoes the pair and percent on release. The
badge beside **SC** names the tracks that key this one.

### Per-effect override

The SC popup also has a section for each effect whose sidechain is turned
on (the toggle in the effect's editor; the Vocoder always has one): pick
what *that one effect* listens to. An empty pick means "use
the track's SC row"; a pick makes the effect's list **exclusive** (the
track-level picks stop contributing to that slot); **track row** hands it
back. The status line echoes `sc "<effect>" listens to track N on/off`.
The chain window itself no longer edits sidechain — it shows a read-only
line listing what is keyed where and points at the mixer's **SC**.

### What gets keyed

- **Script effects:** a sidechain-aware effect (ABI v2+) receives the
  summed key. The **Vocoder** always does;
  **Compressor, Limiter and Multiband** carry an **`ext sc`** slider
  (0 = old behaviour, 1 = the detector follows the chosen sources),
  **Filter** becomes a keyed wah, and **Delay** ducks its echoes on the
  key. See [Effects & Plugins](Effects-and-Plugins) for the roster.
- **Hosted plugins** that expose a side-chain input hear the key too:
  a **VST3** with a side-chain input bus, or a **CLAP** with a second
  non-main audio input port, receives the selected sources (a mono key,
  duplicated across the bus's channels). Plugins without a side-chain
  input behave exactly as before.

### The key tap (why muting the sender doesn't un-duck)

The key is tapped from the sender's **dry, pre-chain signal after its
gain and pan**, and **before — and fully independent of — its volume
fader, every mute and solo**. Muting a sender, dragging its fader to
zero, or soloing another track silences its **audio** but never its
**key**. The master gain never scales the key either. The key arrives
**one audio block late** (~2.6 ms at 48 kHz / 128 frames), well below any
detector's attack, which keeps the whole graph feed-forward with no
extra latency to compensate. **Export ducks exactly like the live mix.**

Limits worth knowing: the key bus is **mono**; a **muted MIDI** sender
keys a target only when its synth instance is dedicated to it (tracks
sharing one instrument — several strips on the default piano — should
route from an audible track or get their own instrument); old projects'
sender-side `send` / `s-pan` trims are ignored on load (they were
retired in favour of the listener's receive level).

Continue at [Mixer & Master Out](Mixer-and-Master-Out) for the strips
themselves and [Effects & Plugins](Effects-and-Plugins) for the chain.

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: badges name tracks (v1292),
per-effect scopes moved into the SC popup (v436), Sidechain Compressor
deprecated into Compressor (v349), cable drag (src/ui/cable_drag.rs).
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719 (design docs are the binding law and
were cross-checked against the shipped UI strings below).
- Destination set / bus-as-track / u8 encoding: docs/MIXER-ROUTING.md §3.
- Pre-chain mono tap into destination chain input, fan-out unity copy,
  destination fader never rides received, cascade, zero latency:
  §4 (v253 amendment) laws 1-5; CHANGELOG [Unreleased] "Routes now feed the
  destination's EFFECTS (pre-chain tap)". Code: src/audio/mod.rs:8146-8158
  (x = a*av + rt_in[t][i] into fx_mix) and :8195 comment "master-routed
  contribution folds in at today's exact point".
- None / R0 / "sends to nowhere yet" / legacy rows = Master: §7 (v254),
  §10; CHANGELOG [Unreleased] "A channel can now route to nowhere".
  Cycle-disabled hover: src/ui.rs:32847 "disabled: would create a cycle with
  track {}"; load-time drop echo "dropped N routing edge(s) — cycle"
  src/ui.rs:22380-22385 (docs §6.3).
- Master channel: docs/MIXER-ROUTING.md §13 (v272) incl. script-only,
  no-SC, no-automation, full-export-only (§13.1-13.3).
- Listen-only SC model, SC popup, SC<n>/SC+ badge, receive slider 0-200%:
  docs/SIDECHAIN.md "LISTEN-ONLY model (v260)" + "Mixer integration";
  slider range src/ui.rs:33048 Slider 0.0..=2.0; per-effect SC/track row
  src/ui.rs:33194 small_button("track row"), echoes :5001/:5022.
- ext sc sliders: grep '"ext sc"' effects/ -> compressor, delay, limiter,
  multiband, vfilter (docs/SIDECHAIN.md v207 MIX-SC-3); sidechain_comp +
  vocoder consume the row natively.
- Hosted plugin SC bus: docs/SIDECHAIN.md "Hosted plugin side-chain bus (v260)"
  (VST3 busType 1 SideChain; CLAP non-main input port; mono key duplicated).
- Tap law + 1-block lag + mute/fader/solo independence: docs/SIDECHAIN.md
  "The tap (v95 semantics)" + "The SC bus" (v215_solo_never_gates_sc_taps);
  muted-MIDI-sender limit: "MIDI senders"; self-pair send/s-pan ignored:
  v260 migration law (config.rs).
-->
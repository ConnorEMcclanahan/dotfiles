# Volume pill (Sway + PipeWire)

A bottom-centre overlay pill that appears whenever **any** sink (speakers, HDMI,
headset) or source (mic) level or mute state changes - the Nothing Headphone (a)
roller, the analog speakers, HDMI, waybar, the media keys. Every path into
PipeWire raises it; nothing is keyed to one device.

Per-app streams are **off by default**. A browser opening a tab, a game starting
or WirePlumber restoring a stream change a sink-input's volume, and a pill for
"LibreWolf 139%" out of nowhere is not a volume change the user made. Set
`VOLUME_OSD_APPS=1` if you ever want those.

```
        speaker icon            43%
        ==========------------------
        Starship/Matisse HD Audio Controller
```

- Catppuccin Mocha, matched to `~/.config/waybar/style.css`:
  card `#11111b` @ 94%, border `#313244`, text `#cdd6f4`, accent `#89b4fa`,
  muted `#f38ba8`, caption `#6c7086`. 22 px radius, 64 px above the bottom edge.
- Drawn as a layer-shell surface on the **overlay** layer with
  keyboard-interactivity `none`, so it never takes focus or clicks.
- Appears on the **focused** output, holds 900 ms after the last change, then
  fades out over 180 ms.
- Only a **level or mute change** raises it. A sink also emits events when a stream
  starts or a device wakes up; those are ignored (verified: suspend/resume of a
  sink and re-setting the same volume render nothing).
- Volume keys: `XF86Audio{Raise,Lower,Mute}` are bound in
  `~/.config/sway/config.d/20-custom.conf` to `~/.local/bin/vol up|down|mute`
  (`wpctl`, capped at 100%), so a keyboard volume wheel/knob works and raises the
  pill like any other change.
- Caption = the thing that moved: the sink description, or `Mic: <source>` for a
  real capture device (monitor loopbacks are skipped - they mirror their sink
  and would double every speaker pill).

## What cannot raise it (and why)

A **gain knob on powered analog speakers** is not a volume control this machine
can see. It turns down the amplifier inside the speaker; the sound card's
output level never changes, so no pulse event, no ALSA control change, and no
poll diff happens. That is not a bug the pill can fix - if you want the pill for
that knob, park it at a fixed detent (it is a plain attenuator, so `max` is
fine) and ride the volume in software instead: the keyboard knob, the media
keys, or scrolling the waybar speaker icon. All three raise the pill.

`volume-trace` settles it for any wheel in 15 seconds: run it, turn the wheel,
and if it prints nothing the wheel is not wired to the computer at all.

## Files

| What | Where |
|---|---|
| the OSD | `~/.local/bin/volume-osd` |
| service | `~/.config/systemd/user/volume-osd.service` (enabled) |
| wheel diagnostic | `~/.local/bin/volume-trace` |

## Why the roller needs its own signal

The headset uses AVRCP *absolute volume*: it reports a level 0-127 over the
control channel (`org.bluez.MediaTransport1.Volume`), and PipeWire copies that
into the bluez sink. Two things follow, both measured on this machine:

1. The copy is **silent for pulse subscribers** - `pactl subscribe` never fires
   for a roller change, which is why a sink-only watcher showed nothing.
2. The transport's `PropertiesChanged` signal *is* readable **without root**
   (a plain signal match, unlike `busctl monitor`, which needs privileges).

So the daemon watches all of it: `pactl subscribe` for every sink and source
(plus app streams with `VOLUME_OSD_APPS=1`), the system-bus transport signal for
the headset, and a 400 ms sink diff as a safety net for level changes that no
subscriber ever hears.

### Why it used to look confused on fast scrolls

One notch produces 3-4 events: the AVRCP level, PipeWire's write-back echo of
it, then ~300 ms later a sink event carrying a rounded copy that lags behind.
Rendering each one in arrival order meant the number jumped backwards and stuck
at stale values. Now everything is funnelled through one router that:

- coalesces for 30 ms and renders at most every 70 ms (latest value wins),
- drops only a *repeat of the same level* (under 0.5%) within 120 ms of the
  previous render - that is the echo. It used to drop anything under 2.5%,
  which silently ate every 1% scroll: waybar's default `scroll-step` is 1, so
  scrolling the speaker icon moved the number but raised no pill. Waybar now
  scrolls in 5% steps (`scroll-step: 5`) to match `vol`.
- ignores `pactl` sink events for 450 ms after a transport update (they lag),
- ignores a state that is already on screen (within 1.5 s), so when both the
  pulse event and the poll diff report one change - or the headset's write-back
  lands late - the pill flashes once,
- caches the sink list for 2 s so scrolling never spawns a `pactl` per notch.

### The poll safety net

Some changes never reach a subscriber: an AVRCP write-back that lands late, a
USB DAC's own knob, an app writing through a stale connection. So every
`VOLUME_OSD_POLL_MS` (400 ms) the daemon diffs all sinks against its last
snapshot and renders anything that moved. It primes silently on start, ignores
devices appearing/disappearing (that is not a level change), and costs about 1%
of one core - set `VOLUME_OSD_POLL_MS=0` to turn it off.

## Usage

```bash
volume-osd --which          # outputs seen by GDK + which one the pill uses
volume-osd --preview 42     # show it once at 42% (5 s) without touching audio
volume-osd --show           # raise the pill now, even if nothing changed
systemctl --user restart volume-osd
volume-trace 15             # what a wheel does (and does not) emit, 15 s
journalctl --user -u volume-osd -f      # every render, one line each
```

Env overrides (set them in the unit with `systemctl --user edit volume-osd`):

| Var | Default | Meaning |
|---|---|---|
| `VOLUME_OSD_MONITOR` | focused output | monitor index to draw on |
| `VOLUME_OSD_HOLD_MS` | `900` | how long the pill stays |
| `VOLUME_OSD_FADE_MS` | `180` | fade duration, `0` disables it |
| `VOLUME_OSD_POLL_MS` | `400` | sink poll interval (safety net), `0` disables |
| `VOLUME_OSD_APPS` | `0` | `1` also pilled per-app (`sink-input`) changes |

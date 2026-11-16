# Usage profiles and Game Boost

From v0.1.0-alpha.19, **Profile** in Viewer Settings sets picture quality and
frame rate together. The choice is saved for this viewer and applies to open
desktop sessions without reconnecting. On Android, choose it in Settings before
connecting; the saved **Smoother video** setting becomes **Gaming**.

| Profile | What changes |
|---|---|
| Office (default) | Keeps the picture clear for everyday work. |
| Gaming | Smoother motion, up to 60 frames a second if the computer you connect to allows it; uses more data. |
| Slow connection | Sends less data; the picture is less sharp. |
| Battery saver | Saves power on the computer you connect to. |

The host sets the frame rate and bandwidth limits. Office, Slow connection and
Battery saver use up to 30 frames a second; Gaming uses up to 60, only if the host
allows it. A changed host bitrate is used as chosen; with the default, quality
follows the screen's size within the host's limit. Slow connection halves that
target. Every profile stays within those limits when switching monitors or when
the screen size changes. Host Settings can reset quality and frame rate to their
automatic defaults. Choosing a
different profile restores its own target; choosing Slow connection twice does
not halve it twice. Battery saver saves work on the host; it does not change the
viewer's decoder. It tries the host's graphics card encoder; if one is unavailable
or fails, video continues with the usual encoder and the viewer is told. A Linux
host currently has software encoding only, so it continues with that encoder.

Profiles need protocol v8 on both computers. With an older host, Gaming requests
Game Boost and the other profiles turn it off; bitrate, encoder choice and the
desktop frame rate stay as that host sets them. Battery saver cannot guarantee
graphics-card-only encoding with an older host.

## Game Boost

Introduced in **v0.1.0-alpha.3 as an experimental feature**, off by default.
This is not a stable release or a claim of gaming-ready latency.
Update **both** computers together (see [protocol versions](interaction-controls.md)).

## Use

Open Viewer Settings from the launcher or with its shortcut (**Ctrl+Alt+S** unless changed) while connected.
From v0.1.0-alpha.19, choose **Gaming** under **Profile** to apply Game Boost.
Earlier viewers have a **Game Boost** button.
**Ctrl+Alt+G** toggles it while the remote window is focused; its shortcut can be
changed in Settings. An older custom binding using that shortcut is preserved,
with Boost assigned another available binding.

Boost is off by default. Its saved value is reused on the next connection.
The window title says "applying" until the host acknowledges a frame produced
with the requested profile. From v0.1.0-alpha.19, the shortcut switches between
Gaming and the previous profile; before that, it returns to the host's desktop settings.
Settings are shared by viewer sessions on this Windows account.

## Implemented behavior

- Host encoding targets up to 60 FPS within the host's frame rate setting. Gaming
  uses the usual encoder choice: the graphics card where available, then Windows'
  software encoder, then OpenH264. Gaming limits the card's queue to one picture.
  The graphics card's encoder and Windows' own
  keep their single low-latency setup; where OpenH264 is used instead, it
  switches to its real-time camera/video preset, low complexity, four encoding
  threads and frame skipping for bitrate control. Before usage profiles, desktop mode restores the
  connection's original FPS (and OpenH264's screen-content preset with two
  encoding threads). Rapid changes are coalesced with a 250 ms minimum
  between encoder reconfigurations.
- Outside Gaming, a graphics card's encoder that works on two pictures at once gets the next
  one while it encodes the last, so the time it takes over each, 15 to 30 ms at
  desktop sizes, does not hold the frame rate below 60. Whether it does shows in
  how long its pictures take: one that takes them in turn would only keep the
  next one waiting, and gets one at a time, as the other encoders do. The host's
  log says which it is. Frames leave in the order their pictures were taken.
- A new encoder starts each profile change with a keyframe and codec headers.
  No display mode switch, fixed resolution, scaling change or reconnection is used.
  The host's bitrate ceiling is preserved; Boost does not raise bandwidth
  automatically. A low bitrate can reduce motion quality.
- The viewer keeps at most one pending encoded frame in Boost after draining any
  existing desktop backlog (plus a frame being decoded and network buffers).
  Every dependent H.264 frame is decoded in order. When behind, unnecessary RGB
  conversions are skipped, not the decoder's reference frames.
- Audio prebuffering changes from 40 to 20 ms, with a trim threshold of 60 rather
  than 150 ms. Existing buffered audio is trimmed when enabling Boost. Smaller
  buffers may cause more underruns on an unstable connection.
- Repaint notifications are coalesced. Adjacent queued absolute mouse movements
  use the latest position, but never cross keyboard, button, scroll, permission
  or pointer-epoch boundaries. Held keys and mouse buttons are released when
  changing profiles; normal focus-loss/disconnect release remains in place.
- Host mouse/clipboard permissions, safe local-host takeover, cursor indicators,
  authentication and fingerprint checks are unchanged.

The FPS label is a **target**, not measured throughput. Audio buffer targets are
**not** end-to-end latency. Existing --stats output reports local encode/decode
work and throughput; it does not measure input-to-display latency.

## Limitations

This Boost preset uses keyboard and **desktop/absolute**
mouse input, not a complete replacement for a dedicated game streamer. Relative
mouse capture for FPS game cameras, GPU decoding, automatic congestion
adaptation and in-window latency statistics still need implementation.
No controller or USB passthrough is included.

Native 4K at 60 FPS is not guaranteed. Some games may reject injected input or
use capture paths not supported by the current desktop capture. No anti-cheat
bypass or elevated input driver is installed.

## Validation

Automated coverage includes protocol serialization, old settings migration,
shortcut conflicts, stale acknowledgements, permission preservation, held-key
release, audio trimming/restoration and ordered bounded video queues. A synthetic
static capture runs through the production host encode loop and a real decoder,
switching profiles live without resizing.

Before releasing, test on **two Windows computers**:

1. Connect both new builds, including with clipboard and host mouse permission off.
   Choose Gaming and use its shortcut; permissions must remain unchanged.
2. Toggle during a moving scene and on a static desktop. The title must acknowledge
   the host's frame rate up to 60 FPS, then the previous profile's target when disabled. Check resolution
   and remembered viewer window placement are unchanged.
3. Hold W or a mouse button, toggle mode or move focus away, and verify no stuck
   input. Move the physical host mouse and verify the no-snap handoff still works.
4. Exercise keyboard plus mouse in a desktop-pointer-compatible game, in windowed
   and borderless modes. Record actual FPS/encode/decode work with --stats.
   Do not treat an FPS game needing relative input as supported.
5. Test 1080p, 2560x1600 and 4K, wired and Wi-Fi, and a temporary network stall.
   Check audio recovery and motion quality. Compare actual input-to-display
   latency externally before publishing performance claims.
6. Disable Boost, reconnect, and restart the viewer: saved state and desktop
   restoration must work. Older supported hosts must receive only Game Boost
   on or off and continue with their own other settings.

Two-computer visual/gameplay and end-to-end latency validation is still pending.

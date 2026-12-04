# The mini: plug in, it plays

A small gift version of the appliance: a 32×16 LED panel on the front, a glow strip on
the back, a mic, and nothing else. No Pi, no cloud, no WiFi setup. Plug in the power and
it cycles through the guitar's look library forever, alternating an audio-reactive look
with an ambient one every 30 s. The strip on the back runs a matching look in sync.

It is built from leftovers: a **spare carrier board**, an ESP32-S3 devkit, a mic board,
the BTF FCOB strip, and an indoor **32×16 1/8-scan HUB75 panel** (IFH6-32x16-8S).

## Parts

| Part | Notes |
|---|---|
| Carrier PCB + the parts listed below | A leftover from the 5-pack |
| ESP32-S3-DevKitC-1, genuine Espressif (N8R8 or N16R8) | 0.9" rows, same as Board 1 |
| Mic board with INMP441 + 6-pin JST-XH cable | Same as the guitar |
| 32×16 HUB75 panel, 1/8 scan, with ribbon and power pigtail | IFH6-32x16-8S. A 1/4-scan "outdoor" P10 panel will **not** work with this build |
| BTF FCOB WS2812B 5 V strip, cut to the back of the case | Cut on the printed marks, keep the input end |
| 330 Ω resistor, 470–1000 µF 6.3 V+ cap | At the strip end, as in [`led-strip.md`](led-strip.md) |
| 5 V brick, ≥ 4 A, 5.5 × 2.1 mm | Panel ≤ ~1 A, strip capped at 1.5 A in software, ESP 0.5 A |

## Populate the carrier (only part of it)

Fit: Q1, RG, CB1, CB2, C3V3, J_PWR, J_PANEL, JP1, J_ESP_L, J_ESP_R, J_HUB, J_KNOBS, J_MIC.

Leave off:

- **C7.** It is a 100 nF cap on GPIO 2 and it smears the strip's data. This one matters.
- R1–R7 and C1–C6 (the knob filters; there are no knobs).
- J_PI, JP2, JP3 (no Pi).
- J_SW: put a wire link across it, or wire a toggle there for an on/off switch.

## Wire

```
5 V brick ─► J_PWR (J_SW linked)
J_PANEL screws ─┬─► panel power pigtail
                └─► strip +5 V / GND   (470 µF across them at the strip)
J_HUB ─► panel ribbon ─► panel IN
J_MIC ─► mic board (same 6-pin cable as the guitar)
J_KNOBS pin 7 (GPIO 2) ──[330 Ω at the strip end]──► strip DIN
J_KNOBS pin 8 ─► GND (optional data-line ground, the screws already share it)
```

Wire the mic with the power off: the INMP441 only starts on a real power-up.

## Firmware

The guitar's fork, [Kiwi-Tech-Lab-DNA/WLED-MM](https://github.com/Kiwi-Tech-Lab-DNA/WLED-MM/tree/nowplaying),
built **without** the `room_mic_uploader` usermod. That removes the cloud, knobs and UART,
and nothing claims GPIO 2 back from the strip. The fork adds HUB75 type **109
(32×16)**. Stock WLED-MM has no 32×16 indoor type.

Add this env to the fork's `platformio_override.ini` (gitignored):

```ini
[env:mini]
extends = env:esp32S3_8MB_PSRAM_M_opi
board_build.flash_size = 8MB          ; fits N8R8 and N16R8 alike
board_upload.flash_size = 8MB
board_build.partitions = ${esp32.large_partitions}
upload_port = /dev/ttyACM0
upload_speed = 921600
monitor_speed = 115200
build_flags = ${env:esp32S3_8MB_PSRAM_M_opi.build_flags}
  -D WLED_RELEASE_NAME=nowplaying_mini
  -D SECTION9_2_PINOUT
  -D SR_ENABLE_DEFAULT
  -D SR_DMTYPE=1 -D I2S_SDPIN=40 -D I2S_CKPIN=38 -D I2S_WSPIN=39 -D MCLK_PIN=-1
  -D LEDPIN=2 -D RLYPIN=-1
lib_deps = ${env:esp32S3_8MB_PSRAM_M_opi.lib_deps}
```

No `CLIENT_SSID`: the mini never joins a network.

Pull **JP1** first, plug in USB, then:

```sh
pio run -e mini -t erase -t upload
```

Unplug USB, put JP1 back, power from the brick.

## Provision

The board comes up with its own hotspot, **WLED-AP** (password `wled1234`). Join it from a
laptop and run, from the fork:

```sh
STRIP_LEN=<pixels on your strip> ./mini-config/provision-mini.sh
```

It sets the 32×16 panel and the strip bus, the mic and the power limiter, then uploads
the GIF assets, the Mountain palette and the presets. It reboots and prints `PASS` once
the playlist is running.

The presets come from the guitar's curated library (`board1-config/library.json`), so
re-running the script after a curation pass picks up the new looks. Each panel look is
paired with a strip look from the same bucket (audio or ambient). Knobs:

| Env var | Default | What |
|---|---|---|
| `STRIP_LEN` | required | Pixels on the cut strip. Set it, then check that the last pixel lights |
| `SECS` | 30 | Seconds per look |
| `MAX_MA` | 1500 | Strip power limit. The panel is not counted |

## The case

- Front: the panel behind Black LED acrylic (or smoke), like the guitar.
- Back: the strip behind the P95 diffuser with a few mm of air gap.
- Mic: give it a hole or a grille in the case. It hears the room through the wood
  poorly.
- Power: a panel-mount jack on the case wall, so a pulled cord tugs the wood and not
  the board.

## For your friend

Plug it in. It plays. To pick a look by hand, join **WLED-AP** on a phone and open
`4.3.2.1`. A preset switch stops the playlist until the next power cycle. To lock out
neighbours, change the AP password under WiFi Settings.

## Gotchas

- **Mic flat (looks don't react):** power-cycle; a reboot does not restart the I2S mic.
  If it is too twitchy, lower Gain in Sound Settings (the INMP441 on wled-frame liked 30).
- **Strip dark:** check C7 is off and the strip segment is not frozen (snowflake).
- **Looks tuned for 64×32 crop oddly at 32×16:** delete those presets in the web UI, or
  drop them from the library and re-provision.
- **Ambient looks also play when music is on:** this is deliberate. The playlist is a
  fixed alternation. Quiet-room detection needs a usermod.

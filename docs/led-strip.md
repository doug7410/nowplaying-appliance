# Option: a glow strip behind the back cover

Not part of the base build. This is the cheapest way to get an addressable strip inside
the guitar body, lit by the **same** WLED instance and the same FFT that drives the
HUB75 panel. The only carrier change is removing one capacitor (C7). The back cover becomes diffuser
acrylic; the front shows the panel, the back breathes with it.

The whole trade is: **you give up all three knob pushes.** Read [Why the ladder
pin](#why-the-ladder-pin) before deciding.

> **Strip frozen or dark? Check the segment's freeze (snowflake) flag before the
> hardware.** A frozen segment stops sending new frames: the strip holds its last frame
> (or stays dark after a power cycle) and GPIO 2 measures ~0 V, which looks exactly like
> a dead pin. On a healthy pin, a lit strip reads ~1–2 V DC on the data line. And never
> touch 5 V to the data line on the carrier side of the resistor: GPIO 2 is 3.3 V only.

## What you lose

All three push switches share **one** ADC pin — GPIO 2, `SW_LADDER` — through the
resistor ladder on the knob board (0 Ω / 3.3 kΩ / 10 kΩ, read as voltage levels). There
is no way to free one press; it is all three or none.

Today only the MODE press is implemented (jump home). BRIGHT and GAIN presses do
nothing. So the real cost is one function, and jump-home is still reachable by turning
MODE. **All three encoders keep full rotation**, GAIN included.

The alternative — taking `GAIN_B` (GPIO 42) instead — costs you a whole working knob.
The ladder pin is the cheaper sacrifice.

## Parts

| Part | Qty | Notes |
|---|---|---|
| WS2812B strip, 5 V, **1 m, 60 LED, IP30** | 1 | BTF-LIGHTING "WS2812B IC RGB LED Strip, UL Listed, DC5V 3.28FT 60LED IP30", ~$8. BTF is the brand WLED users actually run. IP30 (bare) diffuses better behind acrylic than IP65 silicone. **Upgrade:** the COB version (FCOB WS2812B DC5V 3.2FT 160LED 5mm IP30, ~$14) has no visible dots through a diffuser — same wiring, the brightness limiter absorbs the extra density. **Cuttable every 12.5 mm** (2 LEDs) at the printed marks, so buy the 1 m and cut it to the back cover: keep the input end, cut on the pad line, set the real pixel count in WLED |
| 3-conductor hookup wire, ~30 cm | 1 | Or reuse the freed brown `SW_LADDER` conductor for data and run 2 wires for power |
| 300–500 Ω resistor, axial | 1 | Inline on data at the strip end. Optional, cheap insurance |
| 470–1000 µF 6.3 V+ electrolytic | 1 | Across the strip's 5 V and GND at the strip end |

Do not buy a 12 V strip and do not buy a non-addressable (analog RGB) strip: the first
needs a second supply, the second needs a MOSFET and a spare PWM pin you do not have.

## Wiring

The strip hangs off the existing knob harness and the existing panel power terminal.
One part comes off the carrier first.

```
J_KNOBS pin 7 (brown, SW_LADDER, GPIO 2) ──[330 Ω]── strip DIN
J_PANEL screw terminal, P5V  ─────────────────────── strip +5 V
J_PANEL screw terminal, GND  ─────────────────────── strip GND
                                          (470 µF across +5 V / GND at the strip)
```

1. **Remove C7 from the carrier.** It is the 100 nF debounce cap from `SW_LADDER` to
   GND, right for a button and fatal for an 800 kHz data line: it rounds every bit into
   mush. On an assembled board, clip one leg flush. R7 (10 kΩ pull-up) can stay.
2. **Pull the brown wire out of the J_KNOBS housing at the knob-board end.** Leave it
   crimped at the carrier end. It now runs carrier → strip only.
   If you leave it landed on the knob board, all three switch commons hang off your data
   line and any knob press shorts it toward ground mid-frame.
3. Second pair of wires under the `J_PANEL` screws, alongside the panel pigtail. Two
   wires per screw terminal is fine at this gauge; tug-test both.
   **Not** from the Pi's 5 V header pins — those are back-fed from the carrier through
   JP2/JP3 and a thin cable already carrying the Pi and the screen.
4. Data is 3.3 V into a 5 V strip. Marginal on paper, fine on a 30 cm lead. If the first
   pixel flickers or shows wrong colours, sacrifice it as a level shifter (feed pixel 2
   from pixel 1's DOUT and ignore pixel 1) or put a 74AHCT125 inline.

## Firmware

**This is not runtime config only.** `-D LEDPIN=2` keeps WLED's *default* bus off the
HUB75 pins; it does nothing about `room_mic_uploader`, which claims GPIO 41/42 (GAIN)
and GPIO 2 (the ladder ADC) at startup. WLED will happily let you configure a bus on
one of those pins and report no error, and the pin will still sit as a pulled-up input
doing nothing. Measured on the bench: 3.27 V idle, open circuit, with WLED told to
drive 160 white pixels.

So step zero is a firmware change: in `usermods/room_mic_uploader/room_mic_uploader.h`
set both `SW[KNOB_N]` tables (in `knobsBegin()` and `pollKnobs()`) to `{-1, -1, -1}`. That
matters because `knobsBegin()` runs *after* WLED sets up its buses, so its
`pinMode(2, INPUT_PULLUP)` takes the pin back from the strip. Rebuild, flash over USB (first flash of a changed binary can't be OTA if
the partition table has no second app slot). Only then does the runtime config below
do anything.

1. **LED Settings** → add a second bus after the HUB75 one (start 2048): type WS281x, GPIO 2, length = your LED count,
   colour order per the strip (usually GRB).
2. **Automatic Brightness Limiter on**, max current **1100 mA** (WLED reserves 100 mA for the ESP, leaving ~1 A). This is the power
   budget, enforced in software — see below.
3. **Segments**: the panel is segment 0 (2D), the strip becomes segment 1 (1D). Give the
   strip its own audio-reactive 1D effect and a palette that complements whatever the
   panel look uses. Same instance, same FFT, same frame — sample-locked to the panel with
   no network, no protocol, no latency.
   Presets saved from the web UI delete every segment they don't use, so each look
   change would wipe the strip. The `room_mic_uploader` usermod puts it back within
   ~250 ms with its last look, which it keeps in `/strip.json` on the board. Pick the
   strip's effect in the web UI (the segment starting at 2048) and it sticks.

The provisioning script (`board1-config/provision-board1.sh`) writes both buses and the
limiter; set `STRIP_LEN` to your pixel count (default 206). The ABL ignores the HUB75
bus, so the limit applies to the strip alone.

## Power budget

The 5 V brick is ≥ 6 A and already feeds the panel (~2–4 A peak, ~0.3 A on real looks)
plus the Pi and screen (~1.5 A). Budget about **1 A** for the strip and let WLED's
limiter enforce it: 60 WS2812B at full white want 3.6 A, so the limiter will scale
brightness down before the rail sags. At ambient glow levels behind diffuser acrylic you
will not get near the cap.

If you want a longer strip than the budget allows, give it its own 5 V supply and tie
the grounds together. Do not feed it from both.

## Why the ladder pin

Alternatives considered and rejected:

| Plan | Why not |
|---|---|
| Hang the strip off the HUB75 panel's output connector | That port is a chaining port for another *panel*: parallel, externally clocked shift-register outputs plus A/B/C/D, CLK, LAT, OE. A WS2812 wants one self-clocked 800 kHz line. Nothing on it speaks that |
| Strip on the Pi's free header pins (SPI MOSI, or PWM GPIO 18) | Electrically the cleanest — no pin sacrifice at all — but Board 2 has no audio and no FFT. You get album-colour ambient wash and progress sweeps, never beat-reactive, unless you add an FFT frame to the UART protocol |
| Strip on the Pi, pixels pushed from Board 1 over the network | A round trip over WiFi between two boards 10 cm apart inside a wooden box, and you write and maintain a DDP/E1.31 receiver on the Pi. Also the APs that block Pi↔ESP32 traffic (see the UART gotcha in `board1-firmware.md`) break it outright |
| Second $5 ESP32 running stock WLED, audio sync in receive mode | Works, zero code, keeps all three knob pushes. Costs a second board to provision and power, and lands tens of ms behind the panel — invisible for ambient, not sample-locked. Fall back to this if the pushes turn out to matter |
| Take `GAIN_B` (GPIO 42) instead | Costs a whole working knob instead of two unimplemented presses and one reachable-another-way press |

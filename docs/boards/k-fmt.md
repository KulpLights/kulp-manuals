# K-FMT FM transmitter kit

A kit you assemble into a small FM transmitter for FPP. It broadcasts your show audio to any FM radio
nearby, and sends the playing song's title and artist as RDS text that most car radios display.

![K-FMT assembled](../assets/boards/K-FMT-photo.webp){ .board loading=lazy width="480" }

The K-FMT plugs into a **USB port** on the FPP device, which powers it and controls it, and takes its
audio from a **3.5 mm line or headphone output**. It works with any FPP device: a Kulp controller, a
BeagleBone, a PocketBeagle 2 or a Raspberry Pi. It doesn't need an FM socket on the controller.

!!! warning "FM transmission is regulated"
    Choosing a frequency and power level that are allowed where you live is up to you as the
    operator. The plugin can't check it for you.

## What you need

| | |
|---|---|
| FPP | **10.0 or later**, with the **KulpLights K-FMT/QN8027** plugin |
| USB | one free USB-A port on the FPP device (the kit includes a USB-A to USB-C cable) |
| Audio | a 3.5 mm stereo output on the FPP device, and a 3.5 mm stereo male-to-male cable (**not included**) |
| Tools | a small Phillips screwdriver, a wrench or pliers for the antenna nut, and, only for the optional [step 1](#1-short-c3-c4-r1-and-r2-on-the-module-optional), a fine-tipped soldering iron |

For the audio output, use any of these:

- a Kulp controller with built-in audio (K8-Pro, K8-Max, K16-Pro, K16-Max, K32-Pro, K32-Max,
  K64D-B, K128D-B, K16A-B or K32A-B): use its line out. See [Audio](../hardware/audio.md).
- a **Raspberry Pi 4 or 3 B+**: the headphone jack works, or use a [Pi-OLED](pi-oled.md) with audio
  for better quality.
- anything else, including a **Raspberry Pi 5**, a **BeagleBone** or a **PocketBeagle 2** on a board
  without audio: a [USB sound card](../hardware/audio.md#usb-sound-cards).

## What's in the kit

![K-FMT kit contents](../assets/boards/K-FMT-kit-photo.webp){ .board loading=lazy }

<small>Kit contents (a v1.0 carrier board is shown).</small>

- K-FMT carrier board, with the antenna connector already fitted
- QN8027 FM transmitter module, with its pin headers fitted
- aluminium case, two end caps (one plain with a round hole, one with the Kulp Lights logo) and screws
- telescopic antenna with an F-type connector
- USB-A to USB-C cable

## Specifications

| | K-FMT |
|---|---|
| Transmitter | QN8027 module, FM broadcast band, stereo, 50 or 75 µs pre-emphasis |
| RDS | station name (PS), RadioText and RT+ with the current song's details |
| Power control | High / Low, set in the plugin |
| Control | USB, through a CP2112 USB-to-I²C bridge on the carrier |
| Power | 5 V from the USB-C port, well under the 500 mA a USB port supplies |
| Audio input | 3.5 mm stereo jack |
| Antenna connector | F-type (75 Ω), as used on TV coax |
| Board size | 80 × 45.5 mm |

## Board map

![K-FMT v1.1 carrier from above](../assets/boards/K-FMT-top.webp){ .board loading=lazy }

With the logo at the top left, as in the picture:

| Part | Where | Details |
|---|---|---|
| USB-C | left edge, middle | Power and control from the FPP device. |
| Activity LED | left edge, above the USB-C port | Red/green. Both flash once when FPP connects. Green flickers when FPP sends to the transmitter (settings and RDS text) and red when it reads status back, so in use it flickers almost constantly. Either colour flickering means FPP is talking to the board. |
| Audio in | left edge, bottom | 3.5 mm stereo jack. |
| Module sockets | inside the white outline, middle | A **5-pin socket** at the top (the logo side) and a **4-pin socket** at the bottom. The QN8027 module plugs in here. |
| Antenna | right edge | F-type connector. |

## Assembly

### 1. Short C3, C4, R1 and R2 on the module (optional)

Many QN8027 modules ship with small capacitors in **C3** and **C4**, in line with the left and right
audio inputs, that cut off most of the bass and midrange. The radio then sounds thin and tinny, and
no setting in the plugin fixes it. On a stock module, 1 kHz comes through about 15 dB quieter than it
should and 100 Hz more than 30 dB quieter. The 1 kΩ resistors **R1** and **R2**, in line with them,
aren't needed either. The K-FMT carrier already has the capacitors the audio needs, so shorting all
four parts is safe.

!!! note "This step is optional, and it's hard to do"
    The K-FMT works without it; the audio just has much less bass. The four parts are tiny
    surface-mount parts packed close to the module's pins, and working on them takes a fine-tipped
    iron, flux, magnification and a steady hand. **If you aren't comfortable with fine surface-mount
    soldering, skip this step** and go straight to [step 2](#2-fit-the-module).

!!! tip "If you do want to short them"
    Short **all four**: **C3**, **R1**, **C4** and **R2**. In each spot, either replace the part with
    a **0 Ω resistor** (0603 or 0805 both fit) or bridge it with a **blob of solder**; both work, and
    you can mix them. Do all four even if you only meant to fix the capacitors: R1 and R2 sit right
    beside C3 and C4 and often come off while you work on them.

    They're the four parts next to the **RF** and **AL** pins, just inside the 5-pin row: C3 and C4
    are the larger tan capacitors (marked in yellow), and R1 and R2 are the black resistors printed
    `102` below each one.

    ![C3, R1, C4 and R2 on the module](../assets/boards/K-FMT-module-c3c4.webp){ .board loading=lazy width="420" }

    <small>Top to bottom: C3 (marked), R1, C4 (marked), R2. Short all four.</small>

    With R1 and R2 shorted the audio is slightly louder, by less than 2 dB. Adjust **TX Input Buffer
    Gain** if it distorts.

If you skip this step and the audio sounds thin, you can still do it later: take the module back
out, short the four parts and refit it.

### 2. Fit the module

The module has **5 pins on one side and 4 pins on the other**, and the carrier has a **5-pin socket**
and a **4-pin socket** to match. That pairing sets the orientation:

- **5-pin row** (`RF AL AR SDA SCL`) into the **5-pin socket**, on the same side as the Kulp Lights logo
- **4-pin row** (`GND RXD TXD VCC`) into the **4-pin socket**
- components on the module **facing up**, away from the carrier
- **RF** and **GND** toward the antenna end, **SCL** and **VCC** toward the USB-C end

![Module orientation on the carrier](../assets/diagrams/kfmt-module.svg){ width="560" }

If the module doesn't drop straight in, it's the wrong way round. Don't force it. Fit it with the
USB cable unplugged, and press it down evenly until both rows are fully seated.

### 3. Put it in the case

1. Take the nut and washer off the antenna connector.
2. Fit the **plain end cap** over the antenna connector, then put the washer and nut back on from the
   outside and tighten the nut with a wrench or pliers.
3. Slide the board into the case along the pair of grooves that lines the USB-C port and audio jack
   up with the holes in the **logo end cap**. Push it in until the plain cap meets the case.
4. Screw the plain cap on with four screws.
5. Fit the **logo end cap** over the USB-C port and audio jack, and screw it on with four screws.

### 4. Fit the antenna

Screw the telescopic antenna onto the F connector, stand it upright and pull it out to its full
length.

![Antenna fitted to the plain end cap](../assets/boards/K-FMT-antenna-photo.webp){ .board loading=lazy width="400" }

For more range, use an outdoor FM antenna mounted as high as you can, connected with 75 Ω TV coax
(RG-6) with F connectors. A dipole tuned for your frequency works well. Height and a good antenna
make more difference than transmit power.

### 5. Connect it

1. Plug the USB cable into the K-FMT and into a USB-A port on the FPP device.
2. Connect the FPP device's audio output to the K-FMT's audio jack with a 3.5 mm stereo cable.

## FPP setup

1. In FPP, go to **Content Setup → Plugins**, install **KulpLights K-FMT/QN8027**, and restart FPPD
   when asked.
2. Go to **Settings → Audio/Video** and select the audio device the K-FMT is
   plugged into (the built-in output, or your USB sound card).
3. Go to **Input/Output Setup → KulpLights K-FMT** and set it up:

| Setting | What to set |
|---|---|
| FM Frequency | A channel that's clear where you live. [radio-locator.com](https://radio-locator.com/cgi-bin/vacant) lists the vacant channels for your area. Default 87.9. |
| Preemphasis | **75 µs** in North America, **50 µs** in Europe, Australia and Japan. |
| Playlist Idle Behavior | What to do when no playlist is playing: **Leave Alone**, **Mute** (carrier stays on, silent) or **Disable Carrier** (off the air). |
| Transmit Power | **High** for full range, **Low** for a smaller area. |
| RDS | On to send the station name and song details. |
| Station Code, Station ID, Station Name, Station URL | The RDS text. Station ID can include the current song's `{Title}`, `{Artist}` and other details; press **F1** on the page for the full syntax. |
| Program Type | The RDS genre code radios show (North America / Europe tables). |

The audio settings (**Audio Input Impedance**, **TX Input Buffer Gain**, **TX Digital Gain**) are
hidden under FPP's *Advanced* settings level. The defaults suit most audio outputs.

### Status and audio level

The **Transmitter Status** panel on the same page shows whether the board is connected and on the
air:

| Field | What it means |
|---|---|
| Adapter | The USB bridge the plugin found. |
| Channel | The frequency it's transmitting on. |
| FSM | The transmitter's state. **Transmitting** is the normal state. |
| Carrier | Whether the carrier is on. |
| Audio peak | The loudest input level since the last clear, out of 15. |

To set the audio level, play a few of the loudest songs in your show and listen on a radio:

- If loud passages sound **distorted**, lower **TX Input Buffer Gain** one step.
- If the station sounds **quiet** next to other stations, raise it one step.

Go by what you hear, not by the **Audio peak** reading. It's a coarse 0–15 scale, and loud music
normally reaches **15** while the broadcast is still inside the FM limit and clean. Turning the gain
down just because it shows 15 only makes the station quieter. Older recordings are often mastered
several dB quieter than recent ones; that's in the songs, not the transmitter.

## Troubleshooting

| Problem | What to check |
|---|---|
| Audio is thin or tinny, with no bass, at any setting | C3, C4, R1 and R2 on the module aren't shorted. See the optional [step 1](#1-short-c3-c4-r1-and-r2-on-the-module-optional). |
| No audio at all, but the carrier is on (radio goes quiet) | The audio cable, and that FPP's audio output is set to the device the K-FMT is plugged into. |
| The plugin page says it's disconnected | The USB cable and port. Restart FPPD after plugging it in. |
| Distortion on loud passages | Lower **TX Input Buffer Gain** one step at a time until it sounds clean on a radio. (An **Audio peak** of 15 on its own isn't a problem.) |
| Hiss, or another station breaking through | Pick a clearer frequency. |
| Short range | Use the antenna at full length and upright, set Transmit Power to High, or move to an outdoor antenna mounted up high. |

## Board revisions

The revision is printed next to the logo on the carrier (`K-FMT v1.1`). The plugin reads it from the
board and adjusts the **Low** power level to match.

| Revision | Changes |
|---|---|
| **v1.0** | First kits, from August 2026. **Low** is about 18 dB below High. |
| **v1.1** | Current kits. New RF amplifier with output filtering for a cleaner signal. **Low** is about 10 dB below High. |

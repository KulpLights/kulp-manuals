# KRX receiver

A 4-string **differential receiver**. It takes one network cable from a controller's
[differential port](../hardware/differential.md) and turns it back into **four ordinary pixel
outputs**, powered from its own supply, so the strings can be hundreds of feet from the controller.

It adds a built-in **test mode** (a button that drives test patterns with no controller attached),
a **data LED** for each port, and **automatic port power**: the four ports are switched off when no
data has arrived for 10 seconds, and back on as soon as it does.

![KRX](../assets/boards/KRX-photo.webp){ .board loading=lazy }

This page describes revision **v1.0** (printed on the board as `KRX v1.0`).

!!! info "What the KRX is not"
    - **Not a smart receiver.** It can't be chained with other receivers on one cable, has no
      selector dial, and doesn't report back to the controller (no Falcon V5 status). Each KRX
      needs its own differential port.
    - **No pass-through.** Every pair is always terminated, so the KRX must be the **only**
      receiver on its cable.
    - **3-wire pixels only** (ground, data, +V). Pixels with a separate clock wire won't work.

## Specifications

| | KRX |
|---|---|
| Input | 1 RJ45, the standard 4-strings-per-jack [differential pinout](../hardware/differential.md#pinout), terminated (120 Ω per pair) |
| Pixel ports | 4 (PT1–PT4), 3-pin 3.5 mm pluggable, plugs included |
| Pixels | 3-wire (data only), any protocol the controller sends: the KRX passes the data through unchanged |
| Port protection | 5 A mini-blade fuse per port |
| Port power | all four ports switched together, automatically: on when data arrives, off 10 s after it stops |
| Power input | 1 screw terminal, **5–24 V DC**, powers the board and all four ports. **Not protected against a reversed supply.** |
| Maximum load | 20 A (4 × 5 A) |
| Cable length | 300 ft (90 m) or more with good Cat5e/Cat6 |
| Test mode | Test button, 7 patterns on all four ports, no controller needed |
| LEDs | power, Test, one data LED per port, one power LED per port |
| Works with | any controller that drives differential receivers, including every Kulp controller with differential ports |
| Size | 82.55 × 63.5 mm (3.25 × 2.50 in), 4 mounting holes, 3.2 mm |

## Board map

![KRX from above](../assets/boards/KRX-top.webp){ .board loading=lazy }

<small>Rendered from the board design, which is a later revision (`v1.0.1`) than the boards on
sale. The connectors, LEDs and labels are in the same places.</small>

### Power terminal

The power terminal is at the bottom left: **GND** on the left screw, **V+** on the right (printed
above it). It powers the KRX itself and all four pixel ports.

- The pixels run at the **supply voltage**: use a 5 V supply for 5 V pixels and a 12 V supply for 12 V
  pixels. **24 V is the maximum.**
- Use **12 AWG** wire, or 10 AWG for a long run or a heavily loaded board.
- The small **blue LED** at the left edge, next to `D1`, shows that the KRX has power.

!!! danger "Check polarity before you power up"
    The KRX v1.0 is **not protected against a reversed supply**. The board's own circuits are
    protected, but a supply wired backwards drives the input surge-protection diode, which is likely
    to burn out. It usually fails as a short, and the board then won't power up until it is
    repaired.

### Network cable input

The RJ45 jack at the top right takes the cable from the controller. Strings A–D on the cable (see
the [pinout](../hardware/differential.md#pinout)) come out on **PT1–PT4** in that order, so on a
cable from a controller port labelled `17-20`, PT1 is string 17 and PT4 is string 20.

There is no ground or power on the cable: the KRX takes only the data from it.

### Pixel ports

The four pixel ports are in a row across the bottom, **PT1** on the left to **PT4** on the right.
Each is **G D V** (ground, data, +V) from left to right. The letters are printed on the board under
each plug, so they're hidden once the plug is in. See
[Pixel outputs](../hardware/pixel-outputs.md) for wiring a pigtail.

Each port has a **5 A mini-blade fuse** below it (F1–F4) and a **port power LED** above it
(`D8`–`D11`, next to the `PTn` label). The port LED is lit when that port has power, which means
port power is on and the fuse is good. Spare fuses are standard 5 A automotive mini-blade fuses.

### Data LEDs

The four LEDs marked **Data Leds** at the top (`D3`–`D6`) are ports 1–4, left to right. Each lights
while data is arriving for that port, and goes out about half a second after the data stops. A port
whose cable pair is broken, or that isn't connected at all, stays dark.

When the KRX powers up, the data LEDs light one at a time from left to right and then the Test LED,
which shows that all five work.

### Automatic port power

The KRX switches power to all four ports together:

- **On** as soon as data arrives on any port. The data outputs start at the beginning of a frame,
  so the pixels never show one garbled frame as the power comes on.
- **Off** 10 seconds after the data stops on every port. Pixels draw power even when they're dark,
  so this saves that idle draw and leaves the strings unpowered when the show isn't running.

This needs a controller that **stops sending data** when the show isn't running. FPP does that by
default. A controller that keeps sending (for example, one set to always output) keeps the ports
powered all the time, which does no harm.

## Test mode

The **Test** button, at the top left, makes the KRX drive test patterns on all four ports by
itself, without a controller. Use it to check a string and its wiring at the prop, or to tell a
cable problem from a configuration problem.

Press **Test** once to start. The **Test LED** beside the button lights, and port power comes on if
it was off. Each press then moves to the next pattern, and the data LEDs show which one is running:

| Press | Pattern | Data LEDs |
|---|---|---|
| 1 | Channel 1 (red on most pixels) fading up and down | port 1 |
| 2 | Channel 2 (green on most pixels) fading up and down | port 2 |
| 3 | Channel 3 (blue on most pixels) fading up and down | port 3 |
| 4 | White, fading up and down | port 4 |
| 5 | Rainbow: each pixel steps through red, green, blue and white, with the colours drifting along the string | all four, steady |
| 6 | Three-colour chase | one, walking along |
| 7 | **Port number:** each port lights its first pixels white, one pixel on PT1, two on PT2, three on PT3, four on PT4 | all four, blinking |
| 8 | Back to normal: the strings go dark and the KRX follows the cable again | — |

- The patterns are sent to 1024 pixels on every port, at **low brightness** to keep the current
  down.
- The colour order of the first three patterns depends on the pixels: channel 1 is red on the usual
  RGB strings, but green on GRB strips.
- Use the **port number** pattern to find a pigtail on the wrong port: each string should show as
  many lit pixels as its port number.
- The fading patterns show that the data is live. Pixels that are frozen on one colour aren't
  getting data.
- If test mode turned port power on, it goes off again 3 seconds after you leave test mode, unless
  data is arriving from the controller by then.
- While test mode is on, the KRX ignores the cable.

!!! warning "Long 5 V strings in test mode"
    Even at low brightness, the white and rainbow patterns draw about 9 mA per 5 V pixel, so a
    port reaches its 5 A fuse at roughly **500 pixels**. The single-colour patterns (presses 1–3)
    draw about half as much. Test longer 5 V strings with those, or from the controller.

## Controller setup

The KRX needs no setup of its own. On the controller:

1. Connect the KRX to a differential port with a straight-through Cat5e or Cat6 cable. See
   [Cabling tips](../hardware/differential.md#cabling-tips).
2. Set up the port's four strings as usual. On a Kulp controller, they're the group of four rows
   for that differential port in FPP's **Pixel Strings** table. See
   [Configuring outputs](../software/outputs.md).
3. **Don't set up any smart receivers on that port**: the KRX is a plain ("dumb") receiver. With no
   smart-receiver protocol, the port's full pixel budget is available, up to 800 pixels per string at
   40 fps on a PocketBeagle 2 controller. See
   [Pixel budget](../hardware/differential.md#pixel-budget-with-smart-receivers).

## Troubleshooting

| Problem | What to check |
|---|---|
| Blue power LED off | Check the supply and its polarity at the power terminal (GND left, V+ right). |
| A data LED stays dark while the show is running | That pair of the cable isn't getting data. Check the crimps, and that the controller port is configured with pixels on that string. Swap the cable to rule it out. |
| Data LED on, but the string is dark | Check that port's power LED: off means the **fuse** has blown. Then check the pigtail wiring (G D V) and the pixel type (3-wire only). |
| Every port's power LED is off | No data is arriving, so port power is off. Check the data LEDs, then the cable and the controller. Press **Test** to check the strings without a controller. |
| Wrong colours | The pixel colour order is set on the controller, not on the KRX. Fix it in FPP's string settings. |
| A string lights the wrong prop | The pigtails are on the wrong ports. Use the test mode **port number** pattern to find which is which. |
| The ports never switch off | The controller is still sending data. That's normal for a controller set to always output. |

## Dimensions & mounting

- **82.55 × 63.5 mm** (3.25 × 2.50 in).
- 4 mounting holes, 3.2 mm, for **M3** (or #4) screws. The hole centres are **76.2 × 57.15 mm**
  (3.00 × 2.25 in) apart, 3.2 mm in from each edge.
- Use standoffs at least 6 mm (¼ in) tall, so nothing on the underside touches the enclosure.
- [Mounting template (PDF)](https://kulplights.com/wp-content/uploads/2026/12/KRX-mounting.pdf):
  the board outline and holes at full size, with the hole spacing. Print it at 100 % ("Actual size")
  and check the 50 mm line before you drill.
- Leave room above the fuses and the Test button, and keep the data LEDs where you can see them
  through the enclosure if you can.

# Cellular 2500: custom circuit boards

The custom board version of the [protoboard design](../carrier/README.md). Build one or the other: they do the same job and
use the same LilyGO board, battery, hook contact and phone wiring. That README covers the parts they share, including how to
borrow the hook contact, so read it too.

![Main board](pictures/main-board-3d.jpg)

**This phone cannot reach 911** unless the server's calling provider supports it, and it is dead when the battery, the LTE
signal or the server is down. Keep another phone for emergencies.

Nothing here has been built, ordered or simulated, and there is no firmware.

| Board | Size | What is on it |
|---|---|---|
| [main-board](main-board) | 80 x 48 mm, 4 layers | 5 V supply, Ag1171, surge protection, codec, connectors |
| [led-bar](led-bar) (optional) | 50 x 14 mm, 2 layers | Ten red LEDs and their driver, for behind the keypad face plate |

Each folder has the KiCad 10 project, a schematic PDF, an assembly drawing PDF and a `jlcpcb` folder with the order files.

## What differs from the protoboard version

| | Protoboard | Custom board |
|---|---|---|
| 5 V supply | Two booster modules | One booster, about 4.96 V, for the phone line and sound |
| Sound | PCM5102 and PCM1808 modules | ES8311 codec and TLV9062 amplifiers, the same circuit as slic-wart |
| Sound clocks | Made by the PCM1808 module | Made by the ESP32 |
| IO40 | `SOUND_EN` | `I2S_MCLK`, the codec's main clock |
| Cell put in backward | A diode blows the fuse | A transistor (Q201) keeps this board off |
| ESP32 crashes while ringing | Its reset ends the ring | A timer on the board also ends it, after about 3 to 7 s |
| LED bar | MCP23017 at 0x20 | LP5012 at 0x14 |

All other ESP32 pins are the same.

## Connectors on the main board

The three cables to the LilyGO run straight, with no crossings. Keep them under 15 cm. Pin names are printed beside each
connector.

| | Goes to | Pins, starting at pin 1 |
|---|---|---|
| J101 | LilyGO R4 to R16 | GND, SCL (IO2), SDA (IO3), **no wire**, MCLK (IO40), BCLK (IO39), LRCK (IO38), HOOK (IO15), sound to the codec (IO16), sound from the codec (IO37), 5V_EN (IO21), GND, VBUS |
| J102 | LilyGO L1 to L7 | 3V3, GND, **no wire**, SLIC_FR (IO47), SLIC_SHK (IO14), VBUS_SNS (IO9), SLIC_RM (IO36) |
| J201 | LilyGO BAT and GND | BAT, GND. Use 22 AWG wire or thicker |
| J301 | The phone's two line terminals | TIP (green), RING (red). **Up to 72 V while ringing** |
| J103 | The borrowed hook contact | Either way around |
| J104 | LED bar | A standard Qwiic cable |

- **Solder a 2 A fuse into the BAT wire at the LilyGO end** (Littelfuse 0251002). It protects the wire as well as the board.
- **Leave out the wires marked "no wire".** Those LilyGO pins (R7 and L3) are tied to a supply that is off.
- **The LilyGO's pin rows look mirrored from its cell holder side.** Go by its printed pin names, and check BAT, GND and VBUS
  with a meter before plugging anything in.

## Ordering

Upload the three files in a board's `jlcpcb` folder together: the zip, `bom.csv` and `positions.csv`.

- **Main board:** 4 layers, 1.6 mm, assembly on the top side. JLCPCB fits 71 parts. Choose plugged vias: U401
  has four in its center pad.
- **LED bar:** 2 layers, 1.6 mm, assembly on the top side. JLCPCB fits all 16 parts.
- **Solder by hand:** U303 (the Ag1171), J101, J102, J103, J201 and J301.
- Every part was matched pin by pin against JLCPCB's own part drawings to set its direction. Still look at the preview before
  paying, above all at the diodes, LEDs and chips. If the Fabrication Toolkit plugin remakes the files, check them again, because
  its built-in corrections differ.
- After any change to a board, refill the copper areas and remake all three files.

The plugs, cables and other loose parts are in the purchasing app under "Cellular 2500", version "Custom PCB".

## Mounting

- Main board: four 3.2 mm holes for M3 screws, 4 mm in from each corner. The Ag1171 is the tallest part, 12 mm above the board.
  Leave 3 mm under the board, and keep metal away from the pins below J301 and U303.
- LED bar: two 2.2 mm holes for M2 screws, 2.6 mm in from the ends and 3 mm down from the connector edge. The LEDs are 4 mm
  apart, 36 mm from first to last. The connector stands about 3 mm tall on the same side as the LEDs.
- **The number card window hasn't been measured.** Check it against the LED bar before ordering that board.

## Firmware notes

The [protoboard notes](../carrier/README.md#firmware-notes) apply, except these:

- Run the I2S port as master: 48 kHz, main clock 12.288 MHz on IO40.
- Set `5V_EN` high, wait for the supply to settle, then set up the codec over I2C (address 0x18). The codec's analog side has no
  power while `5V_EN` is low, so set it up again each time.
- One program can serve both versions: if an ES8311 answers at 0x18, this is the custom board.
- The LEDs are on the driver's OUT0 to OUT9, left to right (D601 to D610). OUT10 and OUT11 are unused.
- The ring timer is a last resort. Keep the hardware watchdog and the 2 second limit on each ring burst.

## Checks done

- KiCad's electrical and board rule checks report nothing, and both boards match their schematics.
- The phone line copper is at least 0.6 mm from everything else on the outside layers and 0.3 mm on the inside ones. This was
  measured separately from KiCad's own check.

**Not checked:** heat, sound quality, booster noise, and how the Ag1171 behaves with a stock 2500. Before connecting a phone,
power the board from a current-limited supply and measure the test pads: BATT, 5V and 3V3A.

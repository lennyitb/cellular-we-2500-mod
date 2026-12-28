# Cellular 2500: custom circuit boards

The custom board version of the [protoboard design](../carrier/README.md). Build one or the other: they do the same job and
use the same LilyGO board, battery, hook contact and phone wiring. That README covers the parts they share, including how to
borrow the hook contact, so read it too.

![Main board](pictures/main-board-3d.jpg)

**This phone cannot reach 911** unless the server's calling provider supports it, and it is dead when the battery, the LTE
signal or the server is down. Keep another phone for emergencies.

Nothing here has been built, ordered or simulated, and there is no firmware.

**Before ordering the main board, do the [camera socket check](#check-the-camera-socket-first).** The board depends on it.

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
| Connection to the LilyGO | Wires on its header pins | One flat cable to its camera socket, plus a battery cable |
| 3.3 V for the logic | From the LilyGO | Made on the board from the battery, always on (U203) |
| Cell put in backward | A diode blows the fuse | A transistor (Q201) keeps this board off |
| ESP32 crashes while ringing | Its reset ends the ring | A timer on the board also ends it, after about 3 to 7 s |
| LED bar | MCP23017 at 0x20 | LP5012 at 0x14 |

These ESP32 pins moved, because the header's I2C pins are not on the camera socket:

| Signal | Protoboard | Custom board |
|---|---|---|
| SDA, SCL | IO3, IO2 | IO40, IO38 |
| I2S_LRCK | IO38 | IO1 |
| I2S_MCLK | none | IO41 |
| SOUND_EN | IO40 | none |

All the others are the same.

## Connectors on the main board

| | Goes to | Notes |
|---|---|---|
| J101 | LilyGO camera socket | One 24-pin, 0.5 mm pitch flat cable, under 15 cm. Carries every signal. Lift the latch, slide the cable in, close the latch |
| J201 | LilyGO header pins | JST XH, 3 pins: 1 BAT (printed VBAT), 2 GND, 3 VBUS. Use 22 AWG wire or thicker for BAT and GND |
| J301 | The phone's two line terminals | TIP (green), RING (red). **Up to 72 V while ringing** |
| J103 | The borrowed hook contact | Either way around |
| J104 | LED bar | A standard Qwiic cable |

- **Solder a 2 A fuse into the BAT wire at the LilyGO end** (Littelfuse 0251002). It protects the wire as well as the board.
- **The VBUS wire is optional and can be thin.** It only tells the ESP32 that the charger is plugged in. The flat cable is too
  thin for the current the bell takes, so the battery needs its own wires.
- **The camera can't be used**, because its socket is taken.
- **The LilyGO's pin rows look mirrored from its cell holder side.** Go by its printed pin names, and check BAT, GND and VBUS
  with a meter before plugging anything in.

### J101 pin by pin

The two sockets face each other, so the numbers run backward: pin 1 here meets pin 24 on the LilyGO.

| J101 | LilyGO | ESP32 | Signal | | J101 | LilyGO | ESP32 | Signal |
|---|---|---|---|---|---|---|---|---|
| 1 | 24 | GND | GND | | 11 | 14 | IO39 | I2S_BCLK |
| 3 | 22 | IO47 | SLIC_FR | | 12 | 13 | IO21 | 5V_EN |
| 4 | 21 | IO15 | HOOK | | 13 | 12 | IO40 | SDA |
| 5 | 20 | IO16 | I2S_TO_CODEC | | 16 | 9 | IO14 | SLIC_SHK |
| 7 | 18 | IO36 | SLIC_RM | | 18 | 7 | IO9 | VBUS_SNS |
| 8 | 17 | IO37 | I2S_FROM_CODEC | | 20 | 5 | IO41 | I2S_MCLK |
| 9 | 16 | IO38 | SCL | | 22 | 3 | IO1 | I2S_LRCK |
| 10 | 15 | GND | GND | | 23 | 2 | GND | GND |

The rest are the camera's own supplies and control pins. They stay unconnected.

## Check the camera socket first

LilyGO's files don't mark pin 1 on the socket. This board assumes pin 1 is at the end nearest the VBUS and GND header pins.
Check it with no power, no USB and no cell:

1. Set a meter to beep on continuity and hold one lead on a GND header pin.
2. Touch the other lead to the socket's solder legs, counting from the end nearest the VBUS and GND header pins.
3. **Legs 2, 15 and 24 beep: the board is right.** Legs 1, 10 and 23 beep instead: don't order, the board has to be changed.
4. Look inside the socket for the side its metal contacts are on. J101's contacts are on the bottom, against the board.
   - LilyGO's also on the bottom: buy a cable with its bare contacts on the **same side** at both ends (often called type A).
   - LilyGO's on the top: buy one with them on **opposite sides** (often called type D).

## Ordering

Upload the three files in a board's `jlcpcb` folder together: the zip, `bom.csv` and `positions.csv`.

- **Main board:** 4 layers, 1.6 mm, assembly on the top side. JLCPCB fits 75 parts. Choose plugged vias: U401
  has four in its center pad.
- **LED bar:** 2 layers, 1.6 mm, assembly on the top side. JLCPCB fits all 16 parts.
- **Solder by hand:** U303 (the Ag1171), J103, J201 and J301.
- Every part was matched pin by pin against JLCPCB's own part drawings to set its direction. Still look at the preview before
  paying, above all at the diodes, LEDs, chips
  and J101, whose legs must sit on its pads: JLCPCB measures that part from a different point, which `positions.csv` corrects for. If the Fabrication Toolkit plugin remakes the files, check them again, because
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

- Run the I2S port as master: 48 kHz, main clock 12.288 MHz on IO41, LRCK on IO1.
- I2C is on IO40 (SDA) and IO38 (SCL). Leave the LilyGO's camera supplies off.
- Set `5V_EN` high, wait for the supply to settle, then set up the codec over I2C (address 0x18). The codec's analog side has no
  power while `5V_EN` is low, so set it up again each time.
- Choose the board version when building the firmware. The pins differ, so a program can't safely probe for it.
- The LEDs are on the driver's OUT0 to OUT9, left to right (D601 to D610). OUT10 and OUT11 are unused.
- The ring timer is a last resort. Keep the hardware watchdog and the 2 second limit on each ring burst.

## Checks done

- KiCad's electrical and board rule checks report nothing, and both boards match their schematics.
- The phone line copper is at least 0.6 mm from everything else on the outside layers and 0.3 mm on the inside ones. This was
  measured separately from KiCad's own check.

**Not checked:** heat, sound quality, booster noise, and how the Ag1171 behaves with a stock 2500. Before connecting a phone,
power the board from a current-limited supply and measure the test pads: BATT, 5V and 3V3A.

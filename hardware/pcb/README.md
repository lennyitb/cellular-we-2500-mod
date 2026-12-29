# Cellular 2500: custom circuit boards

The custom board version of the [protoboard design](../carrier/README.md). Build one or the other: they do the same job and
use the same LilyGO board, battery, hook contact and phone wiring. That README covers the parts they share, including how to
borrow the hook contact, so read it too.

The LilyGO plugs straight into the main board with its battery side up. No cables run between them.

![The LilyGO on the main board, with the LilyGO and its holder drawn as plain blocks](pictures/stack.jpg)
![Main board](pictures/main-board-3d.jpg)

**This phone cannot reach 911** unless the server's calling provider supports it, and it is dead when the battery, the LTE
signal or the server is down. Keep another phone for emergencies.

Nothing here has been built, ordered or simulated, and there is no firmware.

| Board | Size | What is on it |
|---|---|---|
| [main-board](main-board) | 111 x 48 mm, 2 layers | Sockets for the LilyGO, 5 V supply, Ag1171, surge protection, codec, connectors |
| [signal-bar](signal-bar) | 17.8 x 11.6 mm, 2 layers | A five-segment LED bar that you press to see the signal strength |

Each folder has the KiCad 10 project, a schematic PDF, an assembly drawing PDF and a `jlcpcb` folder with the order files.

## What differs from the protoboard version

| | Protoboard | Custom board |
|---|---|---|
| 5 V supply | Two booster modules | One booster, about 4.96 V, for the phone line and sound |
| Sound | PCM5102 and PCM1808 modules | ES8311 codec and TLV9062 amplifiers, the same circuit as slic-wart |
| Sound clocks | Made by the PCM1808 module | Made by the ESP32 |
| Connection to the LilyGO | Wires on its header pins | Its header pins plug into two 16-pin sockets |
| 2 A fuse | In the battery wire | On the board (F201) |
| Cell put in backward | A diode blows the fuse | A transistor (Q201) keeps this board off |
| ESP32 crashes while ringing | Its reset ends the ring | A timer on the board also ends it, after about 3 to 7 s |
| Lights | Ten-segment bar, MCP23017 at 0x20 | Five segments and a button, straight from ESP32 pins |

Most ESP32 pins differ too. Here they follow the order of the parts on the board, so almost every track stays on the top side:

| Signal | Protoboard | Custom board | | Signal | Protoboard | Custom board |
|---|---|---|---|---|---|---|
| SDA | IO3 | IO2 | | HOOK | IO15 | IO11 |
| SCL | IO2 | IO3 | | SLIC_SHK | IO14 | IO12 |
| I2S_MCLK | none | IO41 | | SLIC_FR | IO47 | IO13 |
| I2S_BCLK | IO39 | IO40 | | SLIC_RM | IO36 | IO37 |
| I2S_FROM_CODEC | IO37 | IO39 | | 5V_EN | IO21 | IO16 |
| I2S_LRCK | IO38 | IO38 | | VBUS_SNS | IO9 | IO21 |
| I2S_TO_CODEC | IO16 | IO15 | | BAR_BTN | none | IO14 |
| SOUND_EN | IO40 | none | | BAR_1 to BAR_5 | none | IO1, IO47, IO9, IO36, IO35 |

**Leave the LilyGO's SD card slot and camera socket empty.** This board uses their pins.

## Plugging in the LilyGO

1. Solder two 16-pin, 0.1 inch pin headers to the LilyGO with **the long pins on its ESP32 side**, the side away from the battery
   holder. **Pins on the battery side would swap the two rows** and put the battery on the wrong pin.
2. Screw four 11 mm M2.5 standoffs to the main board. The usual 8.5 mm tall socket plus the 2.5 mm plastic of the header makes
   11 mm.
3. Turn the LilyGO battery side up, with its ESP32 end over the end marked ESP32 END and its USB-C sockets over the edge marked
   USB-C SIDE. Press it into the sockets, then screw it to the standoffs.

Check before the first power-up, with no cell in the holder: the pin printed BAT on the LilyGO must beep to the F201 end nearest J102,
and not to ground.

From the bottom of the main board to the top of the cell is about 36 mm, plus 3 mm to leave free underneath.

## Connectors on the main board

| | Goes to | Notes |
|---|---|---|
| J101, J102 | LilyGO pin rows R and L | 1 x 16 sockets, 2.54 mm pitch, 8.5 mm tall |
| J301 | The phone's two line terminals | TIP (green), RING (red). **Up to 72 V while ringing** |
| J103 | The borrowed hook contact | Either way around |
| J104 | Signal bar | JST SH, 7 pins, 1.0 mm pitch |

### Signal bar cable

Seven wires, JST SH plugs on both ends, **wired 1 to 1**. Many ready-made cables are crossed over, so check pin 1 to pin 1
with a meter.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Signal | GND | BAR_5 | BAR_4 | BAR_3 | BAR_BTN | BAR_2 | BAR_1 |
| ESP32 | | IO35 | IO36 | IO9 | IO14 | IO47 | IO1 |

## Signal bar

![Signal bar, front](pictures/signal-bar-front.jpg)
![Signal bar, button side](pictures/signal-bar-back.jpg)

The whole little board is the button. The LED bar shows through the face plate, and a small push button sits on the back.
Hold the board loosely in a guide with a fixed post behind the button. Pressing the bar pushes the button against the post, with
about a quarter of a millimeter of travel.

- **The bar isn't picked yet**: five segments, 10 pins, about 10 x 12.6 mm body, pin rows 7.62 mm apart. Kingbright's DC-05 family is that size. The board assumes pins 1 to 5 are the
  positive leads and 10 to 6 the negative ones. Check yours with a meter's diode setting before soldering. If it is the other way
  around, fit it turned by 180 degrees; the segments then count the other way, which firmware can fix.
- Solder the LED bar last and trim its leads flush. The button is only 1.5 mm tall. The cable connector beside it is about 4.3 mm tall,
  so the post has to reach past it.

## Layout

![Top copper](pictures/main-board-copper-top.png)
![Bottom copper](pictures/main-board-copper-bottom.png)

The top carries the parts, nearly all the tracks and the 5 V supply. The bottom is one ground area, broken only by the TIP track, the two
sound tracks to the Ag1171 and a few short jumps. Bends are arcs.

## Ordering

Upload the three files in a board's `jlcpcb` folder together: the zip, `bom.csv` and `positions.csv`.

- **Main board:** 2 layers, 1.6 mm, assembly on the top side. JLCPCB fits 77 parts, all allowed in its cheaper
  Economic assembly. Plugged vias are optional, for the four in U401's center pad; they cost about $17 more.
- **Signal bar:** 2 layers, 1.6 mm, assembly on the top side, which is the button side. JLCPCB fits the button and the connector.
- **Solder by hand:** J101, J102, J103, J301, C206 and U303 (the Ag1171) on the main board, and the LED bar. C206 goes with its
  + lead at the + mark, toward the LilyGO. It is up to 12.5 mm tall and stands beside the LilyGO, not under it.
- Every part was matched pin by pin against JLCPCB's own part drawings to set its direction. Still look at the preview before
  paying, above all at the diodes and chips. If the Fabrication Toolkit plugin remakes the files, check them again, because
  its built-in corrections differ.
- After any change to a board, refill the copper areas and remake all three files.

The sockets, standoffs, cable and other loose parts are in the purchasing app under "Cellular 2500", version "Custom PCB".

## Mounting

- Main board: two 3.2 mm holes for M3 screws, 4 mm in from the sides and 3.5 mm down from the Ag1171 edge. The one by C206
  needs a screw head no wider than 5.7 mm, and no washer. The four 2.7 mm holes are for the LilyGO's
  standoffs; screws from below can hold the other edge through them.
- Leave 3 mm under the board, and keep metal away from the pins below J301 and U303.
- **The phone's network block takes the space this stack was drawn for**, so the stack has to hang above it. How is still open.
- The LilyGO's Wi-Fi antenna is at the ESP32 END. The main board has no copper under it. Keep steel, such as the ringer, away from that end.
- The LilyGO's USB-C sockets face out over the long edge, about 9 mm above the main board.

## Firmware notes

The [protoboard notes](../carrier/README.md#firmware-notes) apply, except these:

- Run the I2S port as master: 48 kHz, main clock 12.288 MHz on IO41, LRCK on IO38.
- Set `5V_EN` high, wait for the supply to settle, then set up the codec over I2C (address 0x18). The codec's analog side has no
  power while `5V_EN` is low, so set it up again each time.
- Set the board version when building the firmware, because most pins differ from the protoboard.
- VBUS_SNS is about 3.2 V while USB is plugged in. Read it as an ordinary on/off input.
- A high pin lights its segment. BAR_1 is the segment farthest from the cable connector.
- BAR_BTN reads low while the bar is pressed. IO14 can wake the ESP32 from deep sleep, and so can HOOK on IO11. Read the signal strength from the modem, light the
  bar for a few seconds, then turn it off.
- The ring timer is a last resort. Keep the hardware watchdog and the 2 second limit on each ring burst.

## Checks done

- KiCad's electrical and board rule checks report nothing, and both boards match their schematics.
- The phone line copper is at least 0.6 mm from everything else on both sides. This was
  measured separately from KiCad's own check.

**Not checked:** heat, sound quality, booster noise, and how the Ag1171 behaves with a stock 2500. Before connecting a phone,
power the board from a current-limited supply and measure the test pads: BATT, 5V and 3V3A.
All four pads, with GND, sit along the top edge, clear of the LilyGO, so you can reach them with it plugged in.

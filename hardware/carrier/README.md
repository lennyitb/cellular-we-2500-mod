# Main board, rear USB-C and LED bar: schematic

A KiCad 10 schematic for turning a stock Western Electric 2500 into a cell phone. Open `cellular-2500.kicad_pro`, or read
[cellular-2500-schematic.pdf](cellular-2500-schematic.pdf). It is a draft: no board layout, no firmware, nothing built.

| Sheet | What is on it |
|---|---|
| 1. Overview | How the parts connect |
| 2. LilyGO board | Pin use on the T-SIM7670G S3 Standard (H802), battery temperature, optional handset switch |
| 3. Battery and 5 V | Two 18650 cells in parallel, fuses, temperature sensor, protection, 5 V booster |
| 4. Phone line | Silvertel Ag1171, level shifting, surge protection |
| 5. Sound | ES8311 codec and amplifiers, the circuit used on slic-wart |
| 6. Rear USB-C | A small board in place of the RJ11, its cable, and the charging cutoff |
| 7. LED bar | Optional: ten LEDs on two bus wires, for the keypad face plate |

The three circuit boards share one schematic. The small boards have their own grounds (`GND1`, `GND2`), joined to `GND`
only through their cables.

## ESP32 pins

| Signal | Pin | Direction | Notes |
|---|---|---|---|
| `5V_EN` | IO21 | out | High turns on the Ag1171 and the codec's analog supply |
| `SLIC_FR` | IO47 | out | High normally. Toggle at 20 Hz to ring |
| `SLIC_RM` | IO36 | out | High only while ringing, at most a third of the time |
| `SLIC_SLEEP` | IO43 | out | High sleeps the Ag1171 (7 mA) without turning off 5 V. Chatters while the ESP32 starts, when 5 V is off anyway |
| `SLIC_SHK` | IO14 | in | High when the handset is lifted |
| `HOOK` | IO15 | in | Optional spare switch contact. Can wake the ESP32 from deep sleep |
| `BATT_TEMP` | IO9 | analog in | 1.65 V at 25 °C, about 1.1 V at 45 °C, about 2.4 V at 0 °C |
| `CHG_OFF` | IO35 | out | High cuts USB power to the LilyGO board, which stops charging |
| `VBUS_SNS` | IO44 | in | High when USB is plugged in, even while charging is cut off |
| `I2S_MCLK`, `I2S_BCLK`, `I2S_LRCK` | IO40, IO39, IO38 | out | Codec clocks |
| `I2S_TO_CODEC`, `I2S_FROM_CODEC` | IO16, IO37 | out, in | Codec data |
| `SDA`, `SCL` | IO3, IO2 | bus | ES8311 at 0x18, LP5012 at 0x14 |

The LilyGO board itself uses IO4 to IO7 and IO46 for the cell radio, IO42 for its power-save mode and IO8 to measure the
battery.

## Firmware notes

- After turning on `5V_EN`, ignore `SLIC_SHK` for 50 ms. Ignore changes shorter than 10 ms at any time.
- When the handset is lifted during a ring, set `SLIC_FR` high, wait more than 10 ms, then set `SLIC_RM` low, all within
  500 ms.
- Read `BATT_TEMP` at least once a minute while USB is plugged in, waking up if needed. Set `CHG_OFF` high below 0 °C, above
  45 °C, or when the reading is near 0 V or 3.3 V, which means a broken sensor wire. Allow charging again once the cells are
  back between 5 and 40 °C. Hold the pin through sleep.
- Above 60 °C, also turn off `5V_EN` and go to deep sleep.
- Shut down at about 3.2 V. The protection chip only acts at about 2.4 V, as a last resort.

## Things to know before layout

- **LilyGO's cell holder stays empty.** Its protection only covers a cell in its own holder. A cell on the `BAT` pin
  bypasses it, so this design has its own.
- **The charging cutoff depends on firmware.** It passes power whenever the ESP32 is off, resetting or crashed, so that an
  empty battery can still charge. The fuses and protection chip work without firmware, but neither one senses temperature.
- **The cutoff only covers the rear socket.** A charger plugged straight into the LilyGO board bypasses it.
- **The holder fuses and temperature sensor are in the wiring**, not on a board. They are on sheet 3 but not in the netlist.
- **The holder is on the back of the LilyGO board**, so it is in the way if that board sits flat on ours. Either remove the
  holder or stand the board on tall headers.
- **The LilyGO footprint** comes from LilyGO's dimension drawing (33.1 x 110.6 mm outline, rows 30.45 mm apart). The position
  of the first pin in each row is inferred from the drawing and a product photo. Check it against a real board.
- **LilyGO's schematic is titled T-A7670X-S3-Standard.** LilyGO's page for the T-SIM7670G Standard links to it, and the photo
  of that board shows the same name on the circuit board.
- **Charging is slow**, roughly 15 hours for two empty cells, because LilyGO's charger is set to 0.5 A.

## Not tested

The Ag1171 with a stock 2500, waking it repeatedly to check the handset, the charging cutoff, and the standby current of the LilyGO board.
LilyGO publishes no sleep current for this version.

Parts with a specific part number are listed in the purchasing app under "Cellular 2500". Ordinary resistors and capacitors
carry their LCSC numbers in the schematic.

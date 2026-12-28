# Cellular 2500: schematic

A KiCad 10 schematic for turning a stock Western Electric 2500 into a cell phone. Open `cellular-2500.kicad_pro`, or read
[cellular-2500-schematic.pdf](cellular-2500-schematic.pdf). It is a draft: no firmware, nothing built or simulated.

It is meant to be built by hand on protoboard. Every part is a ready-made module or has wire leads.

| Sheet | What is on it |
|---|---|
| 1. Overview | How the parts connect |
| 2. LilyGO board | Pin use on the T-SIM7670G S3 Standard (H802), battery, rear USB-C, spare hook switch contact |
| 3. Two 5 V supplies | Two Adafruit 4654 booster modules: one for the phone line, one for the sound modules |
| 4. Phone line | Silvertel Ag1171, level shifting, surge protection |
| 5. Sound | PCM5102 module toward the phone, PCM1808 module from the phone |
| 6. LED bar | Optional: a ten-segment bar on its own small protoboard, for the keypad face plate |

## How it is put together

- **The LilyGO board stands by itself**, lying upside down with the cell on top and its sockets toward the phone's base.
  Otherwise the cell holder hits the keypad. Bring the header pins, or bare wires, out on the cell holder side, and run a
  short cable, 10 to 15 cm, to the protoboard. Use thicker wire for `BAT` and `GND`: ringing takes about 1 A.
- **The pin rows look mirrored from the cell holder side.** The schematic shows the component side. With the ESP32 antenna at
  the top, row L (header J1) is on the left from the component side but on the right from the cell holder side. Go by the
  printed pin names, and check `BAT`, `GND` and `VBUS` with a meter before connecting anything.
- **One 18650 goes in the LilyGO's own holder.** The LilyGO charges it at up to 0.5 A and protects it.
- **Rear USB-C** is a ready-made USB-C panel extension cable from the old RJ11 hole to the socket marked ESP-USB. It must carry
  data as well as power. It charges the phone and programs the ESP32.
- **The protoboard** holds sheets 3 to 5. Keep `TIP` and `RING` apart from everything else: they reach 72 V while ringing.

## ESP32 pins

| Signal | Pin | Direction | Notes |
|---|---|---|---|
| `5V_EN` | IO21 | out | High turns on the Ag1171 |
| `SOUND_EN` | IO40 | out | High turns on both sound modules |
| `SLIC_FR` | IO47 | out | High normally. Toggle at 20 Hz to ring |
| `SLIC_RM` | IO36 | out | High only while ringing, at most a third of the time |
| `SLIC_SHK` | IO14 | in | High when the handset is lifted. Only valid while `5V_EN` is high |
| `HOOK` | IO15 | in | Spare switch contact. Can wake the ESP32 from deep sleep |
| `VBUS_SNS` | IO9 | analog in | Half the USB voltage |
| `I2S_BCLK`, `I2S_LRCK` | IO39, IO38 | in | Sound clocks, made by the PCM1808 module |
| `I2S_TO_DAC`, `I2S_FROM_ADC` | IO16, IO37 | out, in | Sound data |
| `SDA`, `SCL` | IO3, IO2 | bus | LED bar, MCP23017 at 0x20, through the LilyGO's Qwiic socket |

The LilyGO board itself uses IO4 to IO7 and IO46 for the cell radio, IO42 for its power-save mode and IO8 to measure the
battery.

## Noticing that the handset was lifted

- **In a call or while ringing**, the Ag1171 is on and `SLIC_SHK` shows it. A drop of about a second means the caller hung up.
- **While idle**, the Ag1171 is off to save the battery. The spare contact on `HOOK` wakes the ESP32, which then turns the
  Ag1171 on.
- **Without a spare contact**, wake about once a second, set `5V_EN` high, wait 50 ms, read `SLIC_SHK`, and turn it off again.
  This is estimated to average about 9 mA, or 200 mAh a day, before the ESP32's own use. Most of it is the Ag1171 and
  refilling its capacitors.

## Firmware notes

- Ignore `SLIC_SHK` for 50 ms after turning on `5V_EN`, and ignore changes shorter than 10 ms at any time.
- When the handset is lifted during a ring, set `SLIC_FR` high, wait more than 10 ms, then set `SLIC_RM` low, all within
  500 ms.
- Run the I2S port as a slave. The PCM1808 module's crystal is the clock for everything, so set `SOUND_EN` high first.
- While a booster is off, hold the output pins going to that part low.
- Shut down at about 3.2 V. The LilyGO's protection only acts at about 2.4 V, as a last resort.

## Check before building

- **PCM1808 modules differ between sellers.** Set the solder bridges to master mode, 48 kHz, I2S format. Some ship set to
  96 kHz. Pin labels vary too.
- **Both boosters put out 5.2 V**, not 5.0 V. That is within the limits of everything they feed.
- **Nothing senses the battery's temperature.** The LilyGO's charger has an input for a sensor, but LilyGO tied it off.
- **LilyGO's schematic is titled T-A7670X-S3-Standard.** LilyGO's page for the T-SIM7670G Standard links to it, and the photo
  of that board shows the same name on the circuit board.
- **Unknown:** how the Ag1171 behaves with a stock 2500, and the LilyGO board's standby current, which LilyGO doesn't publish.

Parts are listed in the purchasing app under "Cellular 2500". Ordinary resistors and small capacitors are only in the
schematic: 1/4 W resistors, ceramic or film capacitors rated 25 V or more except where marked.

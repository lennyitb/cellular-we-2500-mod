# Cellular 2500: schematic

A KiCad 10 schematic for turning a stock Western Electric 2500 into a cell phone. Open `cellular-2500.kicad_pro`, or read
[cellular-2500-schematic.pdf](cellular-2500-schematic.pdf). It is a draft: no firmware, nothing built or simulated.

**This phone cannot reach 911** unless the server's calling provider supports it, and it is dead when the battery, the LTE
signal or the server is down. Keep another phone for emergencies.

It is meant to be built by hand on protoboard. Every part is a ready-made module or has wire leads. A
[custom circuit board version](../pcb/README.md) does the same job.

| Sheet | What is on it |
|---|---|
| 1. Overview | How the parts connect |
| 2. LilyGO board | Pin use on the T-SIM7670G S3 Standard (H802), battery, rear USB-C, hook switch contact |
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
  Use a genuine cell from a known maker, rated for 3 A or more. Cells with their own protection circuit are a few
  millimeters longer and may not fit.
- **Fuse F101 (2 A) goes at the LilyGO end of the `BAT` wire**, so the wire and the protoboard are both behind it. Diode D101
  blows the fuse if the cell is put in backward. That is there to prevent a fire: the boosters may still be damaged, and
  whether the LilyGO board itself survives a backward cell is unknown.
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
| `HOOK` | IO15 | in | High when the handset is lifted, low when hung up. Can wake the ESP32 from deep sleep |
| `VBUS_SNS` | IO9 | analog in | Half the USB voltage |
| `I2S_BCLK`, `I2S_LRCK` | IO39, IO38 | in | Sound clocks, made by the PCM1808 module |
| `I2S_TO_DAC`, `I2S_FROM_ADC` | IO16, IO37 | out, in | Sound data |
| `SDA`, `SCL` | IO3, IO2 | bus | LED bar, MCP23017 at 0x20, through the LilyGO's Qwiic socket |

The LilyGO board itself uses IO4 to IO7 and IO46 for the cell radio, IO42 for its power-save mode and IO8 to measure the
battery.

## Noticing that the handset was lifted

- **In a call or while ringing**, the Ag1171 is on and `SLIC_SHK` shows it. A drop of about a second means the caller hung up.
- **While idle**, the Ag1171 is off to save the battery. One of the hook switch's own contacts, wired to `HOOK`, wakes the
  ESP32, which then turns the Ag1171 on.

### Borrowing the hook contact

The 2500's hook switch has three contacts in use. Lead colors and screws are from Bell System Practice 502-503-101
([issue 5](https://www.telecomarchive.com/docs/bsp-archive/502/502-503-101_I5.pdf), figure 5, and
[issue 10](https://www.telecomarchive.com/docs/bsp-archive/502/502-503-101_I10.pdf), figures 8 and 10):

| Contact | Leads and screws | When lifted | Job |
|---|---|---|---|
| d-e | green on L1, white on F | closes | Connects one line wire |
| b-c | yellow on L2, brown on C | closes | Connects the other line wire |
| **f-g** | **red on S, black on R** | **opens** | **Shorts the earpiece while hung up, to mute clicks** |

Some hook switches also have a slate lead (contact a) on L2. Leave it there. Sets with a polarity guard have the white and
brown leads on the guard instead.

This design borrows f-g, because the phone's line circuit works without it:

1. With the battery out, take the hook switch's red lead off S and its black lead off R. Leave every other wire on those
   screws. Other parts have red and black leads too, so follow each one back to the hook switch.
2. Check with a meter that the two leads are connected to each other when hung up, not connected when lifted, and never
   connected to L1, L2, S or R.
3. Put them on J101, either way around.

It is undone by moving the two leads back. The cost is that the earpiece may click as the handset is lifted or hung up. While
hung up, about 0.03 mA flows through the contact, under 1 mAh a day.

If f-g is missing or worn out, d-e can do the job: move its two leads to J101 and join L1 to F with a jumper (or L1 to the
guard's T screw). The b-c contact still hangs up the line by itself. `HOOK` then works the other way around: low when lifted.

## Firmware notes

- Ignore `SLIC_SHK` for 50 ms after turning on `5V_EN`, and ignore changes shorter than 10 ms at any time.
- When the handset is lifted during a ring, set `SLIC_FR` high, wait more than 10 ms, then set `SLIC_RM` low, all within
  500 ms.
- Run the I2S port as a slave. The PCM1808 module's crystal is the clock for everything, so set `SOUND_EN` high first.
- Before deep sleep, set the wake-up on `HOOK` to the opposite of its present level, so a handset left off the hook doesn't
  keep waking the ESP32. After waking, confirm with `SLIC_SHK`: a broken `HOOK` wire also reads as lifted.
- Run a hardware watchdog whenever `SLIC_RM` is high, and limit each ring burst to 2 seconds. If the ESP32 crashes while
  ringing, the reset releases the pin and R302 pulls it low.
- While a booster is off, hold the output pins going to that part low.
- Shut down at about 3.2 V. The LilyGO's protection only acts at about 2.4 V, as a last resort.

## Check before building

- **PCM1808 modules differ between sellers.** Set the solder bridges to master mode, 48 kHz, I2S format. Some ship set to
  96 kHz. Pin labels vary too.
- **Check the hook switch leads with a meter** before connecting J101, as described above. Phones get rewired over the years.
- **Keep the phone's network block.** This schematic depends on it. Without it, the keypad and handset need their own circuit,
  which isn't designed. Never wire the handset straight to `TIP` and `RING`: they reach 72 V.
- **Both boosters put out 5.2 V**, not 5.0 V. That is within the limits of everything they feed.
- **Nothing senses the battery's temperature.** The LilyGO's charger has an input for a sensor, but LilyGO tied it off.
  Don't charge the phone below 0 °C (32 °F) or above 45 °C (113 °F), such as in a parked car.
- **LilyGO's schematic is titled T-A7670X-S3-Standard.** LilyGO's page for the T-SIM7670G Standard links to it, and the photo
  of that board shows the same name on the circuit board.
- **Unknown:** how the Ag1171 behaves with a stock 2500, and the LilyGO board's standby current, which LilyGO doesn't publish.

Parts are listed in the purchasing app under "Cellular 2500". Ordinary resistors and small capacitors are only in the
schematic: 1/4 W resistors, ceramic or film capacitors rated 25 V or more except where marked.

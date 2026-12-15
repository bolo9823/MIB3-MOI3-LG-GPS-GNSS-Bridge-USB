# MOI3 GNSS USB Bridge

**GPS from a USB receiver for VW MIB3 LG (MOI3) head units that have no GNSS module of their own and no Fakra antenna socket.**

🇵🇱 [Wersja polska](README.pl.md)

The bridge reads the position from a cheap u-blox receiver plugged into the head unit's USB port. It passes the position to the navigation as if it came from the factory GNSS module. The navigation then shows where the car is, guides you along the route and combines GPS with the wheel sensors, just like in a car with factory GPS.

> 💚 **Free for everyone.** This project is free software (MIT License). It is not for sale. If you paid for it, you were scammed.
>
> ⚠️ This is an unofficial modification. Use it at your own risk (see [Disclaimer](#disclaimer)).

---

## Who is it for

It is for you if:

- you have a **MIB3 LG (MOI3) head unit**, usually retrofitted into a car on the **MQB** platform (e.g. Golf 7),
- the head unit **gets no GPS position** because there is no OCU module or GNSS antenna,
- the head unit **has no Fakra socket** for an antenna,
- you want working navigation without taking the dashboard apart or adding modules.

It is not for you if your head unit already gets GPS from a factory module. The bridge would not add anything.

## Tested on

| Item | Version |
|---|---|
| Head unit | VW MIB3 LG, part no. **3G5035816** |
| Software | **0883** (train `MOI3_EU_VW_R8830L`) |
| Head unit hardware | **H57**, MQB platform (not MQB evo) |
| Car | VW Golf 7 |
| Receiver | **u-blox 7** on USB (`1546:01a7`) |

Other software versions (e.g. 0889 and 0890) and other u-blox receivers (e.g. u-blox 8, `1546:01a8`) **will probably** work, but they have not been tested. If you try one, please report it in *Issues*.

## What you need

1. **A u-blox USB GPS receiver.** The bridge looks for a device made by u-blox (VID `1546`). The cheapest u-blox 7 works, but a receiver with an external antenna (e.g. u-blox M8 with an antenna on the windscreen or roof) gives a more accurate and stable position in a car.
2. **A USB stick** (FAT32) for the packages.
3. Optionally **a USB hub**, if you have one port and also want to connect something else (e.g. a CarPlay or Android Auto adapter). The bridge finds the receiver behind a hub too. Use a hub with its own power supply for devices that draw a lot of current.

You don't need a computer or a diagnostic tool. Everything is installed from a USB stick through the head unit's update menu.

## Installation

1. **Extract** `MOI3-GNSS-BRIDGE-1.0.0-INSTALL.zip` to the root of the USB stick. The top level of the stick must contain: `Data/`, `Meta/`, `gnss-bridge/`, `fix_hw_partnumber.sh`.
2. **Install:** connect the stick, **hold MENU**, open *Software update / versions*, choose USB and confirm.
3. The installation takes a few seconds, then the head unit restarts by itself.
4. Check the file `GNSS-BRIDGE-INSTALL.txt` on the stick. It should end with `RESULT=OK`.
5. **Only now plug in the u-blox receiver** into the USB port (directly or through a hub).
6. Drive a little under open sky. The first position usually appears **1–2 minutes** after the head unit starts.

## Removal

Install the **REMOVE** package the same way. The bridge is removed and the startup script is restored to its state from before the installation. Restart the head unit.

## Packages

Each package is the contents of a USB stick (`Data/`, `Meta/`, `fix_hw_partnumber.sh`, `gnss-bridge/`). You can find them in [`release/`](release/) and under *Releases*.

| Package | What it does |
|---|---|
| `MOI3-GNSS-BRIDGE-1.0.0-INSTALL` | Installs the bridge and turns on sending the position to the navigation |
| `MOI3-GNSS-BRIDGE-1.0.0-COLLECT` | Copies the bridge logs and status to the USB stick (for troubleshooting) |
| `MOI3-GNSS-BRIDGE-1.0.0-SENDOFF` | Turns off sending to the navigation; the bridge keeps logging only |
| `MOI3-GNSS-BRIDGE-1.0.0-REMOVE` | Removes the bridge and restores the startup script |

Installing a new version over an old one is fine. Just install the new **INSTALL** package.

## Troubleshooting

Install the **COLLECT** package. A folder `GNSS-BRIDGE-LOGS` appears on the stick with:

- `bridge.log`: the bridge's work log (receiver opened, fix, sends),
- `status.json`: the current status. Useful fields:
  - `valid`, `used`, `hdop` – fix quality,
  - `hacc` – accuracy in metres,
  - `locked` – whether the position is already being sent,
  - `sent` – how many records went to the navigation.

## How it works

```
u-blox (USB) ──NMEA──▶ bridge.py ──position record──▶ navi-al (navigation)
                         │
                         └─ read through usbfs, receiver set up with UBX
```

- The head unit's kernel **has no `cdc_acm` driver**, so the u-blox does not show up as a serial port. The bridge reads it directly through **usbfs** (`/dev/bus/usb/...`, bulk IN endpoint).
- From the NMEA data (`RMC`, `GGA`, `GSA`, `GSV`, `PUBX,00`) the bridge builds a **position record in the same format the factory `gnssmgr-ocu` uses** (839 bytes). It sends the record to the navigation over the internal **KIPC** bus (`/dev/css`).
- Factory services are **not changed or stopped**. The bridge only supplies the data that would normally come from the GNSS module.
- On every connection the receiver is set up **in its RAM only**, nothing is stored in it permanently:
  - **automotive** dynamic model,
  - **SBAS/EGNOS** (European corrections),
  - the `PUBX,00` message with the real position accuracy.
- To keep the navigation from jumping around:
  - the position is sent only after a **good 3D fix** (at least 5 satellites, accuracy better than 20 m),
  - when standing still or driving very slowly the bridge **keeps the last real heading**,
  - the **position accuracy** (hAcc/vAcc) and **GPS time** go to the navigation, so it can decide how much to trust GPS versus the wheel sensors.
- The bridge starts on every normal start of the head unit from an existing startup script (`/lge/app_rw/wlan/wlan_startup.sh`). The added block cannot fail, so it cannot stop the head unit from starting.

## Repository layout

```
README.md / README.pl.md   documentation (EN / PL)
LICENSE                    MIT License
CHANGELOG.md               version history
src/bridge.py              the bridge (Python 2.7, runs on the head unit)
src/fix_hw_partnumber.sh.example   USB hook that starts bridge.py
release/                   ready USB packages (INSTALL, COLLECT, SENDOFF, REMOVE)
```

## Known limitations

- **Cold start on every power-up.** Cheap USB receivers have no backup battery, so after the head unit starts they search for satellites from scratch. Until then the navigation shows the last saved position. After a long time without GPS this can be next to the road or even on the water, but it corrects itself once there is a fix.
- **Accuracy depends on the receiver and antenna.** A receiver with a built-in antenna lying inside the car gives a spread of a few metres in town. The navigation smooths it with the wheel sensors, but next to buildings it may sometimes jump to a nearby street. An external antenna helps a lot.
- The satellite list is not passed to the navigation. The number of satellites is.

## Disclaimer

- This project is **not affiliated with Volkswagen or LG**. All names belong to their owners.
- The modification changes a startup script on the head unit's writable partition. It does not touch the factory software or the system partition.
- **The factory `gnssmgr-ocu` process must never be stopped.** Its service restarts the head unit if it fails. The bridge does not touch it; do not do it by hand.
- You do everything **at your own risk**. The authors are not responsible for damage to the head unit or the car, or for the results of wrong navigation. Do not operate the navigation while driving.

## Support

If something does not work, open an *Issue* and include:
- the head unit's part number and software version,
- the receiver model (VID:PID),
- the files from the **COLLECT** package (`bridge.log`, `status.json`).

## License

[MIT](LICENSE). Free for everyone: use it, share it, improve it. Please do not sell it.

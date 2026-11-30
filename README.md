# BlueSniff

BlueSniff is a small Windows Bluetooth scanner and proximity finder which uses Bluetooth signal strength to help you find nearby devices.

| Scanner | Hunt Mode |
| --- | --- |
| ![Scanner with live RSSI and device names hidden](assets/scanner.png) | ![Hunt Mode waiting for a signal](assets/hunt.png) |

## Download

Download [BlueSniff.exe](https://github.com/m1sh7777/bluesniff/releases/latest/download/BlueSniff.exe) and open it. It runs on 64-bit Windows 10 (2004 or later) and Windows 11 with a Bluetooth Low Energy adapter. It includes Python. The executable is unsigned.

If Windows reports a missing Visual C++ runtime, install [Microsoft’s x64 redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

## How to use

- Start scanning for nearby Bluetooth devices.
- Select your device and open Hunt Mode.
- Move around and watch the signal strength. The clicks get faster as the signal gets stronger.
- Use **Details** to give your device an alias for the session.

  
## How it works

Windows receives BLE advertisements and reports their signal strength as RSSI in dBm. Hunt Mode displays the median of the latest seven valid readings, or fewer while it starts. After five seconds without a valid reading, the live reading clears, the chart leaves a gap, and the clicks stop.

## Limits

- Some phones do not broadcast advertisements Windows can detect. Some devices appear without names.
- A device that changes its Bluetooth address can interrupt a hunt.
- Walls and interference affect signal strength. RSSI does not give exact distance or direction.
- Only locate devices you own or have permission to locate.

Everything runs locally. No accounts or uploaded scan data.

[License and third-party notices](THIRD_PARTY.md)

made by mesh3al

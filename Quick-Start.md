# Quick Start

The short version. Each step links to the README section with the full detail.

## 1. Get the right ESP32

You need an **original ESP32** (ESP32-D0WD family, e.g. an ESP32 DevKit V1), because it has Bluetooth Classic. The S2, S3, C3, C6 and later are BLE-only and **will not work**. An external antenna helps, since Bluetooth and WiFi share one radio.

## 2. Flash the firmware

Download `vetera-bridge-vX.Y.Z-full-flash.bin` from the [latest release](https://github.com/arifwn/vetera-bridge/releases/latest).

Easiest: open <https://esp.huhn.me> in Chrome or Edge, connect the ESP32, **Add File** with the `.bin` at address **0x0**, **Program**, then **Reset**.

Or with esptool:

```sh
pip install esptool
python -m esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 \
    --before default_reset --after hard_reset write_flash \
    0x0 vetera-bridge-vX.Y.Z-full-flash.bin
```

See [Flashing a prebuilt binary](https://github.com/arifwn/vetera-bridge#flashing-a-prebuilt-binary) and [Building](https://github.com/arifwn/vetera-bridge#building).

## 3. Set Bluetooth security for your phone

| Phone family | Bridge security setting |
|---|---|
| S60 1st Edition (N-Gage, N-Gage QD, 3650, 7650) | **off** (default) |
| Series 80 (9300, 9300i, 9500) | **off** (default) |
| UIQ (Sony Ericsson P800) | **off** (default) |
| S60 2nd Edition FP1 (7610 and friends) | **on** |
| A mix of the above on one bridge | **auto** |

Change it on `/security` from a phone that already connects, or hold the **BOOT** button for 3 s to step off → on → auto. Details in [[Bluetooth Security]].

## 4. Pair

On the phone, pair with **Vetera Bridge &lt;number&gt;**, PIN `0000`.

## 5. Set up gnubox

This step depends on the phone. Follow the matching README section:

- [S60 1st Edition](https://github.com/arifwn/vetera-bridge#phone-setup-s60-1st-edition-tested-on-the-n-gage-classic-n-gage-qd-nokia-3650-and-nokia-7650)
- [S60 2nd Edition FP1](https://github.com/arifwn/vetera-bridge#phone-setup-s60-2nd-edition-fp1-tested-on-the-nokia-7610)
- [Series 80](https://github.com/arifwn/vetera-bridge#phone-setup-series-80-nokia-9300-9300i-and-9500)
- [UIQ (Sony Ericsson P800)](https://github.com/arifwn/vetera-bridge#phone-setup-uiq-sony-ericsson-p800)
- [S60 3rd Edition FP2](https://github.com/arifwn/vetera-bridge#phone-setup-s60-3rd-edition-fp2-nokia-e5-00-and-c5-00-untested-here)

To double-check settings, see [[Phone Configurations]]. Other phones: check [[Community Phone Notes]].

## 6. Configure WiFi from the phone

Open the browser on the `Bt` access point and load `http://192.168.7.1`. This works before WiFi is set up: any plain `http://` page redirects to the setup page. Add your network(s) on `/wifi`. The bridge connects at once and remembers up to 8 networks.

## 7. Browse

Try `http://neverssl.com` first: it is guaranteed plain HTTP, so it is a clean test of the link. Then see [[Browsers and Sites]].

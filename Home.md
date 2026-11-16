# Vetera Bridge wiki

Vetera Bridge is ESP32 firmware that gives pre-PAN retro phones (Nokia N-Gage, 3650, 7650, 7610, the 9300/9500 Communicators, the Sony Ericsson P800 and others) internet access over WiFi. The phone makes what it thinks is a GSM data call, gnubox redirects it to a Bluetooth serial link, and the ESP32 terminates the PPP connection and NATs it out over WiFi.

```
[Phone] --Bluetooth RFCOMM, raw PPP--> [ESP32] --WiFi + NAT--> Internet
```

The [README](https://github.com/arifwn/vetera-bridge#readme) is the reference for flashing, building and the full per-phone setup. This wiki collects everything around it: which phones work, troubleshooting, and notes from the community.

## Start here

- [[Quick Start]]: from a bare ESP32 to a phone loading a web page
- [[Tested Devices]]: what has been tested, by whom, and with which gnubox
- [[Phone Configurations]]: every access point, gnubox and security setting per phone family
- [[Troubleshooting]]: the phone won't connect, the page won't load
- [[FAQ]]

## Reference

- [[Web UI]]: every page on `http://192.168.7.1`
- [[Bluetooth Security]]: off, on or auto, and which phone needs what
- [[Proxy]]: route the phone's traffic through a retro-friendly proxy, presets and caveats
- [[Browsers and Sites]]: browsers that work, and sites an old phone can still open

## Community

- [[Community Phone Notes]]: setups reported by users that aren't in the README yet
- [[Reporting a Phone]]: got a phone working (or not)? Here is what to include

Public editing is on. If you got a phone working, add it to [[Community Phone Notes]] and [[Tested Devices]], or open an [issue](https://github.com/arifwn/vetera-bridge/issues).

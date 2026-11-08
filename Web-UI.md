# Web UI

The bridge serves plain HTML that renders in Opera 6 on a 176×208 screen. Reach it:

- **From the phone**, over its PPP link: `http://192.168.7.1`. Works before WiFi is configured. Any plain `http://` page redirects here until WiFi is set up.
- **From a PC on the same WiFi**: the bridge's WiFi IP, shown on the status page (e.g. `http://192.168.1.42`). Handy for anything that involves typing.

| Page | What it does |
|---|---|
| `/` | Status (Bluetooth, PPP, WiFi, IP) and your bookmarks as tappable links |
| `/wifi` | Add or remove WiFi networks. Up to 8; the bridge scans and joins the strongest saved one |
| `/bm` | Manage bookmarks, up to 24. Best done from a PC keyboard |
| `/name` | Rename this unit's Bluetooth name (default `Vetera Bridge <number>`, from its BT address) |
| `/security` | Bluetooth security: off, on, auto. See [[Bluetooth Security]]. Saving reboots |
| `/proxy` | HTTP proxy redirect for the phone's port 80/443 traffic. See [[Proxy]] |
| `/debug` | Extra logging to the USB serial console: HCI packet trace, BTstack log, verbose events |
| `/reset` | Clears the saved WiFi list and goes to `/wifi` |
| `/reboot` | Restarts the bridge |

## HTTP proxy

`/proxy` routes the phone's port 80/443 traffic through an upstream proxy, with presets for 15pmm01.com and RetroWEB. See [[Proxy]].

## Debug logging

The switches on `/debug` are kept across reboots, so a trace can cover pairing from power-on. The HCI packet trace slows the phone's connection a lot: turn it off for normal use. See [[Troubleshooting]] for reading the log.

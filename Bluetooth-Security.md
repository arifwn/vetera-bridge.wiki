# Bluetooth Security

The bridge can require an authenticated, encrypted Bluetooth link before a phone opens the serial channel. Some phones need it, some fail with it.

| Setting | Behaviour | For |
|---|---|---|
| **off** (default) | No phone gets security | S60 1st Edition, Series 80, UIQ (P800) |
| **on** | Every phone must authenticate and encrypt | S60 2nd Edition |
| **auto** | Decides per phone from its Bluetooth name | A mix of both on one bridge |

## Why S60 2nd Edition needs it

gnubox puts a security requirement on the phone's Bluetooth serial port, so the phone refuses an unencrypted link. But the phone never starts authentication or encryption itself: it expects the other end to. With security off, the phone opens the channel, sends nothing and hangs up after about 6 seconds ("network problem" in Opera). gnubox's `Test comm channel` shows `Error = -6005` (HCI error 0x05, Authentication Failure).

This is what old Windows tutorials meant by ticking "Secure Connections" (Widcomm) or "Enable Data Encryption" (BlueSoleil). The full investigation is in [S60V2-FINDINGS.md](https://github.com/arifwn/vetera-bridge/blob/master/S60V2-FINDINGS.md).

## How auto decides

When a phone opens the serial channel, the bridge reads its Bluetooth name. If the name contains any of these (any case), the phone connects **without** security:

`N-Gage`, `NGage`, `3650`, `3600`, `3660`, `3620`, `7650`, `9210`, `9290`, `9300` (also matches 9300i), `9500`

Any other name gets authentication and encryption first. UIQ phones (Sony Ericsson P800) aren't on the list, so use off for them.

So if you **renamed your phone** and the model number is gone from its name, auto treats it as a newer phone. Rename it back, or use off/on instead.

The `/security` page shows the last phone's name and what the bridge decided. The serial log has an `auto security: phone '...'` line per connection.

## Changing it

- **Web UI**: `/security`, from a phone that already connects or from a PC on the same WiFi. Saving reboots the bridge.
- **BOOT button**, no WiFi needed. Hold **BOOT** (also labelled **IO0**, *not* EN/RST) for 3 s once the bridge is up. It steps off → on → auto → off and reboots on release.
  - The LED on GPIO2 blinks **once** for off, **3 times** for on, **twice** for auto.
  - A short press just blinks the current setting.
  - Don't hold BOOT while powering up or pressing EN: that enters the ESP32's flashing mode.

## Version history

- v1.6.0: security switch added (on/off)
- v1.7.0: BOOT button toggle
- v1.8.0 to v1.10.0: auto was the default
- v1.11.0 and later: **off** is the default again. A bridge that was on auto comes up in off after upgrading, so set auto again if you rely on it.

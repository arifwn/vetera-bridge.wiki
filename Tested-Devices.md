# Tested Devices

What is known to work, and how well tested it is. **Please add your results**, see [[Reporting a Phone]].

Status key:

- ✅ **Tested**: confirmed end-to-end (pair, dial, browse) with the bridge
- 🟡 **Community**: reported working by a user, not yet repeated by the maintainer
- ❔ **Expected**: should work by analogy, nobody has reported it yet

| Phone | Platform | Status | gnubox build | Bridge security | Notes |
|---|---|---|---|---|---|
| Nokia N-Gage (Classic) | S60 1st Ed (Symbian 6.1) | ✅ | Mika Raento's S60v1 | off | |
| Nokia N-Gage QD | S60 1st Ed | ✅ | Mika Raento's S60v1 | off | Fails to connect with security on |
| Nokia 3650 | S60 1st Ed | ✅ | Mika Raento's S60v1 | off | |
| Nokia 7650 | S60 1st Ed | ✅ | Mika Raento's S60v1 | off | |
| Nokia 3600, 3620, 3660 | S60 1st Ed | ❔ | Mika Raento's S60v1 | off | Recognised by auto security |
| Nokia 7610 | S60 2nd Ed FP1 (Symbian 7.0s) | ✅ | -xan-'s v1.1 `gnubox_7610.sis`, or v1.3 `gnubox_series60_70s.sis` | **on** | v1.3 reported in [#1](https://github.com/arifwn/vetera-bridge/issues/1) |
| Nokia 6670 | S60 2nd Ed FP1 | ❔ | `gnubox_7610.sis` | on | Shares the 7610 build |
| Nokia 3230, 6260, 6620 | S60 2nd Ed FP1 | ❔ | Their own v1.1 builds | on | |
| Nokia 6630 | S60 2nd Ed FP2 (Symbian 8.0a) | 🟡 | Build from gnubox's testing folder | see notes | [[Community Phone Notes]], [#1](https://github.com/arifwn/vetera-bridge/issues/1) |
| Nokia N70 | S60 2nd Ed FP3 (Symbian 8.1a) | 🟡 | Build from gnubox's testing folder | see notes | [[Community Phone Notes]], [#1](https://github.com/arifwn/vetera-bridge/issues/1) |
| Nokia 9300, 9300i, 9500 | Series 80 | ✅ | janseris' [GnuBox for Series 80](https://github.com/janseris/gnubox-s80) | off | Built-in browser and Opera Mini 4.2 work |
| Nokia 9210, 9210i, 9290 | Series 80 (Symbian 6.0) | ❔ | ? | off | Recognised by auto security, untested |
| Sony Ericsson P800 | UIQ 2.0 (Symbian 7.0) | ✅ | -xan-'s UIQ v1.0 `gnubox_p800.sis` | off | Answer No to gnubox's encryption question |
| Sony Ericsson P900, P910 | UIQ 2.x | ❔ | -xan-'s UIQ v1.0 `gnubox_p900.sis`, `gnubox_p910.sis` | off | Not recognised by auto security, use off |
| Nokia E5-00, C5-00 | S60 3rd Ed FP2 | 🟡 | thangnd58's [port](https://github.com/thangnd58/gnu-box-s60v3-fp2) | not confirmed, try off then on | Tested by the port's author on the E5-00, [#2](https://github.com/arifwn/vetera-bridge/issues/2) |

## Not supported

- **Phones with Bluetooth PAN** (most S60 3rd Edition and later, many feature phones): use [Satura Bridge](https://github.com/sigildeveloper/satura-bridge) instead, which speaks PAN.
- **ESP32 variants other than the original ESP32** (S2, S3, C3, C6, ...): they have no Bluetooth Classic.

## Where the gnubox builds are

- Mika Raento's original (S60 1st Edition): [archived gnubox page](https://web.archive.org/web/20080208122023/http://mikie.iki.fi/symbian/bt-ap.html)
- -xan-'s v1.1 builds (S60 2nd Edition FP1): [archived download page](https://web.archive.org/web/20080125044214/http://gnubox.dnsalias.org/gnubox/#download)
- -xan-'s UIQ v1.0 builds (P800, P900, P910): same [archived page](https://web.archive.org/web/20080701040859/http://gnubox.dnsalias.org/gnubox/), direct [`gnubox_p800.sis`](https://web.archive.org/web/20080701040859/http://gnubox.dnsalias.org/gnubox/gnubox_p800.sis)
- Newer test builds (v1.3, 6630, N70): [archived testing folder](https://web.archive.org/web/20070810054317/http://gnubox.dnsalias.org/gnubox/testing/)
- Series 80: [janseris/gnubox-s80](https://github.com/janseris/gnubox-s80)
- S60 3rd Edition FP2: [thangnd58/gnu-box-s60v3-fp2](https://github.com/thangnd58/gnu-box-s60v3-fp2)

Always back up the phone before running gnubox: it rewrites the phone's connection database (CommDB).

# Phone Configurations

Every setting per platform in one place. The step-by-step setup is in the README; this page is for checking a phone you already set up, or comparing what differs between families.

## At a glance

| | S60 1st Edition | S60 2nd Edition FP1 | Series 80 | UIQ | S60 3rd Edition FP2 |
|---|---|---|---|---|---|
| Example phones | N-Gage, N-Gage QD, 3650, 7650 | 7610, 6670, 3230, 6260, 6620 | 9300, 9300i, 9500 | P800 | E5-00, C5-00 |
| Bridge security | **off** | **on** | **off** | **off** | not confirmed (try off, then on) |
| gnubox | Mika Raento's S60v1 | -xan-'s v1.1 (`gnubox_7610.sis` etc.) | janseris' GnuBox for Series 80 | -xan-'s UIQ v1.0 (`gnubox_p800.sis`) | thangnd58's port |
| Access point | `Bt` (you create it) | `Bt` (you create it) | `GnuBox BT` (GnuBox creates it) | `Bt` (you create it) | `Bt` (GnuBox creates it) |
| Bearer | GSM data | Data call (not GPRS) | Created by GnuBox | Dial-up (CSD, not GPRS) | Packet data (GPRS) |
| Browser | Opera 6.20 | Opera 8.65 | Built-in Web, Opera Mini 4.2 | Built-in browser | Built-in Web |

Bluetooth pairing is the same for all: **Vetera Bridge &lt;number&gt;**, PIN `0000`.

## S60 1st Edition

**Access point `Bt`** (the name must be exact, gnubox looks it up by name):

| Setting | Value |
|---|---|
| Data bearer | `GSM data` |
| Dial-up number | `2222` (gnubox blanks it) |
| User name | `RasUser` |
| Prompt password | `No` |
| Password | `pass` |
| Authentication | `Normal` (not `Secure`: the bridge has no PAP/CHAP) |
| Gateway IP | blank (or a WAP gateway for the Services browser) |
| Homepage | any plain-http page |

**gnubox**: create `c:\logs\gnubox`, back up the phone, then `Options → 2box Direct → Bluetooth` → the bridge.

**Check**: after gnubox runs, the `Bt` dial-up number should be blank.

## S60 2nd Edition FP1

**Access point `Bt`**:

| Setting | Value |
|---|---|
| Data bearer | `Data call` (not GPRS) |
| Dial-up number | something undiallable, e.g. `321` (gnubox blanks it) |
| Authentication | `Normal` |
| Login script | optional; the bridge answers the CLIENT/SERVER script if sent |

**gnubox**: create `c:\logs\gnubox`, back up the phone, `Options → Install → Create records`, exit with `Options → Exit`, relaunch. Then `2box → Direct over BT/Serial` → the bridge. At "Do you want to require encryption?" press the **left** soft key.

**Check**: `Options → Debug → Test comm channel`, then `c:\nokia\ctest.txt` should read `123456Error = 0` and `78 Error = -3`. `Error = -6005` means the bridge isn't securing the link.

## Series 80

**GnuBox settings**:

| Setting | Value |
|---|---|
| Device | the bridge (GnuBox remembers it) |
| Other device | `PC (pppd)` (`Android phone (BlueDUN)` should also work) |
| Bluetooth security | `none (recommended)`, separate from the bridge's own switch |
| Default | `GnuBox BT (Bluetooth)` |

**Don't** save `GnuBox BT` in Control panel: it insists on a phone number and turns into a real GSM data call. **Connect** (or Settings → `Repair access point`) repairs it.

**Check**: status line shows `CONNECTED since hh:mm`. Log at `C:\Documents\GnuBox\gnubox-log.txt`.

## UIQ

**Internet account `Bt`**: dial-up (CSD, not GPRS), with a phone number that can't be dialled.

**gnubox**: back up the phone, `auto set modem ID` once after installing, then `2box Bluetooth → Serial port` → the bridge. When asked about encryption, answer **No** (the bridge's security is off). Set `Bt` as the browser's internet account.

**Undo**: `auto unset modem ID` gives the phone its own modem back for real data calls.

## S60 3rd Edition FP2

| Step | Value |
|---|---|
| SIM | keep one inserted, even a dead one, so the phone boots in General not Offline |
| GnuBox | `Options → Create records`, then `Options → Set to GPRS` |
| Destinations | `Bt` must be under **Internet**, move it there if it's under Uncategorised |

## Other phones

See [[Community Phone Notes]] for the 6630, N70 and alternative gnubox builds, and [[Tested Devices]] for the overall status.

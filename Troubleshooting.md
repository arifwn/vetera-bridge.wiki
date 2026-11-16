# Troubleshooting

Start by watching the serial log. Connect the ESP32 over USB and open a serial monitor at **115200 baud** (`idf.py monitor`, `screen /dev/ttyUSB0 115200`, PuTTY, or the console at esp.huhn.me).

A healthy session looks like:

```
[HCI] PIN request from <phone> — answering '0000'     (pairing, once)
incoming RFCOMM ch 3 from <phone> — accepting          (gnubox dial)
RFCOMM channel opened, cid 0x..., max frame ...
PPP server listening
first PPP flag seen — handing link off to PPP
PPP up, our 192.168.7.1 peer 192.168.7.2               (IPCP done)
[STATE] ... -> BRIDGE_ACTIVE
```

Find the last line you reach, then look below.

## Nothing at all in the log when the phone "dials"

The phone isn't attempting Bluetooth. gnubox didn't store the bridge as its serial device, and the phone is trying to place a real call.

- Check the `Bt` access point: if the dial-up number is still `2222` (or whatever you entered) instead of blank, gnubox didn't rewrite it.
- In gnubox, switch `2box Direct` to **Infrared**, then back to **Bluetooth → your bridge**. Check the access point again.
- Unpair and re-pair. Right after a fresh pairing the bridge connects once into the phone's Serial Port or DUN service to register itself (look for `bootstrap link closed — done`), then retry.
- gnubox's own log at `c:\logs\gnubox` tells you whether it is being invoked at all. The folder must exist.

## RFCOMM opens, then the phone hangs up after ~6 s

Classic S60 2nd Edition symptom: the phone wants an encrypted link and the bridge isn't providing one. Set security to **on** (or **auto** with the phone's factory name). gnubox's `Options → Debug → Test comm channel` should then write `123456Error = 0` and `78 Error = -3` to `c:\nokia\ctest.txt`. `Error = -6005` means security is still off for this phone. See [[Bluetooth Security]].

## An S60 1st Edition, Series 80 or UIQ phone stopped connecting

Security is probably on, or auto (which never recognises UIQ phones, and treats a renamed phone as a newer one). Set it to **off** with the BOOT button (hold 3 s until the LED blinks once).

## PPP doesn't come up, or authentication fails

- The access point's **Authentication** must be `Normal`, not `Secure`. The bridge has no PAP/CHAP.
- S60 1st Edition: data bearer `GSM data`, username `RasUser`, password `pass`, prompt password `No`.

## Bridge page loads, internet pages don't

- Check the status page: is WiFi connected and does it have an IP? If not, check `/wifi`.
- Try `http://neverssl.com`. If that loads, the bridge is fine and the site you tried is HTTPS-only. Old phones can't negotiate modern TLS. See [[Browsers and Sites]], or try a proxy preset on `/proxy`.
- With a proxy on, a failing HTTPS site may mean the proxy refused `CONNECT` (log: `proxy refused CONNECT`). Turn the proxy off to compare.

## Built-in Services browser won't load anything

It speaks WAP, not HTTP, and needs a WAP gateway IP set on the access point. Use Opera instead, or see [[Browsers and Sites]].

## Bridge reboots under a long download

Known open issue, see [Open issue: controller reboot under sustained download](https://github.com/arifwn/vetera-bridge#open-issue-controller-reboot-under-sustained-download). If you can reproduce it, capture the serial log from reset with *BTstack internal log* on and *HCI packet trace* off, and attach it to an issue.

## Built from source and a fix "didn't apply"

Delete `sdkconfig` and `sdkconfig.old` before rebuilding. The generated `sdkconfig` overrides `sdkconfig.defaults`, so an old one keeps old settings silently.

## Still stuck

Open an [issue](https://github.com/arifwn/vetera-bridge/issues) with the phone model, gnubox build, bridge version and security setting, plus the serial log from power-on. Turning on the *HCI packet trace* on `/debug` makes the log much more useful for connection problems.

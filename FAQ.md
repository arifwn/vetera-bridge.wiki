# FAQ

**Why not just use Satura Bridge?**
[Satura Bridge](https://github.com/sigildeveloper/satura-bridge) uses Bluetooth PAN, which these phones predate. Vetera Bridge uses the phone's GSM data dial-up stack, redirected to Bluetooth serial by gnubox. If your phone has PAN, Satura is the better fit.

**Does the phone need a SIM card?**
Yes, for most phones, but it doesn't have to work. No real call is placed, so a dead or inactive SIM is fine. It's needed only so the phone starts up properly:

- **S60 1st Edition** (N-Gage, 3650, 7650) and **S60 2nd Edition FP1** (7610 and friends) won't boot without a SIM.
- **S60 3rd Edition FP2** (E5-00, C5-00) boots without one, but in the Offline profile, where Bluetooth data doesn't work. With a SIM it boots in General.

**Does this use my mobile data or make a call?**
No. gnubox points the `Bt` access point at Bluetooth, so the "call" goes to the ESP32. If the log shows no Bluetooth activity when you dial, gnubox isn't set up and the phone *may* try to dial the access point's number. That is why you set it to something undiallable.

**Which ESP32 board should I buy?**
Any board with the original ESP32 chip (ESP32-WROOM-32 / ESP32-D0WD), such as the ESP32 DevKit V1. Not the S2, S3, C3 or C6. A board with an external antenna connector helps range and throughput.

**Can several phones use one bridge?**
One phone at a time: a second connection is declined while one is active. Several bridges can run side by side, each with its own name.

**Why does HTTPS fail?**
The phones' TLS stacks are far too old for current servers. Use plain HTTP sites, FrogFind's reader, or a proxy preset on `/proxy` (RetroWEB fetches HTTPS sites for you). See [[Browsers and Sites]].

**How fast is it?**
Modest. Bluetooth Classic and WiFi share one radio on the ESP32. It is fine for retro browsing, not for big downloads.

**Can Java (J2ME) apps use the connection?**
Yes, if they use the `Bt` access point (or it is set as the default). Opera Mini 4.2 works on the Series 80 Communicators.

**How do I reset the WiFi list?**
Open `/reset`. To reset everything, reflash the full image with esptool, which overwrites NVS.

**Is the PIN changeable?**
No, it is fixed at `0000`.

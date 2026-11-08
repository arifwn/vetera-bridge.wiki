# Community Phone Notes

Setups reported by users that aren't in the README yet. These haven't been repeated by the maintainer, so details may need adjusting. Add yours below, following [[Reporting a Phone]].

---

## Nokia 6630 and N70 (S60 2nd Edition FP2/FP3)

Reported by **nmhung1985** in [#1](https://github.com/arifwn/vetera-bridge/issues/1).

- gnubox: use the build for the model from gnubox's [archived testing folder](https://web.archive.org/web/20070810054317/http://gnubox.dnsalias.org/gnubox/testing/).
- These phones have no GSM data bearer, only packet data (GPRS), so the `Bt` access point is a GPRS one.
- No RAS (login) script needed.
- In gnubox, **Set default AP to Bt** if you want Java apps to use the connection too.
- Check the link with gnubox `Debug → Test comm channel`. A successful test runs for about 20 seconds (not 3 to 4) and `c:\nokia\ctest.txt` contains `123456Error = 0` and `78 Error = -3`.
- Bridge security: not confirmed for these phones. Try **on** first, as with the 7610, and **off** if that fails. Please report which one worked.

## Nokia 7610 with gnubox v1.3

Also from [#1](https://github.com/arifwn/vetera-bridge/issues/1). The file `gnubox_series60_70s.sis` in the testing folder is gnubox v1.3 for Symbian 7.0s and works on the 7610, as an alternative to the v1.1 `gnubox_7610.sis` in the README.

- Access point advanced settings: enable PPP compression.
- gnubox: `Install → set RAS script`, set the phone number, then `Create records`.
- `2box Bluetooth → Serial port`, pick the bridge.

The maintainer confirmed the 7610 works with any gnubox build as long as the bridge's security is **on**.

## Nokia E5-00 (S60 3rd Edition FP2)

Tested by **thangnd58**, author of the [S60v3 FP2 gnubox port](https://github.com/thangnd58/gnu-box-s60v3-fp2), see [#2](https://github.com/arifwn/vetera-bridge/issues/2). Setup is in the [README](https://github.com/arifwn/vetera-bridge#phone-setup-s60-3rd-edition-fp2-nokia-e5-00-and-c5-00-untested-here). The bridge security setting these phones need is still unconfirmed.

---

<!-- Add new phones above this line. Copy the template from the "Reporting a Phone" page. -->

# Browsers and Sites

## Browsers

| Browser | Platform | Notes |
|---|---|---|
| Opera 6.20 | S60 1st Edition | Recommended. Take the `61_10` file: [English](https://ftp.opera.com/pub/opera/series60/1.x/620/americas/opera_s60_620_eng_61_10.sis), [Europe](https://ftp.opera.com/pub/opera/series60/1.x/620/emea/opera_s60_620_euro_61_10.sis), [Asia](https://ftp.opera.com/pub/opera/series60/1.x/620/apac/opera_s60_620_asia_61_10.sis) |
| Opera 8.65 | S60 2nd Edition | [Americas](https://ftp.opera.com/pub/opera/series60/2.x/865/americas/opera_s60_865_AMERICAS_70s_20.sis), [Europe](https://ftp.opera.com/pub/opera/series60/2.x/865/emea/opera_s60_865_EMEA_70s_20.sis), [Asia-Pacific](https://ftp.opera.com/pub/opera/series60/2.x/865/apac/opera_s60_865_APAC_70s_20.sis) |
| Built-in Web | Series 80, S60 3rd Edition | Works directly |
| Opera Mini 4.2 | Series 80 (Java) | [Archived 4.2.14912](https://web.archive.org/web/20090812125625id_/http://mini.opera.com:80/global/opera-mini-4.2.14912-advanced-en-gb.jar?). Can't open `192.168.7.1`, since pages go through Opera's servers |
| Built-in Services | S60 1st/2nd Edition | WAP only, needs a public WAP gateway on the access point. List at [nbpfan.bs0dd.net](http://nbpfan.bs0dd.net/index.php?lang=eng&page=wap/main). Gateways see all your traffic in the clear |

**Opera trial expired?** Delete `C:\System\Data\ousr600.dat` (Opera 6.20) or `C:\System\Data\viger.dat` (Opera 8.65).

## Sites that still work

The modern web is HTTPS-only, and old phones can't do modern TLS. These returned 200 over plain HTTP with no HTTPS redirect when checked. Add them as bookmarks on `/bm` so nobody has to type them on a keypad.

**Search**
- `http://wiby.me`: search engine for old, lightweight pages (`/surprise/` for a random one)
- `http://frogfind.com`: search, plus a reader that strips any page to bare HTML

**Portals**
- `http://waptrick.com`, `http://zamob.com`: XHTML-MP, themes, J2ME games
- `http://dedomil.net`: J2ME games, organised by handset

**Gopher over HTTP**
- `http://gopher.floodgap.com/gopher/`

**Reading**
- `http://68k.news`: current news for vintage browsers
- `http://www.textfiles.com/directory.html`
- `http://info.cern.ch`: the first website

**Testing**
- `http://neverssl.com`: guaranteed plain HTTP, a clean "is the bridge working" check

**Tip:** for a site that's too heavy, use FrogFind's reader: `http://frogfind.com/read.php?a=http://example.com/page`.

Sites drift to HTTPS all the time. If one stops working, remove it here and add what you found instead.

## Proxies

The `/proxy` page can route the phone's traffic through a retro-friendly proxy, which makes many HTTPS sites usable. See [[Proxy]].

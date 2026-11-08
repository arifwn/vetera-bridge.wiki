# Proxy

The `/proxy` page sends the phone's web traffic through an upstream HTTP proxy. Retro-phone proxies simplify pages and handle HTTPS that an old TLS stack can't, which makes much of the modern web reachable again. **Nothing is set up on the phone**: the bridge redirects the traffic itself.

## What gets redirected

- **Port 80**: every TCP connection the phone opens to port 80 of any host goes to a relay on the bridge. The relay rewrites the request into proxy form (`GET http://host/path`) and forwards it. Each request gets its own connection (`Connection: close`).
- **Port 443**: goes through the proxy as a `CONNECT` tunnel, to the host named in the TLS ClientHello (SNI), or to the IP the phone dialled if it sends none. Exception: with an HTTP-only preset (RetroWEB), port 443 is left alone and goes direct.
- **Headers**: the phone's own request headers, `User-Agent` included, reach the proxy unchanged. Only `Connection`, `Proxy-Connection` and `Keep-Alive` are replaced.

## What is never redirected

- The bridge itself, `http://192.168.7.1`
- DNS and any port other than 80 and 443
- Anything while WiFi is down, so the captive redirect to the setup pages keeps working

Changes apply at once, no reboot. Up to 4 connections are relayed at a time; further ones wait their turn.

## Presets

From [15pmm01.com](https://15pmm01.com/wap/en/):

| Preset | Proxy | Use |
|---|---|---|
| HTTP Pass | `176.103.221.33:3130` | Suggested for most vintage phones |
| HTTP Lite | `176.103.221.33:3129` | Low-memory phones, text output |
| HTTP Extra Lite | `176.103.221.33:3131` | Very memory-limited phones, text output |
| HTTP WML | `176.103.221.33:3132` | Phones without HTML support |
| HTTPS | `176.103.221.33:3128` | Needs its root CA installed on the phone |
| HTTPS Legacy | `176.103.221.33:3127` | Fallback for 3128, with its own root CA |

From [RetroWEB](http://retroweb.bjrno.com/):

| Preset | Proxy | Use |
|---|---|---|
| RetroWEB | `retroweb.bjrno.com:8081` | Simplified HTML tuned to the phone's browser, HTTP only |

**RetroWEB** turns modern pages into simple legacy HTML, converts images to small GIFs and splits large pages, picking a profile from the browser's `User-Agent`. It fetches https:// sites itself, so plain `http://` links work for them too. It doesn't support `CONNECT`, so the phone's own HTTPS connections go direct while it is on. `http://<any site>/.retroweb/client-info` shows which browser and profile it detected.

**Custom** takes any host name or IP and a port.

## Which one to pick

| You want | Try |
|---|---|
| Modern sites readable on a small screen | RetroWEB |
| A general-purpose proxy for an HTML browser | HTTP Pass |
| Opera 6 on a 3650 or N-Gage running out of memory | HTTP Lite or Extra Lite |
| The built-in WAP Services browser | HTTP WML (and see [[Browsers and Sites]]) |
| Real HTTPS sites in the phone's own browser | HTTPS, after installing its root CA |

Add your experience with a preset on a given phone here.

## Caveats

- **HTTPS presets re-sign every site** with their own certificate. Install their root CA on the phone first (15pmm01.com has the files and instructions), and remember the proxy operator can read that traffic.
- **All proxies are run by third parties.** Don't send passwords or personal details through them.
- **WAP gateways (port 9201) are not HTTP proxies** and won't work in Custom.
- An HTTP-only proxy may refuse `CONNECT`, so https:// sites fail while it is on. The serial log shows `proxy refused CONNECT` with the proxy's answer.
- Anything that speaks a non-HTTP protocol over port 80 or 443 stops working while a proxy is on. Switch it off to go direct again.

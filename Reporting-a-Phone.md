# Reporting a Phone

Reports from new phones are the most useful contribution to this project, including failures. Add yours to [[Community Phone Notes]] and update [[Tested Devices]], or open an [issue](https://github.com/arifwn/vetera-bridge/issues) if you'd rather.

## Template

```markdown
## Nokia <model> (<platform, e.g. S60 2nd Edition FP2>)

Reported by **<your name or GitHub handle>**, <month year>.

- Result: works / partly works / doesn't work
- Phone firmware version: (*#0000# on the phone)
- Bridge version: (shown on the status page)
- Bridge security: off / on / auto
- gnubox: <which build, and where you got it>
- Access point: <bearer, authentication, anything you changed>
- Browser(s) tried: <name and version, what worked>

Steps that differ from the README:
1. ...

Notes, problems, workarounds:
- ...
```

## Things worth including

- **Your phone's Bluetooth name**, if you use auto security. Auto decides by name, so a model missing from its list is useful to know.
- **The gnubox `Test comm channel` result** (`c:\nokia\ctest.txt`) for S60 phones.
- **A serial log** from the bridge for anything that fails, ideally from power-on with the *HCI packet trace* switch on in `/debug`. Put long logs in an issue or a gist and link it.

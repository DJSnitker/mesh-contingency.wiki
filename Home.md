<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/DJSnitker/mesh-contingency/images/mesh-contingency-lockup-dark-2x.png" alt="Mesh Contingency" width="560">
</p>

<p align="center">
  <strong>Weather alerts over MeshCore.</strong><br>
  National Weather Service alerts for your counties, posted to the mesh as they're issued.
</p>

---

A node is a Linux computer with a [MeshCore](https://github.com/meshcore-dev/MeshCore)
radio on its USB port. Every 10 minutes it asks the National Weather Service
about the counties you list, and posts each new alert to MeshCore's
**Public channel**, which every radio has:

```
Hilltop Node: Taylor, TX ALERT: Severe Thunderstorm Warning | until Tue 6:00PM | Taylor; Jones
```

Nobody needs to join anything or install an app to get the alerts: any radio
in range with the Public channel sees them. The node's admins can post there
too, and test it, by direct message from their own radios. Anyone can
message it `wx` or `forecast` and a zipcode or county for the weather there,
or `verse` for a Bible verse. On its own computer, a console in a browser runs the whole node:
the radio's conversations and contacts, sending as the node, the node's
commands, the radio's settings, and check-ins on an offline map.

## Start here

| | Page | What's in it |
|---|---|---|
| 🧰 | **[Set Up a Node](Set-Up-a-Node)** | Installing with one command, checking it, making yourself an admin, running it as a service, updating and removing it |
| ⛈️ | **[Weather Alerts](Weather-Alerts)** | Choosing counties, the severity and event filter, the weekly test, what a post looks like, and posting to a test channel instead of Public |
| 🛡️ | **[Admin Commands](Admin-Commands)** | `alert`, `testalert`, `advert`, `status`, `wx`, `forecast`, `verse`, `shutdown` and `help`, and adding admins |
| 💬 | **[Console](Console)** | Messages, contacts, the node's commands, the radio's settings, and check-ins on a map, in a browser on the node's computer |
| 🔧 | **[Troubleshooting](Troubleshooting)** | What the log says, and what to do about it |

## Earlier versions

Up to 0.12.0, Mesh Contingency also had users, a mailbox, email, check-ins,
`wx`, Bible verses, a full web console, and phone and desktop apps. Version 1.0 kept only
the weather alerts; `wx` came back in 1.2.0 (with the forecast in 1.4.1),
`verse` in 1.7.0, and a console in 1.3.0 (sending, contacts and favorites in 1.5.0; running the
radio, and check-ins on a map, in 1.6.0). The old system is kept on the git tag
`archive/full-system`,
and the phone app's APK and the desktop installers stay on the
[0.12.0 and earlier releases](https://github.com/DJSnitker/mesh-contingency/releases).
This wiki's old pages are in its own history.

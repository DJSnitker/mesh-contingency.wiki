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
too, and test it, by direct message from their own radios.

## Start here

| | Page | What's in it |
|---|---|---|
| 🧰 | **[Set Up a Node](Set-Up-a-Node)** | Installing with one command, checking it, making yourself an admin, running it as a service, updating and removing it |
| ⛈️ | **[Weather Alerts](Weather-Alerts)** | Choosing counties, the severity and event filter, the weekly test, what a post looks like, and posting to a test channel instead of Public |
| 🛡️ | **[Admin Commands](Admin-Commands)** | `alert`, `testalert`, `advert`, `status`, `wx` and `help`, and adding admins |
| 🔧 | **[Troubleshooting](Troubleshooting)** | What the log says, and what to do about it |

## Earlier versions

Up to 0.12.0, Mesh Contingency also had users, a mailbox, email, check-ins,
`wx`, a web console, and phone and desktop apps. Version 1.0 keeps only the
weather alerts. The old system is kept on the git tag `archive/full-system`,
and the phone app's APK and the desktop installers stay on the
[0.12.0 and earlier releases](https://github.com/DJSnitker/mesh-contingency/releases).
This wiki's old pages are in its own history.

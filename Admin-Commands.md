# Admin Commands

The node answers **direct messages** from its admins. Anyone else gets
`unrecognized user or function`, whatever they send. Admins send commands
from the MeshCore app on their own radio, like any direct message.

- [Adding an admin](#adding-an-admin)
- [alert](#alert)
- [testalert](#testalert)
- [advert](#advert)
- [help](#help)
- [Who may run what](#who-may-run-what)

## Adding an admin

An admin is a radio's **full public key**, 64 hex digits. The short
12-character prefix isn't accepted, since another radio could copy it.

1. **Find the key.** In the MeshCore app on the admin's radio, share the
   contact to see it.
2. **Add it** to `config.toml` in the node folder:
   ```toml
   [admins]
   keys = ["<first admin's key>", "<second admin's key>"]
   ```
   The installer's second question writes the first one.
3. **Restart:** `systemctl --user restart mesh-contingency`.
4. **Advert from that radio**, so the node has it as a contact.

Admins can only be changed by editing this file, never over the mesh, so a
lost radio can't make more. Keep `config.toml` readable only by you
(`chmod 600`; the bot warns if it isn't).

If the node's radio is in **manual-add mode** (a setting on the radio that
older versions turned on), the bot adds the admins' radios when they advert,
and nobody else.

## alert

```
alert Shelter open at First Baptist, 5th and Main
→ alert: posted to Public
```

Posts the message, as typed, to the Public channel. It must fit in one
channel message: 133 characters, less the node's name and `: `. Too long,
and nothing is posted:

```
→ alert: too long for one channel message (140 characters; at most 119); nothing posted
```

## testalert

```
testalert
→ testalert: posted to Public; next weekly test Wed 5:00PM CST
```

Posts the [weekly test](Weather-Alerts#the-weekly-test) message and the
counties watched to Public, now. Use it after setting up the node, or after
moving its antenna.

## advert

```
advert
→ advert: sent a flood advert
```

Makes the node's radio send a **flood advert** now: relayed across the mesh,
so radios out of direct range learn the node and can message it. Use it
after moving the node, or when someone new can't see it. `advert zero` sends
a zero-hop advert instead, heard only by radios in direct range.

The node also adverts by itself when it starts (`[advert] at_startup`, on
unless set to false; not again within 30 minutes of the last one).
It counts towards `[advert] every_hours`, so the schedule doesn't send
another right after. Floods use everyone's airtime, so don't send them
often. On a node from 1.0.0, turn it on first by adding
`advert = { permission = "admin" }` to `[commands]` and restarting.

## help

```
help
→ commands: help, alert, testalert, advert. Send help <command> for usage
help alert
→ alert <message> - Post a message to the Public channel
```

Lists the commands you may use, or how to use one.

## Who may run what

Set in `config.toml`:

```toml
[commands]
help = { permission = "admin" }
alert = { permission = "admin" }
testalert = { permission = "admin" }
advert = { permission = "admin" }
```

A permission is `"admin"`, `"public"` (anyone who can message the node) or
`"disabled"`. Making `help` public lets anyone see what the node has. Making
`alert` public lets anyone post to Public through the node, so don't.

How often one radio may run commands is limited per level in `[limits]`
(`public_rate = "10/hour"`, `admin_rate = "none"` are the defaults), or per
command with `rate = "5/hour"`.

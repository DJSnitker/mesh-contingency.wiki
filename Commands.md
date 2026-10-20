# Commands

Every command is sent as a **direct message** to the bot's node. The bot never
reads channels, so commands posted in a channel are ignored.

A message is the command name, then anything it needs:

```
wx 33101
```

Command names are not case-sensitive (`WX`, `Wx` and `wx` all work).

## Who can use what

Each command has one of these levels, set by the node's owner in `config.toml`.
The levels below are the ones in the example config, so a node you message
may set them differently.

| Level | Who |
|---|---|
| **Anyone** | Any node that can direct-message the bot |
| **Users** | People listed in the node's users file. Ask to join with `join`. |
| **Admins** | The node's operators |

If you send a command you're not allowed to use, or one that doesn't exist,
the bot answers `unrecognized user or function`. It answers this at most once
every 5 minutes, so don't worry if there's no reply the second time.

`help` lists only the commands **you** can use.

## Quick reference

| Command | Who | What it does |
|---|---|---|
| [`help [command]`](#help) | Anyone | List your commands, or how to use one |
| [`wx <zipcode>`](#wx) | Anyone | Weather and alerts for a US zipcode |
| [`verse [reference]`](#verse) | Anyone | A Bible verse, or the verse of the day |
| [`ok [status]`](#ok) | Anyone | Check in: tell others you're ok |
| [`status <name or key>`](#status) | Anyone | See someone's last check-in |
| [`join [name]`](#join) | Anyone | Ask to become a user |
| [`quickim <message>`](#quickim) | Users | Email your preset contact |
| [`emailall <message>`](#emailall) | Users | Email your preset group |
| [`email <address> <message>`](#email) | Users | Email any address |
| [`setquickim <address>`](#setquickim) | Users | Set your quickim address |
| [`addgroup <address>`](#addgroup) | Users | Add an address to your emailall group |
| [`cleargroup`](#cleargroup) | Users | Empty your emailall group |
| [`msg <name> <message>`](#msg) | Users | Leave a message for another user |
| [`inbox [page]`](#inbox) | Users | Read your messages |
| [`clearinbox`](#clearinbox) | Users | Delete the messages you've read |
| [`roster`](#roster) | Users | Who has messaged the node since it started |
| [`approve [name or key]`](#approve) | Admins | List join requests, or approve one |
| [`deny <name or key>`](#deny) | Admins | Turn down a join request |
| [`clearstatus`](#clearstatus) | Admins | Delete every check-in |
| [`alert <zipcode>`](#alert) | Admins | Post weather alerts to `#contingency-wx` |
| [`advert [flood]`](#advert) | Admins | Make the radio advertise itself |
| [`reload`](#reload) | Admins | Re-read the users file now |

In the usage lines, `<angle brackets>` mark something you must give and
`[square brackets]` something you can leave out. Don't type the brackets.

---

## For everyone

### help

Lists the commands you can use, or shows how to use one.

```
help
→ commands: help, wx, verse, ok, status, join. Send help <command> for usage

help wx
→ wx <zipcode> - Weather, precipitation and alerts for a US zipcode
```

### wx

Current conditions, the chance of rain and any active National Weather Service
alerts for a US zipcode. Alerts come first, then rain, then temperature and
wind (`G18` means gusts of 18 mph).

```
wx 33101
→ 33101 ALERT: Rip Current Statement | Mostly Cloudy, 20% precip 6h | 82F E14mph G18
```

### verse

A verse or short passage from the Berean Standard Bible. On its own, `verse`
gives the verse of the day. It works without internet.

```
verse
verse john 3:16
verse ps 23:1-3
```

Long passages arrive as several numbered messages, `(1/3) …`. Passages that
would need more than 8 messages are refused, so ask for fewer verses.

### ok

Checks in so others know how you are. Your newest check-in replaces the last
one. On its own, `ok` saves the status "ok".

```
ok
→ ok: saved for Sam

ok at the shelter on 5th st
→ ok: saved for Sam
```

Check-ins are kept even if the bot restarts. **Anyone** can read them with
`status`, so don't include anything private.

### status

Shows someone's last check-in and how long ago it was. Search by name (whole
or part) or by the first 4 or more characters of their node key. On its own,
`status` shows your own check-in.

```
status sam
→ Sam: at the shelter on 5th st (2h ago)
```

If two people share a name, both are shown, each with the start of their key.

### join

Asks the node's admins to make you a user. You can give the name you'd like
to be known by; otherwise your node's name is used.

```
join Sam Jones
→ join: request sent to the admins
```

When an admin approves you, the bot sends you a welcome message. You aren't
told if a request is turned down. Sending `join` again before then just
updates your name.

---

## For users

### quickim

Emails your message to your preset contact (set it with `setquickim`).

```
quickim made it home safe, phone is dead
→ quickim: sent
```

The email's subject is "You have received a MeshCore message from: <your
name>". It also says that replies don't come back over the mesh.

### emailall

Emails your message to everyone in your group (build it with `addgroup`).

```
emailall roads closed, staying put tonight
→ emailall: sent
```

### email

Emails your message to any address.

```
email friend@example.com power is back on here
→ email: sent
```

### setquickim

Sets the one address `quickim` sends to, replacing the old one. On its own,
it shows the current address.

```
setquickim partner@example.com
→ quickim now sends to partner@example.com

setquickim
→ quickim: partner@example.com
```

### addgroup

Adds an address to the group `emailall` sends to (up to 10). On its own, it
lists the group.

```
addgroup mom@example.com
→ addgroup: mom@example.com added (1 in the group)

addgroup
→ emailall: mom@example.com
```

### cleargroup

Removes every address from your `emailall` group.

```
cleargroup
→ cleargroup: removed 3 address(es)
```

Addresses must be plain `name@domain.tld`; anything else is refused.

### msg

Leaves a message for another user. They read it with `inbox`. Name them as in
the node's users file, or by the start of their key (4 or more characters).

```
msg Alex water is out on the east side, we're ok
→ msg: saved for Alex (1 in their inbox)
```

Each person can hold up to 20 messages. They aren't alerted when one arrives;
they see it the next time they send `inbox`.

### inbox

Shows your messages, oldest first, with who sent each one and when. Messages
stay until you send `clearinbox`, so you can read them again if a reply is
lost on the air.

```
inbox
→ Sam 5m ago: water is out on the east side, we're ok
```

One reply holds up to 8 messages. If you have more, the last line says so;
send `inbox 2`, `inbox 3` and so on for the next pages.

### clearinbox

Deletes the messages `inbox` has shown you. Messages that arrived since, or
that are on a page you haven't opened, are kept.

```
clearinbox
→ clearinbox: deleted 3 message(s)
```

### roster

Lists the node names of everyone who has messaged the bot since it last
started, most recent first.

```
roster
→ roster since Oct 20 08:47 (3): Sam-T1000, Alex-T1000, ffeeddccbbaa
```

A node the bot couldn't identify shows as the start of its key.

---

## For admins

### approve

On its own, lists the waiting join requests. With a name or the start of a
key, adds that person to the users file and sends them a welcome message.

```
approve
→ requests: Sam Jones (ffeeddccbbaa) 5m ago

approve sam jones
→ approve: Sam Jones added to users.toml
```

Admins get a direct message for each new request. Up to 20 can wait at once.

### deny

Removes a join request. The person isn't told.

```
deny ffeeddccbbaa
→ deny: request from Sam Jones removed
```

### clearstatus

Deletes every check-in.

```
clearstatus
→ clearstatus: cleared 4 statuses
```

### alert

Posts the active National Weather Service alerts for a zipcode to the public
channel **#contingency-wx**, one message per alert. If there are none, it
posts `No alerts active for <zipcode>`.

```
alert 33101
→ alert: posted 2 alert message(s) to #contingency-wx
```

Channel posts look like:

```
33101 ALERT: Rip Current Statement | until Thu 8:00PM | Coastal Miami Dade County
```

To see them, add the hashtag channel `#contingency-wx` in your MeshCore app.

### advert

Makes the radio announce itself to nearby nodes. Add `flood` to send it
across the whole mesh. Use `flood` sparingly, since it uses airtime on
every repeater.

```
advert
→ advert: zero-hop sent

advert flood
→ advert: flood sent
```

### reload

Re-reads the users file straight away and says what changed. The bot also
checks the file by itself every few seconds.

```
reload
→ reload: added Sam Jones; changed Alex
```

---

## Message limits

- One mesh message holds about 133 characters. Longer replies arrive as
  numbered parts, `(1/2) …`, at most 8 per reply.
- If a command takes more than 60 seconds, the bot answers `<command>: timed out`.
- If something goes wrong, the reply is short, e.g. `wx: failed` or
  `usage: wx <zipcode>`.

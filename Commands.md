# Commands (A–Z)

Every command is sent as a **direct message** to the bot's node. The bot never
reads channels, so commands posted in a channel are ignored. A message is the
command name, then anything it needs, and names aren't case-sensitive:

```
wx 33101
```

In the usage lines, `<angle brackets>` mark something you must give and
`[square brackets]` something you can leave out. Don't type the brackets.

For how to get things done, see the **[User Guide](User-Guide)** and the
**[Admin Guide](Admin-Guide)**.

## Who can use what

| Level | Who |
|---|---|
| **Anyone** | Any node that can direct-message the bot |
| **Users** | People in the node's users file. Ask to join with `join`. |
| **Admins** | The node's operators |

The levels below are the defaults; the node's owner can change any of them in
`config.toml`. A command you can't use, or one that doesn't exist, gets
`unrecognized user or function` (at most once every 5 minutes). `help` lists
only the commands **you** can use.

## Quick reference

| Command | Usage | Who | What it does |
|---|---|---|---|
| [addgroup](#addgroup) | `addgroup <address>` | Users | Add an address to your emailall group; alone, list it |
| [advert](#advert) | `advert [flood]` | Admins | Make the radio advertise itself |
| [alert](#alert) | `alert <zipcode>` | Admins | Post weather alerts to `#contingency-wx` |
| [approve](#approve) | `approve [name or key]` | Admins | Approve a join request; alone, list them |
| [cleargroup](#cleargroup) | `cleargroup` | Users | Empty your emailall group |
| [clearinbox](#clearinbox) | `clearinbox [all]` | Users | Delete the messages you've read, or all of them |
| [clearstatus](#clearstatus) | `clearstatus` | Admins | Delete every check-in |
| [contacts](#contacts) | `contacts [name or key] [page]` | Admins | List the radio's contacts |
| [deny](#deny) | `deny <name or key>` | Admins | Turn down a join request |
| [email](#email) | `email <address> <message>` | Users | Email any address |
| [emailall](#emailall) | `emailall <message>` | Users | Email your group |
| [health](#health) | `health` | Admins | How the node is doing: radio, battery, users, messages, errors |
| [help](#help) | `help [command]` | Anyone | List your commands, or how to use one |
| [history](#history) | `history [page]` | Admins | What admins have done, newest first |
| [inbox](#inbox) | `inbox [passphrase] [page]` | Users | Read your messages |
| [join](#join) | `join [name]` | Anyone | Ask to become a user, under a one-word name |
| [leave](#leave) | `leave` | Users | Stop being a user |
| [msg](#msg) | `msg <name> <message>` | Users | Leave a message for another user |
| [ok](#ok) | `ok [status]` | Anyone | Check in: tell others you're ok |
| [quickim](#quickim) | `quickim <message>` | Users | Email your preset contact |
| [reload](#reload) | `reload` | Admins | Re-read the users file now |
| [remove](#remove) | `remove <name or key>` | Admins | Remove a user and their messages |
| [rename](#rename) | `rename <name or key> <new name>` | Admins | Change a user's name (one word, letters and numbers) |
| [resetpass](#resetpass) | `resetpass <name or key>` | Admins | Clear a user's forgotten passphrase |
| [roster](#roster) | `roster` | Admins | Who has messaged the node since it started |
| [setpass](#setpass) | `setpass <passphrase>` | Users | Seal your messages with a passphrase |
| [setquickim](#setquickim) | `setquickim <address>` | Users | Set your quickim address; alone, show it |
| [status](#status) | `status <name or key>` | Anyone | See someone's last check-in |
| [users](#users) | `users [page]` | Admins | List the users and what each has set |
| [verse](#verse) | `verse [book chapter:verse[-verse]]` | Anyone | A Bible verse, or the verse of the day |
| [whoami](#whoami) | `whoami` | Users | What the node knows about you |
| [whois](#whois) | `whois <name or key>` | Admins | What the node knows about a user |
| [wx](#wx) | `wx <zipcode>` | Anyone | Weather and alerts for a US zipcode |

---

### addgroup

`addgroup <address>` · **Users**

Adds an address to the group `emailall` sends to (up to 10). On its own, lists
the group.

```
addgroup mom@example.com
→ addgroup: mom@example.com added (1 in the group)

addgroup
→ emailall: mom@example.com
```

Addresses must be plain `name@domain.tld`; anything else is refused.

### advert

`advert [flood]` · **Admins**

Makes the radio announce itself, so other radios add it as a contact. On its
own it's a zero-hop advert (radios in direct range); `flood` repeats it across
the whole mesh. Use `flood` sparingly: it uses airtime on every repeater.

```
advert
→ advert: zero-hop sent

advert flood
→ advert: flood sent
```

A flood advert sent this way counts toward the node's advert schedule, if it
has one. Admins at the node's computer can also advert without the mesh; see
[Admin Guide: from the node's computer](Admin-Guide#from-the-nodes-computer).

### alert

`alert <zipcode>` · **Admins**

Posts the active National Weather Service alerts for a zipcode to the public
channel **#contingency-wx**, one message per alert, or
`No alerts active for <zipcode>`.

```
alert 33101
→ alert: posted 2 alert message(s) to #contingency-wx
```

Channel posts look like:

```
33101 ALERT: Rip Current Statement | until Thu 8:00PM | Coastal Miami Dade County
```

To see them, add the hashtag channel `#contingency-wx` in your MeshCore app.

### approve

`approve [name or key]` · **Admins**

On its own, lists the waiting join requests. With a name or the start of a key,
adds that person to the users file and sends them a welcome message.

```
approve
→ requests: SamJones (ffeeddccbbaa) 5m ago

approve samjones
→ approve: SamJones added to users.toml
```

Admins get a direct message for each new request. Up to 20 can wait at once.

### cleargroup

`cleargroup` · **Users**

Removes every address from your `emailall` group.

```
cleargroup
→ cleargroup: removed 3 address(es)
```

### clearinbox

`clearinbox [all]` · **Users**

Deletes the messages `inbox` has shown you; any that arrived since, or that are
on a page you haven't opened, are kept. `clearinbox all` deletes every message,
unread and sealed ones too.

```
clearinbox
→ clearinbox: deleted 3 message(s); 1 new one(s) kept, see inbox

clearinbox all
→ clearinbox: deleted 4 message(s)
```

If you have a passphrase, plain `inbox` doesn't count as reading: open them with
`inbox <passphrase>` first, or use `clearinbox all`.

### clearstatus

`clearstatus` · **Admins**

Deletes every check-in.

```
clearstatus
→ clearstatus: cleared 4 statuses
```

### contacts

`contacts [name or key] [page]` · **Admins**

Lists the radio's contacts with the start of each key, marking users, admins and
nodes that aren't chat radios (repeaters, rooms, sensors). With a name or the
start of a key, lists only those that match. Long lists come in pages.

```
contacts
→ contacts (8): Hilltop-RPT 4f7d2b9e6c13 (repeater) Alex a1e2c3d4b5f6 Sam 5a3e1c7b9d20 (user) ...

contacts sam
→ contacts matching sam (1): Sam 5a3e1c7b9d20 (user)

contacts 2
```

Use it to check that a new person's radio has been added before they try to
message the node.

### deny

`deny <name or key>` · **Admins**

Removes a join request. The person isn't told.

```
deny ffeeddccbbaa
→ deny: request from SamJones removed
```

### email

`email <address> <message>` · **Users**

Emails your message to any address.

```
email friend@example.com power is back on here
→ email: sent
```

The subject is "You have received a MeshCore message from: <your name>", and the
email says replies don't come back over the mesh. Each email command counts
toward a daily limit set by the node; see [Limits](#limits).

### emailall

`emailall <message>` · **Users**

Emails your message to everyone in your group (build it with `addgroup`), as
one email with every address in the To line.

```
emailall roads closed, staying put tonight
→ emailall: sent
```

### health

`health` · **Admins**

How the node is doing, in a few messages:

```
health
→ health: up 5h 20m; radio Hilltop Node (Heltec V3 v1.18.0); radio up 2d 4h; battery 4.17V; contacts 8/350
→ users 2 (1 admin); join requests 0; inbox 3 message(s) for 2 user(s); check-ins 1
→ since start 14 message(s) in, 17 out (1 undelivered); errors none; emails 24h 2/200 address(es); last flood advert 2h ago
→ users.toml loaded 1h ago
```

| Part | Meaning |
|---|---|
| `up` | How long the bot has been running |
| `radio` | The node's name, and the radio's model and firmware |
| `radio up` | How long the radio has been on |
| `battery` | The radio's battery voltage (about 4.2 V full, 3.3 V nearly empty) |
| `contacts` | Contacts on the radio, and how many it can hold |
| `users`, `join requests`, `inbox`, `check-ins` | People in the users file, requests waiting, messages waiting and for how many people, saved check-ins |
| `since start` | Direct messages received, and replies and notices sent, since the bot started; `undelivered` means no acknowledgement came back |
| `errors` | Commands that failed or timed out since the bot started, and the last one |
| `emails 24h` | Addresses emailed in the last 24 hours, against the node's daily cap |
| `last flood advert` | When the node last flood-adverted |
| `users.toml` | When the users file was last loaded, or `NOT reloaded` and why, if the last edit had a mistake |

Anything the radio doesn't report (older firmware, or a radio that's busy) is
left out.

### help

`help [command]` · **Anyone**

Lists the commands you can use, or shows how to use one.

```
help
→ commands: help, wx, verse, ok, status, join. Send help <command> for usage

help wx
→ wx <zipcode> - Weather, precipitation and alerts for a US zipcode
```


### history

`history [page]` · **Admins**

What admins have done, newest first, with who did it and when:
`approve`, `deny`, `remove`, `rename`, `resetpass`, `clearstatus` and `alert`,
and users who `leave`. The newest 200 are kept, across restarts.

```
history
→ history (3): 5m ago Doug: approved SamJones (5a3e1c7b9d20); 2h ago Doug: renamed Al to Alex (a1e2c3d4b5f6); 1d ago Alex: left the users (a1e2c3d4b5f6)
```

Long histories come in pages: `history 2`, `history 3` and so on.

### inbox

`inbox [passphrase] [page]` · **Users**

Shows your messages, oldest first, with who sent each and when. They stay until
you clear them, so you can read them again if a reply is lost on the air. One
reply holds up to 8 messages; send `inbox 2` and so on for more.

```
inbox
→ Sam 5m ago: water is out on the east side, we're ok
```

If you've set a passphrase with `setpass`, plain `inbox` only says who left
messages and when; add the passphrase to read them:

```
inbox
→ inbox: 2 message(s) from Sam 5m ago, Alex just now. Send inbox <passphrase> to read.

inbox blue-canoe-42x
→ Sam 5m ago: water is out on the east side, we're ok
→ Alex just now: on my way

inbox blue-canoe-42x 2
```

### join

`join [name]` · **Anyone**

Asks the node's admins to make you a user, under the name you give or your
radio's own name.

```
join SamJones
→ join: request sent to the admins
```

An approval brings a welcome message; you aren't told about a refusal. Sending
`join` again before then just updates your name.

Names are **one word of letters and numbers** (A–Z, 0–9, up to 32), so
commands can always tell the name from what follows it and every radio can show
it. If desired, nicknames are acceptable (`Sparky`); for a first and last name,
run them together in CamelCase (`SamJones`). Spaces, punctuation, accents and
emoji are refused, and so are profane names.

```
join Sam Jones
→ join: name must be one word of letters and numbers, up to 32, e.g. SamJones
```

Without a name, your radio's name is used with the spaces and symbols taken
out, so it's always one word, and the reply says so:

```
join                  (from a radio named "Sam T-1000")
→ join: request sent to the admins as SamT1000; send join <name> to choose another
```

If nothing usable is left (a radio name of only emoji, say, or a profane one),
it asks for a name: `join: your radio's name can't be used; send join <name>`.

### leave

`leave` · **Users**

Takes you out of the users file and deletes your messages. It asks first; send
it again within 5 minutes to confirm.

```
leave
→ leave: this removes you from the users and deletes your 2 message(s). Send it again within 5 min to confirm.

leave
→ leave: you're no longer a user; send join to ask again.
```

### msg

`msg <name> <message>` · **Users**

Leaves a message for another user, named as in the users file or by the start of
their key (4 or more characters). Up to 20 wait per person, for 30 days.

```
msg Alex water is out on the east side, we're ok
→ msg: saved for Alex (1 in their inbox)
```

Alex gets a short notice, `inbox: new message from Sam; send inbox to read`, at
most once every 10 minutes and never with the text.

### ok

`ok [status]` · **Anyone**

Checks in so others know how you are, replacing your last check-in. On its own
it saves "ok".

```
ok at the shelter on 5th st
→ ok: saved for Sam
```

**Anyone** can read check-ins with `status`, so don't include anything private.

### quickim

`quickim <message>` · **Users**

Emails your message to your preset contact (set it with `setquickim`).

```
quickim made it home safe, phone is dead
→ quickim: sent
```

### reload

`reload` · **Admins**

Re-reads the users file straight away and says what changed. The bot also checks
it by itself every few seconds.

```
reload
→ reload: added SamJones; changed Alex
```

### remove

`remove <name or key>` · **Admins**

Takes a user out of the users file and deletes their messages. It asks first;
send it again within 5 minutes to confirm. Admin rights stay until `[admin] keys`
is edited by hand.

```
remove sam
→ remove: this removes Sam (5a3e1c7b9d20) and their 1 message(s). Send it again within 5 min to confirm.

remove sam
→ remove: Sam removed, 1 message(s) deleted
```

### rename

`rename <name or key> <new name>` · **Admins**

Changes a user's name: one word of letters and numbers (up to 32), not profane
and not already another user's. If desired, nicknames are acceptable
(`Sparky`); for a first and last name, use CamelCase (`SamJones`).

```
rename sam SamJones
→ rename: Sam is now SamJones
```

### resetpass

`resetpass <name or key>` · **Admins**

For a forgotten passphrase: clears the user's passphrase and deletes the
messages sealed with it, and tells the user. If sealed messages would be lost,
it asks first; send it again within 5 minutes to confirm.

```
resetpass alex
→ resetpass: this clears Alex's passphrase and deletes 2 sealed message(s). Send it again within 5 min to confirm.

resetpass alex
→ resetpass: Alex's passphrase cleared, 2 sealed message(s) deleted
```

### roster

`roster` · **Admins**

The node names (as their radios advertise them) of everyone who has messaged the
bot since it last started, most recent first. One the bot couldn't identify
shows as the start of its key.

```
roster
→ roster since Oct 20 08:47 (3): Sam-T1000, Alex-T1000, ffeeddccbbaa
```

### setpass

`setpass <passphrase>` · **Users**

Seals every new message left for you, so they can't be read from the node's
files; read them with `inbox <passphrase>`. Passphrases are 12 to 16 characters
with no spaces. **A forgotten passphrase can't be recovered**, and the messages
sealed with it are lost (an admin can clear it with `resetpass`).

```
setpass blue-canoe-42x
→ setpass: passphrase set; new messages to you will be sealed.
→ A forgotten passphrase can't be recovered, and messages sealed with it are lost.
```

Changing it while sealed messages are waiting warns that they'll be deleted and
asks you to send the same `setpass` again within 5 minutes.

### setquickim

`setquickim <address>` · **Users**

Sets the one address `quickim` sends to. On its own, shows it.

```
setquickim partner@example.com
→ quickim now sends to partner@example.com

setquickim
→ quickim: partner@example.com
```

### status

`status <name or key>` · **Anyone**

Shows someone's last check-in and how long ago it was. Search by name (whole or
part) or by the first 4 or more characters of their key. On its own, shows your
own.

```
status sam
→ Sam: at the shelter on 5th st (2h ago)
```

### users

`users [page]` · **Admins**

Every user with the start of their key and what they have set: `admin`, `pass`
(a passphrase), `quickim`, `emailall`.

```
users
→ users (2): Alex a1e2c3d4b5f6 (quickim) Sam 5a3e1c7b9d20 (admin, pass, quickim, emailall)
```

### verse

`verse [book chapter:verse[-verse]]` · **Anyone**

A verse or short passage from the Berean Standard Bible; on its own, the verse
of the day. Works without internet.

```
verse
verse john 3:16
verse ps 23:1-3
```

Passages that would need more than 8 messages are refused; ask for fewer verses.

### whoami

`whoami` · **Users**

What the node knows about you: name, key, passphrase or not, your settings and
messages waiting.

```
whoami
→ Sam (5a3e1c7b9d20); no passphrase; quickim partner@example.com; emailall 3 address(es); 1 message(s), 1 unread
```

### whois

`whois <name or key>` · **Admins**

The same as `whoami`, for any user.

```
whois alex
→ Alex (a1e2c3d4b5f6); passphrase set; no messages
```

### wx

`wx <zipcode>` · **Anyone**

Current conditions, the chance of rain and any active National Weather Service
alerts for a US zipcode: alerts first, then rain, then temperature and wind
(`G18` means gusts of 18 mph).

```
wx 33101
→ 33101 ALERT: Rip Current Statement | Mostly Cloudy, 20% precip 6h | 82F E14mph G18
```

---

## Limits

- One mesh message holds about 133 characters. Longer replies arrive as numbered
  parts, `(1/2) …`, at most 8 per reply.
- **How often:** each person may use each command only so often (by default 10
  an hour for commands anyone can use, 30 an hour for user commands, no limit
  for admins). Past that, one reply says when to try again, e.g.
  `wx: limit reached, try again in 23 min`, and later tries get no reply.
- **Email:** each person may send a limited number of emails a day across
  `quickim`, `emailall` and `email`, e.g.
  `email: you've reached your daily email limit (10); try again later`.
- A command that takes more than 60 seconds gets `<command>: timed out`; an
  error gets a short reply such as `wx: failed` or `usage: wx <zipcode>`.

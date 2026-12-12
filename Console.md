# Console

The console is a page in a browser on the node's own computer where you
run the node. It shows:
- every channel on the radio (Public and any others), with the node's own
  alert and test posts;
- the direct messages people send the node, with its replies;
- every contact on the radio, with names and notes you keep for them;
- your contingency teams' private channels, every message recorded;
- where radios last checked in, and the repeaters the radio knows of, on a
  map of your counties.

From it you send messages as the node, run the node's commands, and change
the radio's settings, so you don't need the MeshCore app on a phone.

It came back in 1.3.0, read-only. 1.5.0 added sending, contacts and
favorites; 1.6.0 added the command bar, the radio panel, contact actions,
room servers, and check-ins on a map; 1.8.0 shows a county's name when you
point at it; 1.9.0 added private channels from the Channels tab, team
channels, contact details, messaging from the map, map filters, repeaters
on the map, and easier to read conversations.

## Turn it on

It's off unless `config.toml` says otherwise. Add:

```toml
[console]
enabled = true
port = 8737    # on 127.0.0.1 only
```

Then restart the node:

```sh
systemctl --user restart mesh-contingency
```

The log should say `Console on http://127.0.0.1:8737`.

## Open it

On the node's computer, as the user the node runs as:

```sh
~/mesh-contingency/.venv/bin/mesh-contingency-console
```

It checks the bot answers, then opens the page in your browser.
`--print` shows the link instead, to paste into a browser yourself. The
installer links it, so `mesh-contingency-console` alone usually works too
([Start and stop](Set-Up-a-Node#start-and-stop)).

The page has three tabs on the left, **Channels**, **Contacts** and
**Map**, and shows what you pick on the right: a conversation, with who sent
each message, when, how many hops it came over and its signal (SNR), or the
map. It refreshes every few seconds. Each tab, and each conversation, shows
how many new messages or check-ins it has. On a narrow window it shows the
list first, then the chat.

## Send a message

Pick a channel, or a contact on the Contacts tab, type, and press **Send**.
It goes out from the node as one message:

- **On a channel** it goes out as `<node name>: <text>`, the way the node's
  alerts do, so it has room for a little less than a direct message; the
  counter beside the box shows how much fits. It shows `sent`, or `not sent` if the radio refused it. Channel
  messages aren't acknowledged, so `sent` means the radio sent it, not that
  anyone heard it.
- **To a contact** it's retried until the radio hears an acknowledgement. It
  shows `delivered`, or `not delivered` if none came back. Companion radios
  and room servers can be messaged (see [Room servers](#room-servers));
  repeaters and sensors are listed but can't be.

Try it on a test channel before Public, which everyone in range sees.

## Reading a conversation

- **Days.** Messages sit under a line for their day: *Today*, *Yesterday*,
  then the date. Each message shows its time.
- **One name for a run of messages.** Back-to-back messages from the same
  sender, within 5 minutes of each other, show the sender's name once.
- **Who it is.** A sender you've given a name ([Who's who](#whos-who))
  shows as *Dana Smith (Dana R1)*. On a channel that's only when one
  contact goes by that radio name, so a message never gets the wrong name.
- **Messages for the node.** A message that names the node, as
  `@[node name]` or just the name, in any case, is edged in orange.

**Chatting.** Once you've messaged someone from the console, what they send
back is chat: it shows in the console, and the node doesn't answer it with
`unrecognized user or function`. Commands they're allowed, like `wx`, still
get an answer. This lasts until the bot restarts.

## Contacts

The Contacts tab lists your direct messages first, then every contact on
the radio. Each contact shows its kind, when its last advert was heard and
how many hops away it is. Above the list:

- **Find a name or key** searches by name, or by the start of the key.
- **Show** lists only favorites, or one kind: companions, repeaters, room
  servers or sensors.
- **Sort** puts the most recently heard first, or the most recent message,
  or sorts by name.

The page remembers what you picked to show and sort by, in that browser.
The list catches up with contacts the radio learns about roughly once a
minute.

**Team dots.** A contact checked in on [team channels](#team-channels) has
a dot in each team's color after its name, in the order of `[[teams]]`.
Point at it to see which teams and when. Check-ins on the `[checkins]`
channel don't get a dot.

**Favorites.** Pick a contact of any kind and press **☆ Favorite**.
Favorites get a ★ and come first in the list, whatever the sort. The star is
kept on the radio, in the contact's favorite flag, not in the browser, so it
lasts through restarts. Press it again to remove it.

## Who's who

A contact's **Actions** have **Who this is**: a first name, a last name and
a note, free text up to 500 characters (a role, a phone number, where
they're stationed). **Save** keeps them; empty them all and Save to forget
them.

They're kept on the node's computer only, in `people.json` next to
`config.toml` (readable only by you), and never sent anywhere. The name
shows beside the radio's in Contacts, conversations, check-ins and the map;
the note shows when you point at the details under a contact's name, and in
the box when you [message someone from the map](#message-someone-from-the-map).
**Find a name or key** finds names and notes too.

## Channels

The Channels tab lists the radio's channels. A [team channel](#team-channels)'s
name is in its team's color.

**New or join…** above the list adds a channel to the radio:
- a **hashtag channel** (`#name`): anyone who knows the name can join;
- a **private channel**: only radios with its key hear it. Leave the key
  empty to start one (the radio makes a new key), or paste the 32-hex-digit
  key you were given to join one.

A channel's **Actions** say what kind it is and, for a private channel,
**Show the key** and **Copy the key**, to give whoever should join.
**Remove from the radio** takes it off. Public, the alert channel and team
channels can't be removed there; take a team channel out of `[[teams]]`
first.

## Team channels

Private channels for contingency teams to coordinate relief. List each in
`config.toml`, with a color for its check-ins on the map:

```toml
[[teams]]
channel = "team-comm"
key = "<32 hex digits>"  # from the channel's Actions in the console, or whoever started it
color = "green"          # green, yellow, blue, red, purple, pink, cyan, white, lime, teal, or "#rrggbb"

[[teams]]
channel = "team-comm-2"
key = "<32 hex digits>"
color = "yellow"
```

To start a new team channel, make a private channel with **New or join…**
(leave the key empty), copy its key from its **Actions**, and put it in
`[[teams]]`. Then restart. The bot joins each team channel at startup,
adding it to a free slot if it isn't on the radio. The log says
`Team channel team-comm (slot 3).`, and never has the keys.

**Every message is recorded.** Each message heard on a team channel, and
each one the node posts there, is a line in `data/team_<date-time>.txt`
next to `config.toml`, with when, from, to (the channel), sent or failed,
the sender's clock, hops, SNR and the message, tab-separated. The files are
readable only by you. Each line is on disk before anything else is done
with it, and a new file is started before one passes 1 MB.

**Nothing is lost in a restart.** After a restart, each team channel's
conversation in the console is filled back in from the record, then the
messages the radio kept while the bot was down come in after it, and are
recorded too. The log says
`Recording the team channels in data/team_….txt; 12 message(s) put back in the console.`

**Check-ins.** Team channels take check-ins the same way as the
`[checkins]` channel (see [Map and check-ins](#map-and-check-ins)). A
team's check-ins are in its color on the map and in the list.

## The command bar

A bar under the header runs the node's commands, as an admin's direct
message would, and shows the reply just below it. Nothing goes over the
mesh except what the command itself sends.

| Button | What it does |
|---|---|
| **Advert** | A flood advert, so radios across the mesh find the node. Asks for a second click. |
| **Zero-hop advert** | An advert only radios in direct range hear. |
| **Status** | How the node is doing, as [`status`](Admin-Commands#status) answers. |
| **Test alert** | Posts the weekly test now, as [`testalert`](Admin-Commands#testalert) does. Asks for a second click. |
| **Weather…** | Type a zipcode, or a county and state, for the [`wx`](Admin-Commands#wx) reply. |
| **Radio…** | Opens the [radio panel](#the-radio-panel). |

A command that `[commands]` in `config.toml` turns off has no button. Admin
rights and rate limits don't apply: whoever has the console has the node's
computer. The log says which command ran, never its reply or which place
you asked about.

## The radio panel

**Radio…** opens the radio's settings in place of the chat; **×** closes it.
Each change shows how it went in the reply panel below the bar.

**Settings**
- **Name**, **TX power** and **position** (latitude and longitude), and
  whether adverts share the position. Other radios see a new name after the
  node's next advert.
- **Manual add**: new nodes wait under *Heard, not added* until you add
  them; the admins' radios are still added. Below it, on firmware that has
  it, pick which kinds the radio still adds by itself (companions,
  repeaters, room servers, sensors), and whether a full contact list makes
  room by replacing its oldest non-favorite.
- **Telemetry sharing**: who may ask the node for its battery, location and
  sensor readings: no one, contacts allowed it, or anyone.
- **Statistics** (uptime, battery, signal, airtime, packets, whether the
  clock is right), **Set the clock**, **This node's card** (a
  `meshcore://` link others can add it from), **Nearby nodes**, and
  **Reboot** (asks for a second click; the bot restarts with the radio).
- **Nearby nodes** asks every node in direct range to answer, then lists
  them, with how well each hears this node and how well it's heard, and
  which aren't in the contacts yet. It waits up to 15 seconds for answers.

**Frequency.** Pick one of MeshCore's regional presets (those with the same
settings are listed together, like *Canada / USA*), or *Other settings…* for
the frequency, bandwidth, spreading factor and coding rate. **Change…** asks
for a second click, then the radio reboots to use them and the bot restarts
with it: open the console again in a minute. Every radio on a mesh uses the
same settings, so a node on others hears no one.

**Channels.** The radio's channels, by slot. Add one:
- a **hashtag channel** (`#name`): its key comes from its name, so anyone
  who knows the name can join;
- a **private channel**: paste its 32-hex-digit key, or leave the key empty
  and a new one is made and shown, to give whoever should join.

**Remove** takes one off, except Public and the alert channel.

**Contacts.** The nodes the radio heard but didn't add (in manual-add mode),
each with **Add**, and adding a contact from its card (`meshcore://...`).

Left out on purpose: a factory reset, and exporting or importing the radio's
private key. From a browser page, one can't be undone and the other would
hand over the node's identity.

## Contact actions

Pick a contact, and **Actions** in its header has:
- **Find a path**, **Trace the path** (the SNR at each repeater on the way)
  and **Reset the path** (the next message floods to find a new one);
- **Share nearby** (sends it to radios in direct range), **Contact card**,
  and **Remove from the radio** (asks for a second click);
- **Telemetry**, if the contact shares it.

For a **repeater, room server or sensor**, log in first: type its password,
or leave it empty for guest access, and press **Log in**. The password goes
to the radio and nowhere else. Then:
- **Status**, **Telemetry**, and for a repeater **Neighbours**;
- as admin, the **Access list**, and a **command line**: type a command such
  as `get tx` or `set af 2` and press **Send the command**; its reply shows
  below the bar. The log never has the command, since one may carry a
  password;
- **Log out**.

Requests over the mesh wait up to a minute for an answer. *No answer* most
often means the node is out of range, or the login has lapsed.

## Room servers

Log in to a room server from **Actions**, and the room's posts come to the
node: they show in the room's conversation, each with who wrote it (their
name, or the start of their key if they aren't a contact). Type to post in
the room. Since 1.6.0 the bot never treats a room's posts as commands, so
nothing posted there gets an answer from the node.

## Map and check-ins

Radios check in on one channel, and on each [team channel](#team-channels).
Set the main one in `config.toml`, then restart:

```toml
[checkins]
channel = "#contingency-comm"  # a hashtag channel (added to the radio if it isn't there), or "Public"
```

The log says `Check-ins on the #contingency-comm channel (slot 2).`
Check-ins need the console on.

- **Checking in.** A radio posts its position on that channel:
  `32.35008, -99.77465` (many radios send theirs with a button). The node
  answers on the channel, `@[Dana] checked in`, at most every 5 minutes for
  each radio.
- **Checking out.** The radio posts `checkout`; the node answers
  `@[Dana] checked out`.
- A position anywhere else, in a direct message or on another channel,
  isn't a check-in.
- **One per channel.** A radio's check-ins are kept for each channel, so
  one checked in with two teams has two pins, one in each team's color;
  `checkout` checks it out of the channel it's posted on.

The **Map** tab lists each radio's latest check-in, newest first, with where
it is in words, from the map's roads: `S 14th St & Sayles Blvd`,
`Co Rd 150, 0.6 mi N of FM 89`, or `0.4 mi W of US Hwy 83 & FM 707` when
it's off the road. Pick one to find it on the map. The map shows the
counties in `[alerts] counties`, their towns and highways, and streets and
county roads as you zoom in; drag to move, scroll or pinch to zoom.

Point at a county, or tap it on a touch screen, to see its name and
highlight it. Click it, or tap it, to zoom to it; **Fit** shows everything
again.

**Pins.** The `[checkins]` channel's pins are orange; a team's are in its
color. Pins at the same spot are fanned out so each one shows, each joined
to the spot by a line.

**Filters.** Open **Filters** above the list to choose what the map and the
list show: All, the `[checkins]` channel, each team, and Repeaters. The
browser remembers what you chose.

### Message someone from the map

Click a check-in's pin and a box opens over it, with the radio's name, the
person's name and note if you've [given them](#whos-who), a box for the
message with how much fits, and **Send** and **Close** (or Esc). It's a
direct message, as from the Contacts tab: the box stays open to show
`delivered` or `not delivered`, and the conversation is under Contacts too.
A radio that isn't a contact on the radio can't be messaged, and the box
says so.

### Repeaters

The map shows the repeaters the radio knows the position of, as small blue
triangles under the pins. Positions come only from the repeaters' own
adverts, as the radio has them: a repeater whose adverts don't give one
isn't shown, and nothing is looked up anywhere else.

- Repeaters close enough that their triangles would overlap share one
  triangle, with how many there are. Zoom in and they come apart.
- Click a triangle for a list of its repeaters (just the one, for a lone
  triangle), with when each was last heard and how many hops away it is.
  Click it again, or anywhere else, to close it.
- Pick one in the list to zoom in until it has a triangle of its own, and
  its list opens again there. Repeaters on the same tower never come apart,
  so then the map stops at street level and lists them.

Check-ins are kept in `checkins.json`, next to `config.toml`, through
restarts, until the radio checks out or you **Clear** it in the list (it
asks for a second click). The
log says who checked in, never where.

**The map works offline.** It's made once, from the Census Bureau's
TIGERweb, the first time the bot starts with a network, and kept in
`basemap.json` (a few MB; about a minute for 20 counties). It's made again
only when the counties change. Nothing is fetched while you look at it.
Without counties there's no map, but check-ins still show in the list.

## What to know

- **It starts empty, except team channels.** It holds what the radio hears
  from when the bot starts: the newest 200 messages of each conversation,
  in memory only. A restart forgets them, and they're never written to disk
  or the log. [Team channels](#team-channels) are the exception: they're
  recorded in `data/`, and filled back in after a restart.
- **Only this computer.** The bot listens on 127.0.0.1 only. Each start makes
  a new key, and the link with it is in `console.url` next to `config.toml`,
  readable only by you.
- **The log** says where each message went and how many characters it had,
  never what it said, and which contacts were made favorites.
- **After a restart, open it again.** The old key stops working, and the page
  says *Signed out: the bot restarted*. Run `mesh-contingency-console` again.
- **Only the radio's channels.** The radio hands over channel messages only
  for the channels in its slots. Add one in the [radio panel](#the-radio-panel)
  to see it.

## If it doesn't open

| What you see | What to do |
|---|---|
| `The console is off: add [console] enabled = true to …` | Add it as above, then restart. |
| `No …/console.url: the bot isn't running` or `Nothing answers at …` | The bot isn't running, or started before you turned the console on. Restart it and check the log. |
| `… didn't take the key in console.url` | Restart the bot, then run it again. |
| `Warning: the console couldn't listen on 127.0.0.1:8737` | Something else has that port. Set another `port` in `[console]` and restart. |
| `Signed out: the bot restarted` | Run `mesh-contingency-console` again. |
| `not delivered` on a message to a contact | No acknowledgement came back. They may be out of range, or the path to them changed; try again later. |
| `not sent` on a channel message | The radio refused it, often because it was busy. Send it again. |
| `Two contacts on the radio share that key` | Two contacts' keys start the same. Message that one from your radio. |
| `… is already running.` | That command or request hasn't finished; wait for its reply. |
| `Log in to … as admin first.` | The command line needs an admin login: log in from **Actions** with the admin password. |
| `no answer; log in first, or it may be out of range` | Log in from **Actions**, or try again when it's in range. |
| `This radio's firmware can't add by type` | The adding-by-kind choices need newer radio firmware. |
| The Map tab says *Making the map of the counties* | It's being made; this needs the network once. |
| The Map tab says *Couldn't make the map (…)* | No network, or TIGERweb didn't answer. It's tried again every 10 minutes. |
| `Warning: [checkins] channel is set, but check-ins are taken only with the console on` | Turn the console on, as above. |
| `No check-ins: set [checkins] channel …` | Add `[checkins] channel` if you want check-ins, then restart. |
| `[team] is now [[teams]], a list …` | Rename `[team]` to `[[teams]]` and give it a `color`, as in [Team channels](#team-channels). |
| `[[teams]] … key is 32 hex digits …` (or another `[[teams]]` message), and the bot stops | Fix that entry as the message says. A team's key must be its own private key, not a hashtag channel's. |
| `Warning: No free channel slot … Not on the … team channel.` | Remove a channel you don't use (Channels tab, **Actions**), then restart. |
| `That's a team channel; take it out of [[teams]] in config.toml first.` | A team channel can't be removed from the console while it's in `[[teams]]`. |
| `Warning: couldn't record a team channel message (…)` | The disk is full, or `data/` can't be written. Free some space; messages still show in the console. |
| A repeater isn't on the map | Its adverts don't give a position, or Repeaters is off in **Filters**. |

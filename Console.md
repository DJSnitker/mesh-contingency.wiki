# Console

The console is a page in a browser on the node's own computer where you
read and send the radio's messages, as the node. It shows:
- every channel on the radio (Public and any others), with the node's own
  alert and test posts;
- the direct messages people send the node, with its replies;
- every contact on the radio.

It came back in 1.3.0, read-only. Since 1.5.0 it can send messages, and it has
contacts, favorites and tabs, like the MeshCore app.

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
`--print` shows the link instead, to paste into a browser yourself.

The page has two tabs on the left, **Channels** and **Contacts**, and shows
the conversation you pick on the right, with who sent each message, when,
how many hops it came over and its signal (SNR). It refreshes every few
seconds. Each tab, and each conversation, shows how many new messages it
has. On a narrow window it shows the list first, then the chat.

## Send a message

Pick a channel, or a contact on the Contacts tab, type, and press **Send**.
It goes out from the node as one message:

- **On a channel** it goes out as `<node name>: <text>`, the way the node's
  alerts do, so it has room for a little less than a direct message; the
  counter beside the box shows how much fits. It shows `sent`, or `not sent` if the radio refused it. Channel
  messages aren't acknowledged, so `sent` means the radio sent it, not that
  anyone heard it.
- **To a contact** it's retried until the radio hears an acknowledgement. It
  shows `delivered`, or `not delivered` if none came back. Only companion
  radios can be messaged; repeaters, room servers and sensors are listed
  but can't be messaged.

Try it on a test channel before Public, which everyone in range sees.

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

**Favorites.** Pick a contact of any kind and press **☆ Favorite**.
Favorites get a ★ and come first in the list, whatever the sort. The star is
kept on the radio, in the contact's favorite flag, not in the browser, so it
lasts through restarts. Press it again to remove it.

## What to know

- **It starts empty.** It holds what the radio hears from when the bot
  starts: the newest 200 messages of each conversation, in memory only. A
  restart forgets them. Nothing is written to disk or the log.
- **Only this computer.** The bot listens on 127.0.0.1 only. Each start makes
  a new key, and the link with it is in `console.url` next to `config.toml`,
  readable only by you.
- **The log** says where each message went and how many characters it had,
  never what it said, and which contacts were made favorites.
- **After a restart, open it again.** The old key stops working, and the page
  says *Signed out: the bot restarted*. Run `mesh-contingency-console` again.
- **Only the radio's channels.** The radio hands over channel messages only
  for the channels in its slots. Add a channel in the radio's app to see it.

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

# Console

The console is a read-only page of the radio's conversations, in a browser on
the node's own computer. It shows:
- every channel on the radio (Public and any others), with the node's own
  alert and test posts;
- the direct messages people send the node, with its replies.

It came back in 1.3.0. You can't send from it: use your radio, or `alert`.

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

The page lists the conversations on the left and shows the one you pick on
the right, with who sent each message, when, how many hops it came over and
its signal (SNR). It refreshes every few seconds and marks conversations with
new messages. On a narrow window it shows the list first, then the chat.

## What to know

- **It starts empty.** It holds what the radio hears from when the bot
  starts: the newest 200 messages of each conversation, in memory only. A
  restart forgets them. Nothing is written to disk or the log.
- **Only this computer.** The bot listens on 127.0.0.1 only. Each start makes
  a new key, and the link with it is in `console.url` next to `config.toml`,
  readable only by you.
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

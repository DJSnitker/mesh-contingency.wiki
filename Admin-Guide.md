# Admin Guide

How to run the node day to day. Each task lists the commands to send, as
**direct messages** to the node from an admin radio, with what comes back.
Every command is described in full on **[Commands (A–Z)](Commands)**.

Admins are the people whose full public keys are in `[admin] keys` in the
node's `users.toml`. That list can only be changed by editing the file, never
over the mesh, so a lost admin radio can't make more admins. Admin commands
have no rate limit.

- [Add a new user](#add-a-new-user)
- [Check the node's health](#check-the-nodes-health)
- [See who's on the node](#see-whos-on-the-node)
- [Change or remove a user](#change-or-remove-a-user)
- [Help someone who forgot their passphrase](#help-someone-who-forgot-their-passphrase)
- [Keep the node reachable](#keep-the-node-reachable)
- [Warn people about the weather](#warn-people-about-the-weather)
- [Check on people](#check-on-people)
- [See what admins have done](#see-what-admins-have-done)
- [Edit the users file by hand](#edit-the-users-file-by-hand)
- [Undo a change to the users file](#undo-a-change-to-the-users-file)
- [From the node's computer](#from-the-nodes-computer)
- [Running as a service](Running-as-a-systemd-Service-on-Linux)
- [When something doesn't work](#when-something-doesnt-work)

---

## Add a new user

Two radios can only message each other once each has heard the other's
**advert**, so first make sure the node and the new person know each other.

1. **Ask them to advert** from their MeshCore app. The node adds their radio
   when it hears it, and you get a notice:
   ```
   → New contact: Sam (5a3e1c7b9d20, chat)
   ```
2. **Advert the node** so their radio learns it:
   ```
   advert            (they're in direct range)
   advert flood      (they're further away; use sparingly)
   ```
3. **Check the node has them:**
   ```
   contacts sam
   → contacts matching sam (1): Sam 5a3e1c7b9d20
   ```
4. **They ask to join**, and you get a notice:
   ```
   (they send)  join SamJones
   → Join request: SamJones (5a3e1c7b9d20). Reply approve 5a3e1c7b9d20 or deny 5a3e1c7b9d20
   ```
5. **Approve them** (or `deny`; they aren't told):
   ```
   approve
   → requests: SamJones (5a3e1c7b9d20) 5m ago

   approve sam jones
   → approve: SamJones added to users.toml
   ```
   They get a welcome message and can use every user command straight away.
   Point them at the **[User Guide](User-Guide)**.

## Check the node's health

Send `health` for a summary of the radio, the people and what the bot has been
doing:

```
health
→ health: up 5h 20m; radio Hilltop Node (Heltec V3 v1.18.0); radio up 2d 4h; battery 4.17V; contacts 8/350
→ users 2 (1 admin); join requests 0; inbox 3 message(s) for 2 user(s); check-ins 1
→ since start 14 message(s) in, 17 out (1 undelivered); errors none; emails 24h 2/200 address(es); last flood advert 2h ago
→ users.toml loaded 1h ago
```

What to look for:

- **`battery`** dropping toward 3.5 V: the radio is running down. Check its
  power.
- **`radio up`** much shorter than you expect: the radio has restarted (a power
  blip or a crash).
- **`up`** short: the bot restarted. As a service, check why with
  `journalctl --user -u mesh-contingency -b`.
- **`contacts`** near its limit: the radio can't add new nodes. Remove old
  contacts in the MeshCore app.
- **`undelivered`** climbing: replies aren't getting through, often a weak link
  or a radio that's left the mesh.
- **`errors`**: the last failed or timed-out command is named. `wx timed out`
  usually means the weather service or the internet is slow.
- **`emails 24h`** near the cap: emails will be refused until older ones pass
  24 hours.
- **`users.toml NOT reloaded`**: the last edit has a mistake. The previous
  version is still in use; fix the file (see
  [Edit the users file by hand](#edit-the-users-file-by-hand)).

Every part is explained in [Commands: health](Commands#health). On an existing
node, turn the command on by adding `health = { permission = "admin" }` under
`[commands]` in `config.toml` and restarting the bot.

## See who's on the node

| To see | Send |
|---|---|
| Every user and what they've set | `users` (`users 2` for more) |
| One user in detail | `whois sam` |
| Every contact on the radio | `contacts` (`contacts 2` for more) |
| Contacts matching a name or key | `contacts sam`, `contacts 5a3e` |
| Who has messaged the node since it started | `roster` |
| Waiting join requests | `approve` |

```
users
→ users (2): Alex a1e2c3d4b5f6 (quickim) Sam 5a3e1c7b9d20 (admin, pass, quickim, emailall)

whois alex
→ Alex (a1e2c3d4b5f6); no passphrase; quickim alex@example.com; 1 message(s), 1 unread
```

In `users`, `pass` means they've set a passphrase. In `contacts`, `(user)` and
`(admin)` mark people in the users file, and repeaters, rooms and sensors are
labelled.

## Change or remove a user

Names are one word of letters and numbers (A–Z, 0–9, up to 32); spaces,
punctuation and profane names are refused, by `join` and `rename` alike. If
desired, nicknames are acceptable (`Sparky`); for a first and last name, use
CamelCase (`SamJones`). The profanity list catches the obvious; you still
approve every join, so turn down anything it misses with `deny`.

```
rename sam SamJones
→ rename: Sam is now SamJones
```

Removing someone deletes their section of the users file and their messages.
It asks first:

```
remove samjones
→ remove: this removes SamJones (5a3e1c7b9d20) and their 1 message(s). Send it again within 5 min to confirm.

remove samjones
→ remove: SamJones removed, 1 message(s) deleted
```

Users can also take themselves out with `leave`. Removing someone doesn't take
their radio out of the node's contacts, and an admin keeps admin rights until
`[admin] keys` is edited.

## Help someone who forgot their passphrase

Sealed messages can't be opened without the passphrase, by anyone, so all you
can do is clear it. That deletes the messages sealed with it, and tells them:

```
resetpass alex
→ resetpass: this clears Alex's passphrase and deletes 2 sealed message(s). Send it again within 5 min to confirm.

resetpass alex
→ resetpass: Alex's passphrase cleared, 2 sealed message(s) deleted
```

New messages to them are kept unsealed until they send `setpass` again.

## Keep the node reachable

New radios only find the node by hearing its advert.

- **Now:** `advert` (direct range) or `advert flood` (across the mesh).
- **Automatically:** the node's `config.toml` can advert on a schedule:
  ```toml
  [advert]
  every_hours = 12
  flood = true
  ```
  Each scheduled advert goes out 12 hours after the last flood advert, whether
  the schedule sent it or someone did by hand, and restarts don't reset the
  clock.
- **New contacts are capped** at 20 an hour (users and admins always get in),
  and you get at most 5 new-contact notices an hour, then one summary.

## Warn people about the weather

```
wx 79601
→ 79601 ALERT: Severe Thunderstorm Warning | 60% precip 6h | 88F S12mph G25

alert 79601
→ alert: posted 1 alert message(s) to #contingency-wx
```

`alert` posts to the public hashtag channel `#contingency-wx`, which anyone can
follow by adding it in their app. With no alerts it posts
`No alerts active for 79601`.

## Check on people

Anyone can check in with `ok` and look others up with `status`:

```
status sam
→ Sam: at the shelter on 5th st (2h ago)

clearstatus
→ clearstatus: cleared 4 statuses
```

Use `clearstatus` after an event, so old check-ins don't mislead anyone.

## See what admins have done

With more than one admin, or after a busy day, `history` shows who approved,
turned down, removed, renamed or reset whom, who cleared the check-ins or
posted alerts, and who left, newest first:

```
history
→ history (3): 5m ago Doug: approved SamJones (5a3e1c7b9d20); 2h ago Doug: renamed Al to Alex (a1e2c3d4b5f6); 1d ago Alex: left the users (a1e2c3d4b5f6)
```

The newest 200 are kept, across restarts. Send `history 2` and so on for older
ones. Edits made by hand to `users.toml` aren't in it; the bot's console or
journal shows those as `users.toml reloaded: ...`.

On an existing node, turn the command on by adding
`history = { permission = "admin" }` under `[commands]` in `config.toml` and
restarting the bot.

## Edit the users file by hand

`users.toml` sits next to `config.toml` on the node's computer. The bot checks
it every few seconds and uses a change once the file stops changing. To apply
an edit at once:

```
reload
→ reload: added SamJones; changed Alex
```

If the edit has a mistake, the bot keeps the previous version and tells every
admin why (`users.toml not reloaded: ...`). Edit by hand to add or remove admins,
or to fix a section the bot can't rewrite.


## Undo a change to the users file

Every time the bot changes `users.toml` (`approve`, `rename`, `remove`,
`resetpass`, `leave`, and users' own `setpass`, `setquickim`, `addgroup`,
`cleargroup`), it first saves the file as it was in a `backups` folder next to
it, named by date and time. The newest 5 are kept.

```
backups/users-20261020-214502.toml
backups/users-20261020-221500.toml
```

To go back to one, on the node's computer, in the folder with `users.toml`:

1. Find the version you want; `diff` shows what changed since:
   ```sh
   ls -l backups/
   diff backups/users-20261020-221500.toml users.toml
   ```
2. Copy it back:
   ```sh
   cp backups/users-20261020-221500.toml users.toml
   ```
3. The bot picks it up within a few seconds (or send `reload`). Check the
   console or journal for `users.toml reloaded: ...`.

Backups hold the same email addresses and keys as `users.toml`, and are just
as private (readable only by you).

## From the node's computer

Without using the mesh, while the bot keeps running:

| To | Do |
|---|---|
| Advert in direct range | Type `advert` in the bot's terminal |
| Advert across the mesh | Type `advert flood`, or run `kill -USR1 <pid>` from another shell |
| List the radio's contacts | Type `contacts` or `contacts <name>` |
| See the console commands | Type `help` |
| Re-read the users file | `kill -HUP <pid>` |
| Stop the bot | Ctrl+C |

The console shows each message and reply, except for `msg`, `inbox` and
`setpass`, where it shows only the command and who sent it.

**Running as a service?** There's no terminal to type in, and the output goes
to the journal. Use these instead (full details in
[Running as a systemd Service on Linux](Running-as-a-systemd-Service-on-Linux)):

| To | Run |
|---|---|
| Advert across the mesh | `systemctl --user kill --kill-whom=main -s USR1 mesh-contingency` |
| Re-read the users file | `systemctl --user kill --kill-whom=main -s HUP mesh-contingency` |
| Restart after changing `config.toml` | `systemctl --user restart mesh-contingency` |
| Watch what it's doing | `journalctl --user -u mesh-contingency -f` |
| Stop it to use the MeshCore app | `systemctl --user stop mesh-contingency` (then `start`) |

## When something doesn't work

| What you see | Why, and what to do |
|---|---|
| No reply at all | The radios may not know each other. Advert, then check with `contacts`. |
| `unrecognized user or function` | The command doesn't exist, or that person isn't allowed to use it. Check with `whois`. It's sent at most once every 5 minutes. |
| `<command>: limit reached, try again in 23 min` | That person used the command too often. Limits are set in `[limits]` in `config.toml`. |
| `... daily email limit ...` | The sender or the whole node reached the daily email cap. |
| `... can't be changed automatically; edit ... section by hand` | That user's section of `users.toml` has a layout the bot won't rewrite. Edit it by hand. |
| `Warning: ... can be read or changed by other accounts (mode 644); fix with: chmod 600 ...` | A file holding email addresses, keys or your SMTP password is readable by other accounts on the node's computer. Run the `chmod 600` command shown (on the node's computer, not over the mesh). |
| A user's radio has a new key | Put the new key in `users.toml`; the node adds the radio when it next adverts. |

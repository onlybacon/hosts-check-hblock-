# hosts-check (for hBlock)

A small guard for `/etc/hosts` on systems that use [hBlock](https://github.com/hectorm/hblock) (or any other tool that fills `/etc/hosts` with blocked domains). It runs after every hBlock update and every hour, and raises an alarm if:

1. **Any line other than a block entry changed.** Block entries (`0.0.0.0 domain`) come and go with every list update; anything else, like `1.2.3.4 github.com`, could be malware **redirecting** a real site to a fake one.
2. **A security-critical domain got blocked:** your Arch mirrors, archlinux.org, GitHub, ClamAV and maldet update servers, CISA, plus any you add. A bad or tampered blocklist could quietly stop your security updates.

On a problem it logs a critical message to the journal, can show a desktop popup, and exits with an error.

## Why this script exists

I use hBlock to block ads, trackers and malware domains through `/etc/hosts`. That makes `/etc/hosts` a file that changes all the time, which has two side effects:

- Malware scanners that flag hosts-file changes (maldet does) cry wolf after every update, so the file ends up excluded from scanning, and nothing watches it anymore.
- `/etc/hosts` is a classic place for malware to redirect banking, update or login sites, and the change would get lost among thousands of legitimate block entries.

hosts-check separates the two: block entries may change freely; everything else must match a baseline you approved.

## Requirements

- Linux with **systemd** (written and tested on Arch Linux)
- **hBlock** installed with its systemd service and timer, from [its GitHub](https://github.com/hectorm/hblock) (it also works with any tool that writes `0.0.0.0` block lines)
- bash, awk, diff, `logger` (util-linux)
- Optional: **libnotify** (`notify-send`) for desktop popups; **audit** for the extra audit rule

## Setup

**1. Install**

```bash
sudo install -Dm 755 hosts-check /usr/local/sbin/hosts-check
sudo install -Dm 644 systemd/hosts-check.service systemd/hosts-check.timer -t /etc/systemd/system/
sudo install -Dm 644 systemd/hblock.service.d/hosts-check.conf /etc/systemd/system/hblock.service.d/hosts-check.conf
sudo install -Dm 644 examples/hosts-check.conf /etc/hosts-check.conf
```

**2. Settings:** in `/etc/hosts-check.conf`, set `NOTIFY_USER` to your user name for popups, and add your own critical domains to `PROTECT_EXTRA` (VPN provider, email provider, …).

**3. Record the baseline.** Look at your current non-block lines first: they should only be things like `127.0.0.1 localhost`.

```bash
awk '!/^[[:space:]]*(#|$)/ && $1!="0.0.0.0"' /etc/hosts
sudo hosts-check --accept
sudo hosts-check                  # hosts-check: OK
```

**4. Turn it on**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hosts-check.timer
sudo systemctl start hblock       # update the lists once; hosts-check runs right after
journalctl -u hblock -n 5         # should end with "hosts-check: OK"
```

**5. Optional audit rule** (a record of every write to `/etc/hosts`, and who made it):

```bash
sudo install -Dm 644 examples/60-hosts.rules /etc/audit/rules.d/60-hosts.rules
sudo augenrules --load
```

## Usage

| Command | What it does |
| --- | --- |
| `sudo hosts-check` | Check now (exit 1 and alert on problems) |
| `sudo hosts-check --accept` | Save the current non-block lines as the new baseline |
| `journalctl -t hosts-check` | Past failures |
| `systemctl list-timers hosts-check` | When it runs next |

## Maintenance

- **You changed `/etc/hosts` yourself** (added a local server name, for example): the next check fails with "Non-block entries changed". Check the diff it shows, then `sudo hosts-check --accept`.
- **A protected domain is blocked by your lists:** find out which list blocks it, and allow the domain in hBlock (hBlock's allowlist, see its documentation) rather than removing it from the protected list.
- **Your Arch mirrors** are read from `/etc/pacman.d/mirrorlist` on every run, so a new mirror list is picked up automatically.
- **Protected domains** cover the domain and every subdomain (`PROTECT`, `PROTECT_EXTRA`), except GitHub, where only the exact hosts it needs for downloads are protected, so GitHub's telemetry hosts can still be blocked.

## Troubleshooting

- **"No baseline yet":** run `sudo hosts-check --accept` once.
- **No popup appears:** `NOTIFY_USER` must be set, and that user logged in to a desktop session. The journal message is written either way.
- **hBlock shows as failed after an update:** hosts-check found a problem; see `journalctl -u hblock -n 20`.

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/hosts-check` | The script |
| `/etc/hosts-check.conf` | Optional settings |
| `/var/lib/hosts-check/baseline` | Approved non-block lines |
| `/etc/systemd/system/hosts-check.{service,timer}` | Hourly check |
| `/etc/systemd/system/hblock.service.d/hosts-check.conf` | Check after each hBlock update |

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

GPL-3.0-or-later. See `LICENSE`. hBlock is a separate project with its own license.

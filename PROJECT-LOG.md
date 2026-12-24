# Project Log — Uno Q Web Kiosk

Development history and context for this project, kept separate from `README.md`
(which is the operator-facing "how to use this" doc). Written so this project can be
picked back up after a gap without having to re-derive any of this from scratch.

**Status as of 2026-09-13: functionally complete on the software side, live-verified
on one physical board.** Everything below is done unless marked otherwise.

## How this started

Goal: a "deploy and forget" web kiosk — a monitor showing a client's web page, where
the client can change the URL themselves (mouse + keyboard, no SSH/terminal), built
to be replicated across many boards for multiple client sites.

**Hardware chosen:** Arduino UNO Q (4GB RAM / 32GB eMMC variant — the 2GB variant
works but leaves little headroom once Chromium + Debian + the settings server are
all running) plus an Anker 543 USB-C hub (6-in-1: HDMI, Gigabit Ethernet, 2x USB-A,
power passthrough — the Uno Q's single USB-C port supports DisplayPort Alt Mode +
Power Delivery, so one cable handles display, network, and power). Considered a
Raspberry Pi 4/5 as a simpler alternative if the STM32 microcontroller side is ever
dropped as a requirement — native HDMI, no hub trickery needed, larger community —
but went with the Uno Q since the dual-brain (Linux + microcontroller) design was the
actual reason for choosing this board originally.

## Architecture decisions and why (in the order we hit them)

1. **Iframe approach tried first, abandoned.** Original plan was a local page that
   iframed the client's site with a small settings gear overlay. Failed immediately
   in testing — most real sites send `X-Frame-Options`/CSP headers blocking iframe
   embedding (confirmed via screenshot: weather.com showed Chromium's "This page
   couldn't load"). **Fix:** Chromium navigates top-level directly to the client's
   URL (`--app=<url>`, no iframe) — works on any site. Settings are reached via a
   **Ctrl+Alt+S** keyboard hotkey instead of an on-screen icon, since there's no
   overlay UI possible once you're not iframing.

2. **Power-cut resilience via `overlayroot`.** The client controls power via a
   breaker panel — no graceful shutdown, ever. Root filesystem (`/`) is mounted
   through Debian's `overlayroot` package as a RAM-backed (`tmpfs`) overlay, so no
   write to `/` after boot ever touches real disk — a hard power cut can't corrupt
   it. Critical config detail: `overlayroot="tmpfs:recurse=0"` — the default
   `recurse=1` would also ephemeralize `/home/arduino` (a genuinely separate eMMC
   partition), silently breaking persistence of the client's saved URL. Verified
   after reboot: `/` shows as `type overlay`, `/home/arduino` shows as plain
   `type ext4`.

3. **The recurring "overlayroot gotcha."** Any write made to `/` from a normal SSH
   session *after* overlayroot is already active only lands in the RAM layer and
   vanishes on next reboot — this bit us repeatedly (once on the `overlayroot.conf`
   fix itself, once on `unclutter-xfixes`). Real fix: remount the underlying disk
   directly (`mount -o remount,rw /media/root-ro`, edit/install there, remount ro
   again) — package installs additionally need `/dev /proc /sys /run` and
   `/etc/resolv.conf` bind-mounted into a chroot (the real disk's own `resolv.conf`
   is a stale empty stub; live nameservers only ever get written to the ephemeral
   copy). Full procedure is in `README.md` under "Maintaining an already-provisioned
   board." **The fleet-provisioning script sidesteps this entirely** by enabling
   overlayroot as its *last* step, on a board where root has never been overlaid —
   so every step before it is a normal, persisting disk write.

4. **Cursor hiding:** `unclutter-xfixes`, hides after 1s idle, instant on movement.

5. **Wi-Fi network changing:** added as a second capability alongside the URL field,
   reachable the same way. Scans and lists nearby networks (signal strength, lock
   icon for secured ones) rather than requiring the SSID typed from memory — the
   user confirmed the actual end client, not just installers, may need this. The
   real `nmcli` connect call is delegated to a narrowly-scoped root-owned helper
   (`/usr/local/sbin/kiosk-wifi-connect.sh`, authorized via a single-command
   `NOPASSWD` sudoers rule) since the settings server itself stays unprivileged —
   deliberately placed outside `/home/arduino` so the unprivileged kiosk user can't
   overwrite it and escalate. Designed via a Plan-mode session with a dedicated Plan
   subagent before implementing. All SSID/user-supplied values are `html.escape()`'d
   (SSIDs are attacker-controllable, broadcast by anything in radio range).

5a. **Bug (2026-09-14): Wi-Fi changes didn't survive a reboot — another instance of
    the "overlayroot gotcha" (#3), missed when #5 was built.** `nmcli` connects fine
    immediately, but NetworkManager saves the new connection profile under
    `/etc/NetworkManager/system-connections`, which is on the tmpfs root overlay —
    gone on the next reboot/power cut, unlike the URL setting which was already on
    persistent `/home/arduino`. **Fix:** `kiosk-wifi-connect.sh` now also copies the
    resulting `.nmconnection` file to persistent `/home/arduino/kiosk/wifi-connections/`
    after a successful connect; a new `kiosk-wifi-restore.service`
    (`Before=NetworkManager.service`) copies it back into
    `/etc/NetworkManager/system-connections` on every boot before NetworkManager
    starts. Applied to `provision-kiosk.sh` and hand-patched onto the already-running
    board via the `/media/root-ro` remount procedure (see README's "Maintaining an
    already-provisioned board").
    **The gotcha bit the fix itself, too:** the first hand-patch attempt wrote the new
    helper/systemd-unit files straight to the live (already-overlaid) board over SSH —
    exactly the mistake bullet #3 warns about — and a verification reboot silently
    reverted all of it. Caught by re-checking file contents after that reboot, then
    redone correctly through `/media/root-ro`. Lesson re-confirmed: always reboot and
    diff the *actual* file contents to verify a persistence fix, never trust the live
    view.

5b. **Bug (2026-09-15): Wi-Fi password connect failed with
    `802-11-wireless-security.key-mgmt: property is missing`.** Turned out to be two
    separate bugs found in sequence. First layer: the "connect to a different or
    hidden network" form used an HTML `<input type="hidden">` *field* (always
    submitted) to mean a Wi-Fi network that doesn't broadcast its SSID — so every
    manually-typed network, hidden or not, was sent to the backend as
    `hidden_network=1`, and `nmcli device wifi connect SSID password PASS hidden yes`
    has a genuine upstream bug where the auto-generated profile for a hidden network
    omits `key-mgmt`. Fixed the form field to a real, unchecked-by-default checkbox
    and had `kiosk-wifi-connect.sh` build hidden-network profiles explicitly via
    `nmcli connection add` instead. **Verified live, reported fixed — then the exact
    same error recurred reconnecting to an already-known, non-hidden network.**
    Second layer, a *different* nmcli bug in the same family:
    `nmcli device wifi connect` also uses this wrapper to *update* an
    **already-saved** connection's password, and that update path can independently
    drop `key-mgmt` too — confirmed via NetworkManager's own audit log:
    `op="connection-update" ... reason="802-11-wireless-security.key-mgmt: property
    is missing"`. So the hidden-network fix alone wasn't the whole story: reconnecting
    to *any* previously-saved secured network with a password could still hit this.
    **Fix:** stopped using nmcli's `device wifi connect ... password` wrapper for any
    passworded connection, hidden or not, new or pre-existing — `kiosk-wifi-connect.sh`
    now always explicitly `connection add`s (new SSID) or `connection modify`s
    (already-saved SSID), setting `key-mgmt wpa-psk` and `psk` itself either way,
    before `connection up`. Open networks still use the plain wrapper (no
    `wireless-security` section to corrupt). Reproduced both bugs on hardware before
    fixing, and re-verified by replaying the user's exact failing scenario
    (reconnecting a previously saved home network with its real password) through the fixed script.
    **Lesson:** a fix that's "verified" against the specific repro case you built
    doesn't mean the same error can't have another cause — don't declare a bug class
    closed until the user's own retest passes too.

6. **Fleet deployment — why not just clone the eMMC:** investigated and ruled out.
   Arduino's own `arduino-flasher-cli` only flashes their stock factory image (no
   "capture current board state" mode); raw `dd` whole-disk clones between two Uno Q
   boards cause kernel panics on boot; the partition table has board-unique
   `bdaddr`/`wlanaddr` partitions (actual Bluetooth/Wi-Fi MAC addresses) that would
   collide across boards if copied. **Solution:** `provision-kiosk.sh`, a single
   script that reproduces the entire setup on a freshly-flashed board in one run.

7. **App Lab autostart bug (found late, easy to miss):** the stock Arduino image
   ships a *system-wide* `/etc/xdg/autostart/ArduinoAppLab.desktop` that launches
   the App Lab desktop app — with a "Welcome to Arduino App Lab" dialog — on every
   XFCE login, for every user. This popped up on top of the kiosk after a routine
   reboot, which would be a real problem in front of a client. Fixed with a
   per-user XDG override (`~/.config/autostart/ArduinoAppLab.desktop` containing
   just `Hidden=true`) — a plain write under `/home/arduino`, no special procedure
   needed. Added to the provisioning script so every future board gets this
   automatically.

8. **Screen must stay on indefinitely (audited 2026-10-04):** confirmed on the
   board that the X screensaver timeout is 0 and DPMS is disabled (set by
   `kiosk-chromium.sh`), xfce4-power-manager isn't installed, and logind has no
   idle action. Found the stock `light-locker` running from
   `/etc/xdg/autostart/` — dormant while the screensaver is off, but a lock would
   strand the kiosk on a password prompt. Disabled with the same per-user
   `Hidden=true` override (`~/.config/autostart/light-locker.desktop`), applied
   to the live board and added to the provisioning script. Separately, TVs (not
   monitors) often have their own "Auto Power Off" after ~4 hours without a
   remote press; that must be turned off in the TV's own menu.

9. **First fresh-board install (2026-10-04/05) surfaced four bugs,** all invisible on
   the original development board because of state it had picked up along the way:
   - **Ctrl+Alt+S did nothing.** XFCE ignores `commands/custom` shortcuts unless
     `commands/custom/override` is `true`. The script wrote a shortcuts file with only
     our binding; the dev board worked because its file already had `override=true`.
     Fixed in the written XML, and the script also sets both properties through the
     live `xfconfd` when run inside a desktop session (the App Lab / board-terminal
     install path), since `xfconfd` caches the channel.
   - **Chromium stuck on "profile appears to be in use by another Chromium process on
     another computer".** The stale `SingletonLock` (left by a power cut, on
     persistent `/home`) named a different hostname than the board's current one —
     most likely a rename made after overlayroot was on, which only lasts until the
     next reboot. The dialog runs as a separate `xmessage` process and blocks the
     restart loop. Fix: `kiosk-chromium.sh` deletes `Singleton{Lock,Socket,Cookie}`
     before every launch (safe: only one Chromium ever runs, and the last one has
     exited).
   - **Wi-Fi change lost after a power cut: 0-byte profile.** The persisted
     `.nmconnection` was empty; NetworkManager logged `connection.type: property is
     missing` and fell back to the setup network. The helper used a plain `cp` onto
     ext4 with no fsync, so a power cut within ~30 s kept the file's name but not its
     data. Fix: temp file + `sync` + rename; restore skips empty files. `server.py`'s
     `atomic_write` had the same gap (rename without fsync) and now fsyncs the file and
     directory.
   - **Wi-Fi change lost after any reboot: priority tie.** All Wi-Fi profiles had
     `autoconnect-priority` 0, so NetworkManager picked the most recently used — but
     its timestamps (`/var/lib/NetworkManager/timestamps`) live on the tmpfs overlay
     and reset every boot to provisioning-time state, making the setup network look
     newest. Fix: after a successful connect the helper sets the chosen profile's
     priority to (highest Wi-Fi priority + 1) before persisting it.
   All four were patched on the test board in place and verified across a reboot;
   the README's "Boards provisioned before 2026-10-05" table lists what an older board
   needs.

## Known limitations / deliberately deferred

- **Login-required target pages:** Chromium runs `--incognito` (avoids "restore
  session" prompts after a hard power cut) — but that means no login session ever
  persists. Fine for a public/anonymous page; flagged during testing against a
  Grafana login page, user said not a concern for the actual target site.
- **Config-partition `fsck` on boot:** not configured. `/home/arduino` is the one
  place still taking real writes, so it's the one spot a hard power cut could still
  cause small-scale corruption. Explicitly deprioritized by the user — low
  likelihood, easy to add later if it ever becomes real.
- **Network flakiness during development:** this session's connection to the board
  (crossing inter-VLAN routing, not same-subnet) was unreliable on both the original
  Wi-Fi IP and a later Ethernet IP — bursty outages, high packet loss specifically
  on sustained TCP/SSH. Root-caused to the network path itself, not the board or any
  of our changes. Not urgent, but relevant if remote SSH management of these boards
  is part of the ongoing plan.
- **Power-cut test of the Wi-Fi fix still pending.** The fixes in item 9 were
  verified across a clean reboot; a Wi-Fi change followed within seconds by a real
  power cut hasn't been re-tested yet.

## Repo contents

- `provision-kiosk.sh` — run once per new board (see `README.md` for usage).
- `README.md` — operator-facing docs: hardware, one-time App Lab setup, running the
  script, full architecture explanation, and the maintenance procedure for patching
  an already-provisioned board.
- `screenshots/` — client-demo images, **not committed to git** (`.gitignore`'d) —
  some show internal details (an internal Grafana URL/version, a real nearby Wi-Fi
  network name). Review before sending anything external.
- This file.

## Git history

- `c87441d` — initial commit: `provision-kiosk.sh` + `README.md`.
- `84d6fc4` — Wi-Fi network changing feature.
- `5ab18fa` — App Lab autostart fix.
- `6204717` — Wi-Fi changes persist across reboots; passworded-connect fix.
- `b968f37` — README rewritten as installation guide + architecture reference.
- `a9b55bf` — light-locker disabled; stay-awake audit documented.
- `6518d24` — install-without-SSH path; repo made public on GitHub.
- `0b94788` — Ctrl+Alt+S `override` fix.
- `dfe0811` — App Lab terminal + GitHub download made the default install path.
- Chromium profile-lock, fsync-on-save and Wi-Fi priority fixes (2026-10-05).
- `xfce4-power-manager` hidden (2026-12-23). Stock image build `20261109-806` includes it, and it turned
  DPMS back on at login (screen off after 15 minutes). Found on `GOLFCOURSEMONITOR3`;
  after the fix and a restart, `xset q` reports DPMS disabled.
- Kiosk always starts on the site (2026-12-24). `mode` persists on `/home`, so a board
  restarted with the settings screen open came back to settings. Found on
  `GOLFCOURSEMONITOR6`. `kiosk-chromium.sh` now resets `mode` once per login.

Public on GitHub: <https://github.com/Scritch-Labs/Arduino-Uno-Q-Kiosk> (branch `master`).
The install-without-SSH one-liner in the README downloads the script straight from
there, so `provision-kiosk.sh` must never contain secrets. Originally hosted on a
LAN-only Gitea server.

## If you're picking this back up

The system is done and working. The two realistic next steps are:

1. **Physical deployment:** move off the computer's USB tether onto the Anker hub
   (monitor + wall power + Ethernet) at the real install location, if not already
   done.
2. **Fleet rollout:** run `provision-kiosk.sh` against each new board. Do the first
   one as a deliberate dry run and actually click through the whole client-facing
   flow (URL change, Wi-Fi change) before trusting the rest of the fleet to it
   unattended — see the limitation above.

Nothing about the *design* needs revisiting unless a new requirement shows up
(the Pi-vs-Uno-Q choice, the iframe-vs-top-level-navigation decision, the
overlayroot/`recurse=0` config, and the Wi-Fi feature's scan-and-list/privilege
design are all settled and verified — don't re-litigate them without a new reason).

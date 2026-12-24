# Uno Q Web Kiosk

A "deploy and forget" web kiosk. A monitor shows one web page, full screen, forever.
The client can change which page it shows, and which Wi-Fi network it uses, from a
keyboard and mouse — with no SSH, no terminal, no address bar, and no way to wander
off into the rest of the system. It survives being switched off at the breaker.

Built on the **Arduino UNO Q** (Debian 13 "trixie" on its Qualcomm QRB2210 Linux side)
and an **Anker 543 USB-C hub**, provisioned by a single script.

<p align="center">
  <img src="docs/images/settings.png" width="720" alt="The kiosk settings screen: a Website URL field, a Save &amp; Return to Site button, and a Change Wi-Fi Network link">
  <br><sub>The settings screen the client sees after pressing <b>Ctrl+Alt+S</b>.</sub>
</p>

**Contents**

- [Part 1 — Installation](#part-1--installation)
  - [What you need](#what-you-need)
  - [Step 1: Prepare the board with Arduino App Lab](#step-1-prepare-the-board-with-arduino-app-lab)
  - [Step 2: Run the provisioning script](#step-2-run-the-provisioning-script)
  - [Step 3: Verify the kiosk](#step-3-verify-the-kiosk)
  - [Step 4: Install on site](#step-4-install-on-site)
  - [Using the kiosk (client guide)](#using-the-kiosk-client-guide)
- [Part 2 — Architecture](#part-2--architecture)
  - [Overview](#overview)
  - [Boot sequence](#boot-sequence)
  - [Display loop and settings mode](#display-loop-and-settings-mode)
  - [The settings server](#the-settings-server)
  - [Changing Wi-Fi and the privilege boundary](#changing-wi-fi-and-the-privilege-boundary)
  - [Power-cut resilience](#power-cut-resilience)
  - [Design decisions](#design-decisions)
  - [Maintaining an already-provisioned board](#maintaining-an-already-provisioned-board)
  - [Known limitations](#known-limitations)
  - [File layout](#file-layout)

---

# Part 1 — Installation

## What you need

| Item | Notes |
|---|---|
| **Arduino UNO Q, 4GB RAM / 32GB eMMC** | The 2GB variant works but leaves little headroom once Chromium, Debian and the settings server are all running. |
| **Anker 543 USB-C hub (6-in-1)** | Plugs into the board's single USB-C port (DisplayPort Alt Mode + Power Delivery). Provides HDMI out, 2× USB-A, Gigabit Ethernet and power-in. |
| USB-C wall charger (PD) | Powers the board *through* the hub's PD-IN port. |
| HDMI monitor + cable | 4K@30Hz max through the hub — fine for a dashboard or static page. |
| USB keyboard + mouse | Only needed when changing settings; can be unplugged during normal display. |
| A computer (Windows/Mac/Linux) | Runs Arduino App Lab for the one-time setup and install. |
| USB-C data cable | Computer ↔ board, for the App Lab step only. |

This is how everything connects once it's installed:

```mermaid
flowchart LR
    wall["USB-C PD<br/>wall charger"] -->|PD-IN| hub
    subgraph hub["Anker 543 hub"]
        direction TB
        h1[HDMI]
        h2[USB-A ×2]
        h3[Ethernet]
    end
    hub <-->|"one USB-C cable<br/>(display + data + power)"| board["Arduino UNO Q<br/>4GB / 32GB"]
    h1 --> monitor["Monitor"]
    h2 --> kbm["Keyboard + mouse<br/>(only when changing settings)"]
    h3 --> lan["Network<br/>(or use Wi-Fi)"]
```

## Step 1: Prepare the board with Arduino App Lab

Do this once per board. It needs Arduino App Lab on a computer and a USB-C data cable
to the board.

1. **Install [Arduino App Lab](https://www.arduino.cc/en/software/#arduino-app-lab)**
   on your computer.
   *Linux only:* you may need to add udev rules for the board before App Lab can see it.
2. **Connect the UNO Q to your computer** with a USB-C data cable. Connect only one
   board at a time, so App Lab can't open a different one.
3. **Flash the board only if it needs it.** A new board already has the Arduino image on
   it, and an older image is fine because Step 2 updates it. Flash the latest stock
   image from App Lab (or with `arduino-flasher-cli flash latest`) only if:
   - the board has been used before and you want a clean start,
   - an install failed partway, or
   - the kiosk is already installed and you want to redo the setup.

   Before first setup the login is `arduino` / `arduino`.
4. **Run App Lab's first-boot wizard:**
   - Join the board to Wi-Fi (or plug in Ethernet later — either works).
   - **Set a real password** for the `arduino` user. Store it in your password
     manager, not in this repo. The install script asks for it in Step 2.
   - Optionally give the board a distinct hostname (e.g. `GOLFCOURSEMONITOR2`). This helps
     once you have more than one.

### If the setup wizard doesn't appear

App Lab only shows the wizard for a board that hasn't been set up yet. Each board
remembers this itself, and App Lab also reopens the last board you used.

- **App Lab is showing a different board.** Unplug the other board, or click **Switch
  board** and pick the new one. The wizard should then appear.
- **The board has already been set up.** You don't need to flash it. Open App Lab's
  terminal (the **>_** icon, bottom-left) and set the same things there:

  ```bash
  arduino-app-cli system set-name GOLFCOURSEMONITOR2
  passwd
  sudo nmcli device wifi connect "Your Wi-Fi" --ask
  arduino-app-cli system network-mode enable
  ```

  `passwd` asks for the current password first, which is `arduino` if it was never
  changed. `--ask` makes `nmcli` prompt for the Wi-Fi password.

  The last command turns on SSH, which the wizard normally does when you set the
  password. It asks for the board's password. The kiosk works without SSH, but you
  can't check or fix the board remotely if it's off.

> [!IMPORTANT]
> Set the name and password and turn on SSH **before** installing the kiosk. Afterwards
> the system is read-only, so any of these changed in the terminal are lost at the next
> restart.
> Wi-Fi and the URL can still be changed at any time with **Ctrl+Alt+S**.

## Step 2: Run the provisioning script

[`provision-kiosk.sh`](provision-kiosk.sh) does everything else in one run: it
installs packages, writes the kiosk files, and sets up the autostart entries, the
settings hotkey, autologin, the systemd services, the Wi-Fi helper and the read-only
root. Then it reboots into a working kiosk. You run it from App Lab's built-in
terminal, and it downloads itself from this repository — no SSH or file copying.

1. **Open App Lab's terminal:** with the board connected, click the **>_** icon in the
   bottom-left corner of App Lab. It opens a command prompt on the board itself
   (over USB, or over the network if App Lab connected that way, in which case it
   asks for the password from Step 1).
2. **Update the board's system software.** The board needs internet access for this.
   Paste this line, press Enter, and type the board's password from Step 1 when `sudo`
   asks (nothing appears on screen while you type; that's normal):

   ```bash
   sudo apt-get update && sudo apt-get upgrade --with-new-pkgs -y && sudo reboot
   ```

   The board reboots when it's done, which closes the terminal. Wait for it to come
   back, then open the terminal again. If the update stops with an error, the board
   won't reboot; fix that before going on.

   - **Do this before installing the kiosk, and don't skip the reboot.** The install
     sets up power-cut protection for the kernel that's running at the time, so a new
     kernel has to be running first. Updates made after the install are lost on reboot.
   - This is quicker than App Lab's own board update, which also downloads Docker
     images for Arduino apps. The kiosk doesn't use them.
3. **Paste this one line**, replacing the last part with the page the kiosk should
   show, and press Enter. The URL must start with `http://` or `https://`, and keep
   the quotes around it.

   ```bash
   cd /home/arduino && curl -fsSL https://raw.githubusercontent.com/Scritch-Labs/Arduino-Uno-Q-Kiosk/master/provision-kiosk.sh -o kiosk.sh && bash kiosk.sh "https://the-client-url-goes-here"
   ```

   Don't know the final page yet? Use any working address (e.g. `https://example.com`)
   and change it later with **Ctrl+Alt+S**.
4. **Enter the board's password when `sudo` asks.** Nothing appears on screen while you
   type; that's normal. If it says `curl: command not found`, run
   `sudo apt-get install -y curl` first, then the line above again.
5. **Wait for it to reboot.** It prints a series of `==>` steps (package installs take
   the longest), then `Provisioning complete. Rebooting...`. The terminal disconnects
   at that point; the board restarts straight into the kiosk.

> [!IMPORTANT]
> Run the script **once per board, on one that has never had the kiosk installed.** Its last step turns the root
> filesystem read-only. After that, changes to anything outside `/home/arduino` need
> the procedure in [Maintaining an already-provisioned board](#maintaining-an-already-provisioned-board).
> If you need to start over, reflash the board (Step 1) and run the script again.

### If the download fails with `curl: (23)`

`curl: (23) client returned ERROR on write` means curl reached GitHub but couldn't save
the script on the board. Nothing has been installed at that point, so it's safe to try
again.

- **The usual cause is that the terminal is in a folder you can't write to.** This has
  happened on a real board, and is common with `adb shell`. The command above starts with `cd /home/arduino` to avoid it, so make
  sure you copied that part too.
- **If it still fails,** run this:

  ```bash
  whoami; df -h / /home/arduino; ls -la /home/arduino/kiosk.sh
  ```

  - `whoami` should say `arduino`. If it says `root`, run `su - arduino` before
    installing.
  - If either disk is at 100%, free some space with `sudo apt-get clean`.
  - If `kiosk.sh` exists and belongs to `root`, delete it with
    `sudo rm /home/arduino/kiosk.sh`.

### Other ways to run it

The same one-line command works from any shell on the board:

- **Over SSH**, from your own computer: `ssh arduino@<board-ip-or-hostname>`, then
  paste the command. App Lab turns SSH on during the first-boot wizard. If the
  connection is refused, SSH is off: see
  [If the setup wizard doesn't appear](#if-the-setup-wizard-doesnt-appear).
- **On the board's own desktop**, with a monitor, keyboard and mouse on the hub: open
  the Applications menu → **System** → **Terminal Emulator** and paste the command.
  Handy if no computer is to hand.
- **Without internet access to GitHub**, copy the script over instead:
  `scp provision-kiosk.sh arduino@<board-ip-or-hostname>:~/`, then
  `bash provision-kiosk.sh "https://the-client-url-goes-here"` on the board.

## Step 3: Verify the kiosk

With a monitor, keyboard and mouse connected, work through this checklist after the
reboot:

- [ ] The board boots straight to the client's page, full screen, with no login
      prompt and no App Lab window.
- [ ] The screen is still on after 20 minutes without touching anything.
- [ ] The mouse cursor disappears after about a second of not moving.
- [ ] **Ctrl+Alt+S** opens the settings screen.
- [ ] Pulling the power while the settings screen is open brings the kiosk back on the page.
- [ ] Changing the URL and clicking **Save & Return to Site** shows the new page.
- [ ] **Change Wi-Fi Network** lists nearby networks, and **Back to Settings** returns.
- [ ] After pulling the power and plugging it back in, the kiosk comes back on the
      page you last saved.

Optionally, check the internals over SSH:

```bash
findmnt /              # should show: overlayroot ... overlay
findmnt /home/arduino  # should show: /dev/mmcblk0p69 ... ext4
systemctl is-active kiosk-server.service   # active
DISPLAY=:0 xset q | grep "DPMS is"         # DPMS is Disabled
cat ~/kiosk/config.json                    # {"url": "..."}
```

## Step 4: Install on site

1. Power the board down and disconnect it from your computer.
2. Plug the **Anker hub** into the board's USB-C port.
3. Connect the monitor (HDMI), Ethernet if you're using it, and keyboard/mouse.
4. Plug the **USB-C wall charger into the hub's PD-IN port.** The board powers up and
   boots straight into the kiosk.
5. If the site uses a different Wi-Fi network than the one set up in Step 1, change it
   on the spot with [Change the Wi-Fi network](#change-the-wi-fi-network) below.
6. **If the display is a TV rather than a monitor**, turn off its own "Auto Power Off",
   "Eco" or "Sleep timer" setting in the TV's menu. Many TVs switch themselves off
   after about 4 hours without a remote button press, even while showing a picture.
   The kiosk keeps its signal on at all times, but it can't override the TV's settings.

It's fine for the client to turn the kiosk off at the breaker or pull the plug. It's
designed for that (see [Power-cut resilience](#power-cut-resilience)).

## Using the kiosk (client guide)

Everything the client can do starts from **Ctrl+Alt+S**. They never see a browser,
desktop, or terminal.

### Change the displayed page

1. Plug in a keyboard and mouse.
2. Press **Ctrl+Alt+S**. The settings screen opens.
3. Replace the address in **Website URL** (it must start with `https://` or `http://`).
4. Click **Save & Return to Site**. The kiosk switches to the new page on its own.

### Change the Wi-Fi network

1. Press **Ctrl+Alt+S**, then click **Change Wi-Fi Network**.
2. Pick the network from the list. Networks are sorted by signal strength, and 🔒
   marks ones that need a password. The network the kiosk is on now is shown at the
   top.
3. Enter the password (if asked) and click **Connect**.
4. On success the kiosk returns to the page after a few seconds, or right away with
   **Continue Now**. On failure it shows the reason and a **Try Again** button, and
   the current connection is left alone.

The new network is remembered across reboots and power cuts.

<table>
  <tr>
    <td width="50%"><img src="docs/images/wifi-list.png" alt="Wi-Fi Networks screen listing nearby networks by signal strength, with a form to connect to a different or hidden network"></td>
    <td width="50%"><img src="docs/images/wifi-password.png" alt="Password prompt for the selected network with Connect and Cancel"></td>
  </tr>
  <tr>
    <td align="center"><sub>1. Pick a network</sub></td>
    <td align="center"><sub>2. Enter its password</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/wifi-connected.png" alt="Connected confirmation with a Continue Now button"></td>
    <td width="50%"><img src="docs/images/wifi-failed.png" alt="Connection failed screen showing the error with Try Again and Back to Settings buttons"></td>
  </tr>
  <tr>
    <td align="center"><sub>3a. Connected — returns to the page automatically</sub></td>
    <td align="center"><sub>3b. Failed — shows why, nothing changed</sub></td>
  </tr>
</table>

**Network not in the list?** Type its name (and password) in **Connect to a different
or hidden network**. Only tick **This network is hidden** if the network really doesn't
broadcast its name. Leave it unticked for a normal network you're just typing by hand.

---

# Part 2 — Architecture

## Overview

The kiosk is a small set of cooperating pieces on a stock Debian desktop (XFCE +
lightdm). No custom kernel or image is involved.

```mermaid
flowchart TB
    subgraph session["XFCE session (autologin as arduino)"]
        wrapper["kiosk-chromium.sh<br/><i>restart loop</i>"] -->|launches| chromium["Chromium<br/>--kiosk --app=&lt;target&gt;"]
        hotkey["Ctrl+Alt+S<br/>XFCE shortcut"] --> toggle["toggle-settings.sh"]
        unclutter["unclutter-xfixes<br/><i>hides idle cursor</i>"]
    end

    subgraph state["/home/arduino/kiosk — persistent partition"]
        mode[("mode<br/>site | settings")]
        config[("config.json<br/>{url}")]
        wifisaved[("wifi-connections/<br/>*.nmconnection")]
    end

    server["server.py<br/>kiosk-server.service<br/>127.0.0.1:8080 · runs as arduino"]
    helper["kiosk-wifi-connect.sh<br/>root-owned · via sudoers"]
    nm["NetworkManager"]
    site(("Client's<br/>web page"))

    toggle -->|"writes 'settings'"| mode
    toggle -->|kills| chromium
    wrapper -->|reads on each relaunch| mode
    wrapper -->|reads on each relaunch| config
    chromium -->|"mode = site"| site
    chromium -->|"mode = settings"| server
    server -->|writes| config
    server -->|"writes 'site', kills Chromium"| mode
    server -->|"sudo -n (JSON on stdin)"| helper
    helper --> nm
    helper -->|copies profile| wifisaved
```

The main idea: **killing Chromium is how the kiosk switches pages.** Nothing
talks to the browser directly. Every change goes like this:

1. Write the new state to a file.
2. Kill Chromium.
3. The restart loop relaunches it and reads the files again.

This keeps each piece simple and means a Chromium crash recovers the same way a URL
change does.

## Boot sequence

```mermaid
sequenceDiagram
    autonumber
    participant K as Kernel / initramfs
    participant S as systemd
    participant L as lightdm
    participant X as XFCE session
    participant C as Chromium

    K->>K: overlayroot mounts / as tmpfs overlay<br/>(/home/arduino stays real ext4)
    K->>S: start userspace
    S->>S: kiosk-wifi-restore.service copies saved<br/>Wi-Fi profiles back into /etc/NetworkManager
    S->>S: NetworkManager starts, joins the network
    S->>S: kiosk-server.service starts (127.0.0.1:8080)
    S->>L: display manager
    L->>X: autologin as arduino (no prompt)
    X->>X: autostart: unclutter, hotkey binding,<br/>App Lab, light-locker + power manager suppressed (Hidden=true)
    X->>C: autostart: kiosk-chromium.sh
    C->>C: mode = site → open config.json URL
```

## Display loop and settings mode

`kiosk-chromium.sh` is an endless loop. Each time round, it reads `mode`:

- **`site`**: it launches Chromium on the URL in `config.json`.
- **`settings`**: it launches Chromium on `http://localhost:8080/settings`.

When Chromium exits for any reason, the loop waits a second and launches it again.
Before each launch it deletes Chromium's profile lock (`~/.config/chromium/Singleton*`).
A power cut leaves that lock behind, and if it names a different hostname Chromium
stops on a "profile appears to be in use by another Chromium process on another
computer" dialog that would otherwise freeze the kiosk.
At login it also switches back to the site, so a power cut while the settings screen is
open doesn't leave the kiosk stuck there.
Before launching, it also turns off screen blanking and DPMS, so the monitor never goes
to sleep. Nothing else should turn them back on: XFCE's power manager and the stock
screen locker are both disabled (see below), and systemd is left at its default of
never suspending when idle.

```mermaid
sequenceDiagram
    actor U as Client
    participant T as toggle-settings.sh
    participant F as mode / config.json
    participant W as kiosk-chromium.sh
    participant C as Chromium
    participant S as server.py

    Note over W,C: Showing the site (mode = site)
    U->>T: Ctrl+Alt+S
    T->>F: mode = settings
    T->>C: pkill
    W->>F: read mode
    W->>C: launch --app=localhost:8080/settings
    C->>S: GET /settings
    U->>C: edit URL, click Save
    C->>S: POST /settings
    S->>F: config.json = new URL (atomic)<br/>mode = site
    S->>C: pkill
    W->>F: read mode + URL
    W->>C: launch --app=<new URL>
    Note over W,C: Showing the new site
```

Chromium runs with these flags:

- `--kiosk --app=<target>`: full screen, with no tabs, address bar or menus.
- `--incognito` and `--disable-session-crashed-bubble`: no "Restore pages?" prompt
  after a power cut.
- `--noerrdialogs --disable-infobars --disable-translate --no-first-run`: no popups
  on top of the page.

## The settings server

`server.py` is a single file that only uses the Python standard library (`http.server`),
so there's nothing to `pip install`. It runs as the `kiosk-server.service` systemd
unit, as the **unprivileged `arduino` user**, and listens on **`127.0.0.1:8080`
only**, so nothing on the network can reach it.

| Route | Method | What it does |
|---|---|---|
| `/settings` | GET | URL form, pre-filled with the current URL |
| `/settings` | POST | Validates `http(s)://`, writes `config.json` atomically, returns to site |
| `/wifi` | GET | Rescans and lists networks (strongest first, de-duplicated), shows current network |
| `/wifi/connect` | GET | Password step for the chosen network (skipped for open networks) |
| `/wifi/connect` | POST | Hands the attempt to the root helper; shows success or failure page |
| `/wifi/return-to-site` | GET | Sets `mode = site` and kills Chromium |
| anything else | GET | Redirects to `/settings` |

Every write is **atomic**. The server writes to a temp file in the same directory,
then `rename()`s it over the real file. A power cut mid-save leaves either the old
file or the new one, never a half-written one.

Every Wi-Fi network name (SSID) goes through `html.escape()` before it's shown. Anyone
in radio range can broadcast any network name, including `<script>` tags, so these
count as untrusted input.

## Changing Wi-Fi and the privilege boundary

Joining a network needs root, but the web server shouldn't run as root. The server
passes just that one step to a small root-owned helper script:

```mermaid
flowchart LR
    subgraph user["runs as arduino (unprivileged)"]
        server["server.py"]
    end
    subgraph root["runs as root"]
        helper["/usr/local/sbin/<br/>kiosk-wifi-connect.sh<br/><i>root:root 0700</i>"]
        nm["nmcli / NetworkManager"]
        etc[("/etc/NetworkManager/<br/>system-connections<br/><i>tmpfs — lost on reboot</i>")]
    end
    persist[("/home/arduino/kiosk/<br/>wifi-connections/<br/><i>persistent, 0700</i>")]
    restore["kiosk-wifi-restore.service<br/><i>at boot, before NetworkManager</i>"]

    server -->|"sudo -n helper<br/>{ssid, password, hidden} on stdin"| helper
    helper --> nm --> etc
    helper -->|"on success: copy profile"| persist
    persist -->|"next boot"| restore --> etc
```

- **Narrow grant.** `/etc/sudoers.d/kiosk-wifi` allows `arduino` to run exactly one
  command as root, with no password. The provisioning script checks the file with
  `visudo -c` before installing it.
- **The helper sits outside `/home/arduino` on purpose.** If it lived in a directory
  `arduino` owns, `arduino` could replace it and turn that single-command grant into
  full root access. Where it is now, `arduino` gets "Permission denied" trying to
  change or delete it (checked on real hardware).
- **The password goes in on stdin as JSON,** never on the server's or helper's command
  line or in any log.
- **The helper sets up the connection itself instead of using nmcli's shortcut.** For
  secured networks it runs `nmcli connection add` (new network) or
  `nmcli connection modify` (saved network), always setting `key-mgmt wpa-psk` and the
  `psk` explicitly, then runs `connection up`. The shortcut command
  `nmcli device wifi connect … password …` has bugs where it drops `key-mgmt`, both for
  hidden networks and when updating a saved network's password. Those bugs made the
  connection fail with the right password (`802-11-wireless-security.key-mgmt:
  property is missing`). Open networks still use the shortcut.
- **Attempts are capped at 45 seconds with `timeout`.** A wrong password makes
  NetworkManager retry for a long time, so without the limit the page could hang.
- **A failed attempt on a new network deletes the half-made profile.** The board
  stays on its previous connection.
- **Saved networks survive reboots.** NetworkManager stores profiles under `/etc`, which
  is wiped on every reboot (see below). So after a successful connect the helper copies
  the profile to `/home/arduino/kiosk/wifi-connections/`, and
  `kiosk-wifi-restore.service` copies it back before NetworkManager starts.
- **The saved copy is forced to disk before it counts.** The helper copies to a temp
  file, runs `sync` on it, then renames it into place. A plain copy left an empty
  profile behind when the power was cut within ~30 seconds of a Wi-Fi change (the
  filesystem had recorded the file but not yet written its contents), and
  NetworkManager ignores an empty profile. The restore step also skips empty files.
- **The network chosen last always wins.** After a successful connect, the helper
  gives that profile an `autoconnect-priority` one higher than any other saved Wi-Fi
  profile. Without this, every profile has priority 0 and NetworkManager prefers the
  most recently used one — but its "last used" times live under `/var/lib`, on the
  temporary root, so after each reboot they say the network from the original setup
  was used last. Whenever that network was still in range, the board went back to it.
  Older profiles stay saved as fallbacks.

## Power-cut resilience

The client switches the kiosk off at a breaker, so it never gets a clean shutdown.
To make that safe, **nothing on the system partition is ever written to after boot.**

```mermaid
flowchart TB
    subgraph emmc["eMMC"]
        rootpart[("Root partition (mmcblk0p68)<br/>mounted read-only at /media/root-ro")]
        homepart[("Home partition (mmcblk0p69)<br/>ext4, read-write")]
    end
    ram[("RAM (tmpfs)<br/>upper layer — discarded at power-off")]

    rootpart -- lower layer --> overlay["/  (overlayfs)<br/>logs, caches, temp, /etc changes"]
    ram -- upper layer --> overlay
    homepart --> home["/home/arduino<br/>config.json, mode,<br/>wifi-connections/"]
```

- **`/` is an overlay.** Debian's `overlayroot` package stacks a RAM-backed layer over
  the real root partition, which is mounted read-only. Logs, browser cache, and even
  `apt` installs and edits under `/etc` land in RAM and disappear at power-off. A power
  cut can't corrupt the system because the system isn't being written to.
- **`/home/arduino` is a separate real partition** on the stock image. It holds the
  only data that must survive a reboot: the URL, the mode flag, and saved Wi-Fi
  profiles. It's only written when the client saves something, and always atomically:
  write a temp file, force it to disk (`fsync`/`sync`), then rename it into place. A
  power cut mid-save leaves either the old file or the new one, never an empty one.
- **The important setting is `overlayroot="tmpfs:recurse=0"`** in
  `/etc/overlayroot.conf`. The default, `recurse=1`, would also put `/home/arduino`
  behind the RAM layer. Everything would look fine until the first reboot, when the
  client's saved URL would silently disappear.
- **The provisioning script turns on overlayroot as its very last step.** Every step
  before it is a normal write to a root that isn't read-only yet, so no special handling
  is needed during setup.

## Design decisions

**Why navigate straight to the client's page instead of embedding it (iframe)?**
The first design wrapped the client's site in a local page (an iframe) with a settings
gear icon on top. Most real sites send `X-Frame-Options` or CSP headers that stop
other pages from embedding them, so Chromium just showed "This page couldn't load".
Loading the site directly works with any site. The cost is that there's no on-screen
button, which is why settings are behind a keyboard shortcut instead.

**Why a provisioning script instead of cloning a finished board's eMMC?**

- Arduino's `arduino-flasher-cli` can only write its own stock image. It can't capture
  a customised board.
- People report kernel panics after copying one UNO Q's disk to another with `dd`.
- The partition table includes per-board partitions (`bdaddr`, `wlanaddr`) holding the
  Bluetooth and Wi-Fi MAC addresses. Copying those would give every board the same
  addresses.

A flash-then-script approach avoids all three problems.

**Why the UNO Q rather than a Raspberry Pi?**
The board was chosen for its Linux + microcontroller design. A Pi 4 or Pi 5 would also
run this software with small changes (it has HDMI built in, so no hub is needed), if
the microcontroller side is never needed.

**Why hide App Lab?** The stock image starts the Arduino App Lab desktop app, with a
welcome dialog, on every login. That would appear on top of the kiosk. The script adds
a per-user override (`~/.config/autostart/ArduinoAppLab.desktop` with `Hidden=true`)
so it never starts. This is an ordinary file in `/home/arduino`, so it doesn't need
any changes under `/etc`.

**Why hide light-locker?** The stock image also starts `light-locker`, a screen locker,
on every login. With the screensaver off it never fires, but if it ever did lock, an
unattended kiosk would sit on a password prompt until someone visited. The script hides
it with the same kind of override (`~/.config/autostart/light-locker.desktop` with
`Hidden=true`).

**Why hide xfce4-power-manager?** Newer stock images (seen on build `20261109-806`)
start it on login, at the same moment as the kiosk. It turns monitor power saving back on after `kiosk-chromium.sh` has
turned it off, so the screen goes dark after 15 minutes. The script hides it with the
same kind of override (`~/.config/autostart/xfce4-power-manager.desktop`).

## Maintaining an already-provisioned board

> [!WARNING]
> Once the board is provisioned, `/` is temporary. `apt-get install`, edits under
> `/etc`, new files in `/usr/local` and so on **look** like they worked, but they only
> exist in RAM and **disappear on the next reboot.** Only changes under `/home/arduino`
> are kept.

Changes under `/home/arduino` (e.g. editing `~/kiosk/server.py`) persist normally.
Restart the service afterwards with `sudo systemctl restart kiosk-server`.

**To get a terminal without a computer,** connect a monitor and keyboard and press
**Ctrl+Alt+F2** (some keyboards also need **Fn**). Log in as `arduino` with the board's
password. When you're done, type `exit`, then press **Ctrl+Alt+F7** to go back to the
kiosk, which keeps running in the meantime. Always type `exit` first: otherwise anyone at
the keyboard has an open terminal.

To make a **permanent** change anywhere else, write to the real root partition
directly:

```bash
sudo mount -o remount,rw /media/root-ro

# Editing a file: edit it under /media/root-ro, e.g.
sudo nano /media/root-ro/etc/overlayroot.conf

# Installing a package: chroot in. /etc/resolv.conf must be bind-mounted too — the
# real disk's own copy is an empty stub; live DNS settings only exist in the overlay.
sudo mount --bind /dev  /media/root-ro/dev
sudo mount --bind /proc /media/root-ro/proc
sudo mount --bind /sys  /media/root-ro/sys
sudo mount --bind /run  /media/root-ro/run
sudo mount --bind /etc/resolv.conf /media/root-ro/etc/resolv.conf
sudo chroot /media/root-ro apt-get update
sudo chroot /media/root-ro apt-get install -y <package>
sudo umount -l /media/root-ro/dev /media/root-ro/proc /media/root-ro/sys \
               /media/root-ro/run /media/root-ro/etc/resolv.conf

# Always finish with:
sudo mount -o remount,ro /media/root-ro
sudo reboot   # then re-check the change actually survived
```

**Turning on SSH after the install:** `arduino-app-cli system network-mode enable` works
straight away but is lost at the next restart. To keep it on, run this as well:

```bash
sudo mount -o remount,rw /media/root-ro
sudo systemctl --root=/media/root-ro enable ssh.service avahi-daemon.service
sudo mount -o remount,ro /media/root-ro
```

**Always reboot and check the file again.** The live view can show your change even
when it only exists in RAM.

**One exception:** a completely *new* file written to `/media/root-ro` shows up in the
live system straight away, with no reboot. Overlayfs falls through to the real disk
for anything the RAM layer hasn't touched. Changing or deleting a file that already
exists still needs a reboot to confirm.

The files under `/` that are most likely to need changes are
`/usr/local/sbin/kiosk-wifi-*.sh`, `/etc/sudoers.d/kiosk-wifi`, the systemd units and
the lightdm config. When editing anything in `sudoers.d`, check it with
`sudo visudo -c -f <file>` before putting it in place. A broken sudoers file can break
`sudo` for the whole system.

### Boards provisioned before 2026-10-05

Boards set up with an older copy of the script are missing these fixes. Either reflash
and reinstall, or patch them in place:

| Problem | Fix | Where it lives |
|---|---|---|
| Ctrl+Alt+S does nothing | Add `<property name="override" type="bool" value="true"/>` inside `commands/custom` | `~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml` (persistent) |
| Chromium stuck on "profile appears to be in use … on another computer" | Delete `~/.config/chromium/Singleton{Lock,Socket,Cookie}` before each launch | `~/kiosk/kiosk-chromium.sh` (persistent) |
| URL lost after a power cut right after Save | `fsync` before the rename in `atomic_write` | `~/kiosk/server.py` (persistent; restart `kiosk-server`) |
| Wi-Fi change lost after reboot | `sync` + rename when saving the profile, priority bump, skip empty files on restore | `/usr/local/sbin/kiosk-wifi-{connect,restore}.sh` (root disk — use the procedure above) |

Boards set up before 2026-12-24 may also be missing these. Restart the board after
making the change:

| Problem | Fix | Where it lives |
|---|---|---|
| Board restarts to the settings screen if power was cut while it was open | Add `echo site > "$MODE"` on its own line just above `while true; do` | `~/kiosk/kiosk-chromium.sh` (persistent) |
| Screen turns off after 15 minutes | Create the file with two lines: `[Desktop Entry]` and `Hidden=true` | `~/.config/autostart/xfce4-power-manager.desktop` (persistent) |

Take the current versions of these files from `provision-kiosk.sh`. After patching
the Wi-Fi helpers, delete any 0-byte files in `~/kiosk/wifi-connections/` (as root)
and redo the Wi-Fi change once so the chosen network gets its priority.

## Known limitations

- **Pages that need a login.** Chromium runs `--incognito`, so logins don't persist.
  Every restart (URL change, crash, reboot) goes back to the login screen. Fine for
  public pages. If a target needs a login, either enable anonymous/public access on
  that service, or remove `--incognito` from `kiosk-chromium.sh`. The Chromium profile
  would then persist in `/home/arduino`, at the cost of possible "Restore pages?"
  prompts after power cuts.
- **The home partition isn't checked at boot (no `fsck`).** `/home/arduino` is the only
  place still written to, so it's the only place a badly timed power cut could do
  damage. Atomic writes make this unlikely, and a boot-time check hasn't been needed.
- **The Wi-Fi password is briefly visible to other processes.** While `nmcli` runs, the
  password is on its command line, so something like `ps` on the board could see it for
  a moment. This is accepted because the boards have no other user accounts.
- **New boards still deserve a supervised first run.** The script has now been run
  from start to finish on a freshly flashed second board, which surfaced and fixed
  several bugs (see [Boards provisioned before 2026-10-05](#boards-provisioned-before-2026-10-05)).
  Work through the [verification checklist](#step-3-verify-the-kiosk) on each new
  board, including a Wi-Fi change followed by a power cut.

## File layout

```
provision-kiosk.sh      # run once per board
README.md               # this file
PROJECT-LOG.md          # development history and decision log
docs/images/            # screenshots used in this README
```

What the script installs on the board:

```
/home/arduino/kiosk/                          # persistent partition
  server.py                                   # settings server (127.0.0.1:8080)
  kiosk-chromium.sh                           # Chromium restart loop
  toggle-settings.sh                          # Ctrl+Alt+S target
  config.json                                 # {"url": "..."}
  mode                                        # "site" | "settings"
  wifi-connections/                           # saved Wi-Fi profiles (0700)
/home/arduino/.config/autostart/
  kiosk-chromium.desktop
  unclutter.desktop
  ArduinoAppLab.desktop                       # Hidden=true (suppresses stock App Lab)
  light-locker.desktop                        # Hidden=true (suppresses stock screen locker)
  xfce4-power-manager.desktop                 # Hidden=true (would turn the screen off after 15 min)
/home/arduino/.config/xfce4/xfconf/xfce-perchannel-xml/
  xfce4-keyboard-shortcuts.xml                # Ctrl+Alt+S binding

/etc/lightdm/lightdm.conf.d/50-autologin.conf # system partition (read-only after provisioning)
/etc/systemd/system/kiosk-server.service
/etc/systemd/system/kiosk-wifi-restore.service
/etc/overlayroot.conf                         # overlayroot="tmpfs:recurse=0"
/etc/sudoers.d/kiosk-wifi                     # one NOPASSWD command
/usr/local/sbin/kiosk-wifi-connect.sh         # root:root 0700
/usr/local/sbin/kiosk-wifi-restore.sh         # root:root 0700
```

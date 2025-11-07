# Note

> This wiki is currently in development; not all of the information listed here may be correct. It's best to double-check everything.

# Eggdrop + Service Bot — Installation & Configuration Guide

> This guide covers installing Eggdrop (the IRC bot), required dependencies, building from source (Linux/Debian/Ubuntu), and installing the **Service** script (service.tcl).  
> It assumes you have shell access to a Unix-like system where you can install packages and run background services.

---

## Quick summary (TL;DR)

1. Install build and Tcl runtime/dev packages (Debian/Ubuntu example shown below).  
2. Download and compile Eggdrop (or `apt install eggdrop` where available).  
3. Create an `eggdrop` user, copy the sample config, and edit `eggdrop.conf`.  
4. Put the Service script inside `scripts/service/` and add `source scripts/service/service.tcl` to `eggdrop.conf`.  
5. Start Eggdrop (foreground for testing), confirm the Service script loaded, then daemonize.

---

## 1) Requirements / Prerequisites

On Debian/Ubuntu, the important packages are:

- `build-essential` (compiler, make, etc.)  
- `tcl-dev` or `tcl8.6-dev` (Tcl development headers)  
- `tcllib` (Tcl library — used by many scripts, including `inifile`)  
- `zlib1g-dev`, `libssl-dev` (optional/depending on build options)  
- `git` (for cloning the Service repository)

(Depending on your distro, the package names may vary — on RPM-based systems, use `dnf`/`yum` equivalents.)

### Example (Debian / Ubuntu)
```sh
sudo apt update
sudo apt install -y build-essential git tcl-dev tcl8.6-dev tcllib zlib1g-dev libssl-dev
```
If `tcl-dev` doesn't exist, try `tcl8.6-dev` (or the distro's Tcl dev package).

---

## 2) Install Eggdrop (compile from source — recommended for the latest)

1. Download the tarball (replace `X.Y.Z` with the release you want) or use the official site / GitHub:
```sh
wget https://example.com/eggdrop-X.Y.Z.tar.gz
tar xzf eggdrop-X.Y.Z.tar.gz
cd eggdrop-X.Y.Z
```
2. Configure and build:
```sh
./configure
make
# optionally run 'make test'
sudo make install   # or install into a custom prefix
```
3. After compiling, you'll have an `eggdrop` binary (or it will be installed to `/usr/local/bin/eggdrop`).

Notes: the exact `configure` options and dependencies vary by version; check the upstream INSTALL/README for details.

If your distro packages `eggdrop`, you can use:
```sh
sudo apt install eggdrop
```
But packaged versions can be behind the latest source release.

---

## 3) Create an Eggdrop user and basic config

It's safer to run Eggdrop as a dedicated user (not root):

```sh
sudo adduser --system --group --home /var/lib/eggdrop eggdrop
sudo mkdir -p /var/lib/eggdrop/scripts
sudo chown -R eggdrop:eggdrop /var/lib/eggdrop
```

Copy the example config that comes with the source (`eggdrop.conf.example` or `eggdrop.conf`) into the bot's home:
```sh
cd /path/to/eggdrop/source
sudo -u eggdrop cp -a eggdrop.conf /var/lib/eggdrop/eggdrop.conf
```

Edit `/var/lib/eggdrop/eggdrop.conf` and set:
* `set nick` — bot nickname  
* `set altnick` — alternate nick(s)  
* `set channels` — channels to autojoin (or start empty)  
* `set script` — ensure it points to your `scripts/service/service.tcl` later

Also, ensure the `scripts` path in the config matches where you'll place the Service script.

---

## 4) Install Service bot into Eggdrop's `scripts/` directory

From inside your Eggdrop `scripts/` directory (commonly `/var/lib/eggdrop/scripts/`):

```sh
cd /var/lib/eggdrop/scripts
sudo -u eggdrop git clone https://github.com/norrchr/service.git service
```

(Or download the zip from https://github.com/norrchr/service/archive/refs/heads/master.zip and extract into `scripts/service/`).

Then edit two configuration files found in `scripts/service/`:
- `service.conf` — general configuration (channels like `homechan`, `adminchan`, `helpchan`)  
- `service.ini` — module settings and commands (the service script will read both)

Minimal step: make sure `service.conf` / `service.ini` values for your home/admin/help channels are correct.

Finally, ensure the Eggdrop master config (`/var/lib/eggdrop/eggdrop.conf`) loads the service script. Add near the end:

```
# load Service bot
source scripts/service/service.tcl
```

Reload/restart your bot (see next section).

---

## 5) Start, test, and enable debug

**Run in foreground (test mode):**
```sh
cd /var/lib/eggdrop
./eggdrop -m
```
`-m` commonly prevents daemonizing and keeps the bot in the foreground so you can watch output; check `./eggdrop --help` for the binary on your system to confirm exact flags. For persistent runs, use your distro's service manager or start it detached. (If you built from source and `eggdrop --help` shows other debug options, use them.)  

If you prefer systemd, create a unit that runs the eggdrop binary as the `eggdrop` user and restarts on failure.

To see the service script output and errors, watch the eggdrop console when running in foreground, or check the log files the bot creates. If you need lower-level debugging (e.g., to diagnose crashes), run the binary under `strace -f` or attach `gdb` (advanced).  

---

## 6) Common troubleshooting notes

- **INI parsing / "char map list unbalanced" errors** — service reads `commands.ini` and `service.ini`. Ensure files are saved in UNIX LF line endings (not DOS CRLF). In `nano`, choose `^O` then `^M`? — better: convert with `dos2unix`:
```sh
sudo apt install dos2unix
dos2unix scripts/service/commands.ini
dos2unix scripts/service/service.ini
```
* **Tcl packages missing (e.g., `inifile` missing)** — install `tcllib` (Debian/Ubuntu) or the equivalent package on your distro. The Service script relies on the `inifile` package from `tcllib`.
* **"service::getconf" errors** — usually caused by load order: helper functions/config must be sourced before commands that call them. Ensure `service.tcl` sources helper files before `__commands.tcl`, or use the upstream layout. See the Service repo README/usage docs.
* **INI placeholders like `%%#ID` or `%%botnick%%`** — the Service loader expects `%%` markers escaped in the INI; if you edited files and introduced incorrect escaping, revert to the original lines or remove duplicate `%` signs. Use `grep -n "%%" scripts/service/commands.ini` to find problematic entries.
* **Line endings/file encoding** — convert back to UNIX LF using `dos2unix` if you accidentally saved as DOS/Mac format.

---

## 7) Updating Service

To update the Service scripts (if installed via git):

```sh
cd /var/lib/eggdrop/scripts/service
sudo -u eggdrop git pull
# then restart or rehash the bot (reload scripts)
```

If you downloaded a zip, re-download and overwrite the folder (back up your configs first).

---

## 8) Useful references & resources

* Service (service.tcl) repository and README.  
* Eggdrop build/INSTALL notes (compile-from-source instructions).
* Debian/Ubuntu package info for `tcllib`.

---

## Appendix: Example minimal commands

```sh
# Debian quick install (prereqs)
`sudo apt update`
`sudo apt install -y build-essential git tcl-dev tcllib zlib1g-dev libssl-dev dos2unix`

# Build eggdrop (example)
`wget https://example.com/eggdrop-X.Y.Z.tar.gz`
`tar xzf eggdrop-X.Y.Z.tar.gz`
`cd eggdrop-X.Y.Z`
`./configure`
`make`
`sudo make install`

# Install Service into `scripts/`
`cd /var/lib/eggdrop/scripts`
`sudo -u eggdrop git clone https://github.com/norrchr/service.git service`

# Ensure config lines are correct, convert line endings if needed, `dos2unix scripts/service/commands.ini`, `scripts/service/service.ini`

# Run in foreground to watch for errors
cd /var/lib/eggdrop
./eggdrop -m
```

---
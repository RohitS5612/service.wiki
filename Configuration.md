# Service Bot Configuration Guide

This page explains every configuration option in **service.conf** and **service.ini**, how they interact, and what should or should *never* be modified. Service Bot is designed with a strict permission and module system – correct configuration is important for stability.

---

# IMPORTANT WARNINGS

### Do **NOT** modify:

* `global_user_levels`
* `channel_user_levels`
* `chanflags` (any flags, permissions, or mappings)
* `CHANLEV` / bot flag permission strings (anything with +flags, -flags, aovf, nm, etc.)

Changing these will break permission logic, cause invalid CHANLEV calls to Q, or give the wrong users access.

Only modify the **safe user configuration areas** documented below.

---

# Files Overview

### **service.conf**

* Tcl-based configuration
* Defines internal arrays, behavior defaults, kick message templates, permissions, and system variables.
* Should only be modified where explicitly allowed.

### **service.ini**

* User-facing configuration
* Channel names, module enable/disable, skins, timers, kick messages, and per-module settings.

Both files must exist.

---

# service.conf — Detailed Explanation

## `fullpath`

```
variable fullpath "[pwd]/scripts/service/service.tcl"
```

Do not change unless Service is in a non-default folder.

---

## User Level Definitions

These control access to every command.

### `global_user_levels`

### `channel_user_levels`

**Do not modify these arrays or their internal permission strings.**

They define mappings such as:

* admin
* developer
* operator
* voice
* friend
* none/clear

These **must not be edited**.

---

## Auto-created Arrays

The bot ensures these exist. Do not edit manually:

* `onjoin`
* `whois`
* `saveops`
* `errorcount`
* `topic`
* `clonescan`
* `adduser`

---

# Kick Messages (Templates)

```
variable kickmsg
array set kickmsg {
    "protkick" "..."
    "userkick" "..."
    ...
}
```

You **may edit the text**, but:

* Do NOT delete keys
* Do NOT rename keys

### Placeholder variables (safe to use):

* `:channel:`
* `:nickname:`
* `:reason:`
* `:id:`
* `:badchan:`
* `:authname:`
* `:hostname:`
* `:clones:`
* many more

---

# Timing Settings (`bantime`, flood settings)

```
array set bantime {
    "modeprot" "120"
    "kickprot" "60"
    "spamscan" "5"
    "clonescan" "10"
    "default" "30"
}
```

These are safe to change.

Flood lock/massmodes can also be changed, but should be left alone unless you understand Eggdrop mode behavior.

---

# VIP & Welcome Settings

Examples:

```
variable vipskin "..."
variable vipmode "+"
variable welcomeskin "..."
```

These are safe to edit.

---

# Trigger Settings

```
variable trigger "$"
variable triggers { $ ! ? & * % ^ - + ~ }
```

**Safe to modify.**
## MAKE SURE TO KEEP A SPACE AFTER YOUR LAST TRIGGER

The primary trigger (**trigger**) should be a single character.

The list (**triggers**) defines all allowed triggers.

---

# CHANFLAG Definitions (Critical)

```
array set chanflags {
    "o" "service_ao auto-op"
    "v" "service_av auto-voice"
    ...
}
```

### **Do NOT modify these entries.**

They define the entire protection and moderation system.

Editing them will break:

* autovoice
* auto-op
* badwords
* clonescan
* protection
* VIP system
* antiadvertise
* badchan
* welcome
* topic protection

Leave them exactly as-is.

---

# service.ini — Detailed Explanation

This is the main **editable** file.

## `[core]` Section

```
homechan=#homechan
adminchan=#adminchan
helpchan=#helpchan
trigger=$
triggers=$ ! ? & * % ^ - + ~
```

### Safe to edit:

* homechan → main bot channel
* adminchan → operator/staff channel
* helpchan → location of service help
* trigger → main prefix
* triggers → list of all acceptable prefixes

All channels in this documentation are replaced with:

* `#homechan`
* `#adminchan`
* `#helpchan`

---

# `[modules]` — Module Control

```
core=1
whois=1
auth=1
authban=1
badchan=1
vip=1
chanlev=1
clonescan=1
flyby=1
broadcast=1
authname=1
```

1 = enabled
0 = disabled

Safe to toggle.

---

# `[whois]`

```
delay=5
```

Delay in seconds before WHOIS checks.

Safe to modify.

---

# Module Sections (authban, badchan, vip, welcome, netsplit)

All follow a similar structure:

### Example: `[authban]`

```
kickmsg=Your authname (:authname:) is banned...
bantime=120
```

You can edit:

* kickmsg text
* bantime

### Example: `[badchan]`

```
bantime=120
chanblock=authban badchan vip
```

Safe to edit text and bantime.
Do NOT edit the processing directives unless you understand internal logic.

---

# `[script]`

```
path=scripts/service/service.tcl
```

Do not modify unless relocating the folder.

---

# Random Kick Messages

Safe to edit everything:

```
[randomkickmsg]
1=You're outta here!
2=Don't get butthurt...
...
```

---

# Kick Message Templates

```
[kickmsg]
defaultreason=!rand_fromsection randomkickmsg || none specified
...
```

All text is safe to modify.
Keys **must stay the same**.

---

# VIP Configuration

Safe to edit:

```
skin=
mode=
dynamicmode=
chanmode=
```

---

# Welcome Message

```
[welcome]
skin=[:channel: :date: ...]
```

Safe to change formatting.

---

# Netsplit Settings

```
start=...
end=...
```

Safe to edit.

---

# Summary of What You *Can* Safely Edit

### Safe:

* Channels (homechan/adminchan/helpchan)
* Kick message text
* Random messages
* Welcome/VIP skins
* Triggers
* Module enable/disable flags
* Bantimes
* WHOIS delay

### Not Safe:

* `CHANLEV` permission arrays
* Permission flags
* chanflags array
* Internal Tcl control arrays
* Function routing entries (processchannel, processauthname)

---

# Final Notes

Have caution when editing. Small mistakes in `.conf` can **break the entire bot.**
When unsure, ask in **#r0t3n** on **Quakenet** or open an issue on the repository.
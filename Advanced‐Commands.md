# Advanced Command Wiki

Welcome to the *real* showcase of Raganork-MD's most innovative, automation-driven, and group-focused features. These commands are not just rare—they solve real admin pain points and automate WhatsApp like never before.

---

## ⚙️ Handler (prefix) configuration

Raganork-MD supports configurable command prefixes (a.k.a. *handlers*). This controls what characters must appear before a command like `ping`.

### Environment variables

- `HANDLERS`
	- Set the allowed prefix character(s) or prefix string.
	- Examples: `.` `!` `a` `😹` `\` `|` `!.` `!😹`
- `MULTI_HANDLERS`
	- When `true`, commands can be used **with or without** a prefix.
	- When `false`, a prefix is **required**.

### Common setups

#### 1) Single handler character

If `HANDLERS=!`:

- `MULTI_HANDLERS=false` → `!ping` ✅, `ping` ❌
- `MULTI_HANDLERS=true`  → `!ping` ✅, `ping` ✅

#### 2) Multiple handler characters

Put multiple prefix characters next to each other in `HANDLERS`.

Example: `HANDLERS=!.😹` or `HANDLERS=a!`

- `MULTI_HANDLERS=false` → `.ping` ✅, `!ping` ✅, `😹ping` ✅, `ping` ❌
- `MULTI_HANDLERS=true`  → `.ping` ✅, `!ping` ✅, `😹ping` ✅, `ping` ✅

With `HANDLERS=a!`:
- `MULTI_HANDLERS=false` → `aping` ✅, `!ping` ✅, `ping` ❌
- `MULTI_HANDLERS=true`  → `aping` ✅, `!ping` ✅, `ping` ✅

This also works for “weird” but valid prefixes like `HANDLERS=\` or `HANDLERS=|`.

#### 3) Multi-character prefix string

If you want a *string* prefix like `..ping` or `##ping`, repeat the first character twice.

Examples:

- `HANDLERS=..` → requires `..ping`
- `HANDLERS=##` → requires `##ping`

With `MULTI_HANDLERS=true`, the whole string prefix becomes optional (so both `..ping` and `ping` will match).

### Notes (important)

- In `.env` / `config.env`, special characters are safest when wrapped in quotes:
	- `HANDLERS="😹"`
	- `HANDLERS="\\"` (backslash)
	- `HANDLERS="|"`
- Avoid using commas as “separators” unless you genuinely want comma to be a prefix too.
	- `HANDLERS=!,😹` will treat `,` as a valid handler, meaning `,ping` will also work.

---

## 🕒 Schedule Anything

### **schedule** — Schedule Any Message for Later
_Schedule any message (text, media, sticker, etc) to be sent to any chat or group at a specific time._
```
.schedule <jid> <time>
```
- **Reply to any message** and use `.schedule` to send it later. Supports natural time formats (e.g., `2h30m`, `14:30`, `1d`).
- Example: `.schedule 919876543210@s.whatsapp.net 2h`

---

## 🤖 Group Automation

### **automute / autounmute** — Auto-Mute/Unmute Groups
_Automatically mute or unmute a group at scheduled times (e.g., for night mode, school hours)._ 
```
.automute 22 00
.autounmute 06 00
.automute off
```
- Works on IST, admin-only, and survives restarts.

### **getmute** — See All Scheduled Mutes/Unmutes
_Lists all groups with their mute/unmute schedules._

---

## 👋 Welcome & Goodbye, Supercharged

### **welcome / goodbye** — Custom Join/Leave Messages
_Set rich, dynamic welcome/goodbye messages with variables like $mention, $group, $pp._
```
.welcome Hey $mention, welcome to $group!
.goodbye Bye $mention, thanks for being part of $group!
.welcome on/off | .goodbye on/off
.welcome get | .goodbye get
```
- Supports preview, test, and per-group customization.

---

## 🔇 Auto Message View & Anti-Delete

### **vv** — Anti View Once
_See any "view once" media as many times as you want._
```
.vv (reply to a view once message)
```

### **stealth** — Read Messages Without Blue Ticks
_Read the last N messages from any chat without triggering read receipts._
```
.stealth <jid> <count>
```
- Example: `.stealth 919876543210@s.whatsapp.net 5`

---

## 🛡️ Anti-Delete & Anti-Features

### **antidelete** — Prevent Message Deletion
_Configure anti-delete for all, only sudo, or turn it off._
```
.antidelete chat|sudo|off
```

### **antispam** — Block Spam Automatically
_Enables anti-spam for groups. Spammers are auto-kicked._
```
.antispam on/off
```

### **antilink** — Block Unwanted Links
_Kicks users who send non-whitelisted links._
```
.antilink on/off
```
- Custom allowed links via `setvar ALLOWED_LINKS:gist,instagram,youtu`

### **antiword** — Block Bad Words
_Kicks or warns users who use banned words. Customizable!_
```
.antiword on/off
.antiword warn on/off
```
- Custom words: `setvar ANTI_WORDS:fuck,nigga` or `ANTI_WORDS:auto` for auto-detect.

### **antipromote / antidemote** — Auto-Revert Admin Changes
_If someone promotes/demotes, the bot undoes it and punishes the actor._
```
.antipromote on/off
.antidemote on/off
```

### **pdm** — Promote/Demote Alerts
_Alerts the group when someone is promoted or demoted._
```
.pdm on/off
```

---

## 📸 Group Snapshots

### **viewsnapshot** — View Group State Snapshots
_See the current saved state of your group (members, settings, etc)._ 

---

## This list is not over yet, check out the command list for more

---

*Curated for power admins and automation lovers — June 2025*

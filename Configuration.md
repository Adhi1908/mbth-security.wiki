# ⚙️ Configuration Guide

Complete reference for all configuration options in `config.yml`.

---

## 📋 Table of Contents

- [Server Branding](#server-branding)
- [Login Settings](#login-settings)
- [Session Management](#session-management)
- [PIN Code System](#pin-code-system)
- [Premium Detection](#premium-detection)
- [Login Method Choice](#login-method-choice)
- [Alt Detection](#alt-detection)
- [Discord Integration](#discord-integration)
- [Custom Titles](#custom-titles)
- [Custom Messages](#custom-messages)

---

## 🏷️ Server Branding

### server-name

Your server's name (used in messages).

```yaml
server-name: "MBTH"
```

**Usage:** Appears in `{server}` placeholder in messages.

**Example:**
```yaml
server-name: "My Awesome Server"
# Message: "Welcome to My Awesome Server!"
```

---

## 🔐 Login Settings

### max-login-attempts

Maximum failed login attempts before kick.

```yaml
max-login-attempts: 3
```

**Options:** Any positive number  
**Default:** `3`  
**Recommended:** `3-5`

### login-timeout-seconds

Time before unauthenticated players are kicked.

```yaml
login-timeout-seconds: 60
```

**Options:** Any positive number (seconds)  
**Default:** `60`  
**Recommended:** `30-120`

---

## 💾 Session Management

### session.enabled

Enable session persistence (stay logged in after reconnect).

```yaml
session:
  enabled: true
```

**Options:** `true` / `false`  
**Default:** `true`

### session.duration-minutes

How long sessions last.

```yaml
session:
  duration-minutes: 30
```

**Options:** Any positive number (minutes)  
**Default:** `30`  
**Recommended:**
- Casual servers: `30-60`
- Strict security: `10-15`
- Convenience: `120-240`

---

## 📱 PIN Code System

### pin-code.enabled

Enable the PIN code system.

```yaml
pin-code:
  enabled: true
```

**Options:** `true` / `false`  
**Default:** `true`

### pin-code.required

Make PIN mandatory for all players.

```yaml
pin-code:
  required: true
```

**Options:** `true` / `false`  
**Default:** `false`

**When `true`:** Players MUST set up PIN after registration  
**When `false`:** PIN is optional

### pin-code.length

Number of digits in PIN.

```yaml
pin-code:
  length: 4
```

**Options:** `4`, `6`, or `8`  
**Default:** `4`  
**Recommended:** `4` for convenience, `6` for security

### pin-code.max-attempts

Maximum failed PIN attempts before kick.

```yaml
pin-code:
  max-attempts: 3
```

**Options:** Any positive number  
**Default:** `3`

---

## ⭐ Premium Detection

### premium-bypass.enabled

Auto-authenticate premium (paid) Minecraft players.

```yaml
premium-bypass:
  enabled: true
```

**Options:** `true` / `false`  
**Default:** `true`

**Requirements:**
- Server must be in **online mode**
- Player must have genuine Minecraft account

**Use Cases:**
- `true`: Hybrid servers (premium + cracked)
- `false`: Cracked-only servers

---

## 🎯 Login Method Choice

### login-method-choice.enabled

Show GUI to choose between PIN or password login.

```yaml
login-method-choice:
  enabled: true
```

**Options:** `true` / `false`  
**Default:** `true`

**When `true`:** Players with both PIN and password can choose  
**When `false`:** Direct password login prompt

---

## 👥 Alt Detection

### alt-detection.enabled

Enable automatic alt account detection via IP tracking.

```yaml
alt-detection:
  enabled: true
```

**Options:** `true` / `false`  
**Default:** `true`

### alt-detection.notify-admins

Notify admins when alt accounts join.

```yaml
alt-detection:
  notify-admins: true
```

**Options:** `true` / `false`  
**Default:** `true`

---

## 🔔 Discord Integration

### discord.enabled

Enable Discord webhook notifications.

```yaml
discord:
  enabled: false
```

**Options:** `true` / `false`  
**Default:** `false`

### discord.login-webhook

Webhook URL for login notifications.

```yaml
discord:
  login-webhook: "https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"
```

**Format:** Discord webhook URL  
**Get from:** Channel Settings → Integrations → Webhooks

### discord.registration-webhook

Webhook URL for registration notifications.

```yaml
discord:
  registration-webhook: "https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"
```

**Note:** Can be same as login-webhook

### discord.log-premium-login

Log premium player auto-logins to Discord.

```yaml
discord:
  log-premium-login: true
```

**Options:** `true` / `false`

### discord.log-failed-attempts

Log failed login attempts to Discord.

```yaml
discord:
  log-failed-attempts: true
```

**Options:** `true` / `false`

### discord.username

Bot name shown in Discord.

```yaml
discord:
  username: "MBTH Security"
```

**Options:** Any string

### discord.avatar-url

Bot avatar URL shown in Discord.

```yaml
discord:
  avatar-url: "https://i.imgur.com/AfFp7pu.png"
```

**Options:** Any image URL

---

## 🎨 Custom Titles

### titles.main-title

Main title shown on login screen.

```yaml
titles:
  main-title: "&6✦ &e&lMBTH Security &6✦"
```

**Supports:** Minecraft color codes (`&`)

### titles.subtitle

Subtitle shown below main title.

```yaml
titles:
  subtitle: "&ePlease login to continue"
```

### titles.scoreboard-title

Title shown in chat messages.

```yaml
titles:
  scoreboard-title: "&6&lMBTH LOGIN SECURITY"
```

---

## 💬 Custom Messages

All messages support:
- **Color codes:** `&a`, `&c`, `&e`, `&6`, `&b`, etc.
- **Formatting:** `&l` (bold), `&o` (italic), `&n` (underline)
- **Placeholder:** `{server}` = server name

### messages.welcome-premium

Message for premium players on auto-login.

```yaml
messages:
  welcome-premium: "&7Welcome to {server}! You have been automatically authenticated."
```

### messages.welcome-back

Message when player logs in.

```yaml
messages:
  welcome-back: "&7Welcome back to {server}!"
```

### messages.welcome-registered

Message after registration.

```yaml
messages:
  welcome-registered: "&7Your account is now secured."
```

### messages.login-success

Message on successful login.

```yaml
messages:
  login-success: "&a&l✔ Successfully logged in!"
```

### messages.register-success

Message on successful registration.

```yaml
messages:
  register-success: "&a&l✔ Successfully registered!"
```

### messages.premium-detected

Message when premium account detected.

```yaml
messages:
  premium-detected: "&a&l✔ Premium Account Detected!"
```

### messages.pin-verified

Message when PIN verified successfully.

```yaml
messages:
  pin-verified: "&a&l✔ PIN verified successfully!"
```

### messages.reload-success

Message when config reloaded.

```yaml
messages:
  reload-success: "&a&l✔ Configuration Reloaded!"
```

### messages.reload-details

Details shown after reload.

```yaml
messages:
  reload-details: "&7All settings have been updated from config.yml"
```

---

## 🎨 Color Code Reference

| Code | Color | Example |
|------|-------|---------|
| `&0` | Black | &0Black |
| `&1` | Dark Blue | &1Dark Blue |
| `&2` | Dark Green | &2Dark Green |
| `&3` | Dark Aqua | &3Dark Aqua |
| `&4` | Dark Red | &4Dark Red |
| `&5` | Dark Purple | &5Dark Purple |
| `&6` | Gold | &6Gold |
| `&7` | Gray | &7Gray |
| `&8` | Dark Gray | &8Dark Gray |
| `&9` | Blue | &9Blue |
| `&a` | Green | &aGreen |
| `&b` | Aqua | &bAqua |
| `&c` | Red | &cRed |
| `&d` | Light Purple | &dLight Purple |
| `&e` | Yellow | &eYellow |
| `&f` | White | &fWhite |

### Formatting Codes

| Code | Format | Example |
|------|--------|---------|
| `&l` | Bold | **Bold** |
| `&o` | Italic | *Italic* |
| `&n` | Underline | <u>Underline</u> |
| `&m` | Strikethrough | ~~Strike~~ |
| `&k` | Obfuscated | Random |
| `&r` | Reset | Reset all |

---

## 📝 Example Configurations

### Cracked Server (Maximum Security)

```yaml
server-name: "My Cracked Server"
max-login-attempts: 3
login-timeout-seconds: 60

session:
  enabled: true
  duration-minutes: 30

pin-code:
  enabled: true
  required: true
  length: 4
  max-attempts: 3

premium-bypass:
  enabled: false

login-method-choice:
  enabled: true

alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK"
  registration-webhook: "YOUR_WEBHOOK"
  log-premium-login: false
  log-failed-attempts: true
```

### Hybrid Server (Premium + Cracked)

```yaml
server-name: "Hybrid Server"
max-login-attempts: 5
login-timeout-seconds: 90

session:
  enabled: true
  duration-minutes: 60

pin-code:
  enabled: true
  required: false  # Optional PIN
  length: 4
  max-attempts: 3

premium-bypass:
  enabled: true  # Auto-login premium

login-method-choice:
  enabled: true

alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK"
  registration-webhook: "YOUR_WEBHOOK"
  log-premium-login: true
  log-failed-attempts: true
```

### Premium Server (Extra Security)

```yaml
server-name: "VIP Server"
max-login-attempts: 5
login-timeout-seconds: 120

session:
  enabled: true
  duration-minutes: 120

pin-code:
  enabled: true
  required: true  # Add PIN protection
  length: 6  # Longer PIN
  max-attempts: 5

premium-bypass:
  enabled: false  # No bypass

login-method-choice:
  enabled: false

alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK"
  registration-webhook: "YOUR_WEBHOOK"
  log-premium-login: true
  log-failed-attempts: true
```

---

## 🔄 Reloading Configuration

After editing `config.yml`:

```
/mbthlsreload
```

Changes take effect immediately!

---

## ⚠️ Important Notes

- **Backup config** before major changes
- **Test changes** on local server first
- **Some changes** may require restart
- **Invalid values** fallback to defaults
- **Color codes** must use `&` not `§`

---

## 🆘 Configuration Issues

### Config Not Loading

1. Check YAML syntax (indentation matters!)
2. Use [YAML Validator](https://www.yamllint.com/)
3. Delete config and let it regenerate
4. Check console for errors

### Colors Not Working

- Use `&` not `§`
- Ensure quotes around text with `&`
- Test in-game, not in file

### Changes Not Applied

- Run `/mbthlsreload`
- If still not working, restart server
- Check console for errors

---

[← Back to Quick Start](Quick-Start) | [Next: Admin Commands →](Admin-Commands)


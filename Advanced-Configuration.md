# ⚙️ Advanced Configuration

Expert-level configuration options and customization techniques.

---

## 📋 Overview

This guide covers advanced configuration topics for experienced server administrators who want to maximize MBTH Login Security's potential.

---

## 🎨 Advanced Message Customization

### Using Placeholders

**Available placeholders:**
- `{server}` - Server name from config
- `{player}` - Player name (in some contexts)

**Example:**
```yaml
messages:
  welcome-back: "&7Welcome back to &e{server}&7, &b{player}&7!"
```

---

### Multi-Line Messages

**Using \n:**
```yaml
messages:
  register-prompt: "&e⚠ &lREGISTER REQUIRED\n&7Create an account to play:\n&a/register <password> <confirm>"
```

**Result:**
```
⚠ REGISTER REQUIRED
Create an account to play:
/register <password> <confirm>
```

---

### Color Gradients

**Manual gradient:**
```yaml
titles:
  main-title: "&6✦ &e&lM&6&lB&e&lT&6&lH &e&lS&6&le&e&lc&6&lu&e&lr&6&li&e&lt&6&ly &6✦"
```

**Result:** Alternating gold and yellow

---

### Custom Unicode

**Using Unicode:**
```yaml
messages:
  login-success: "&a✔ &lLOGIN SUCCESSFUL! &a✔\n&7◆ Welcome back! ◆"
```

**Symbols:**
- ✔ ✘ ⚠ ⚡ ❤ ★ ✦ ◆ ●
- 🔒 🔓 🛡 ⚔ 📱 💎

---

## 🔧 Advanced Security Settings

### Layered Security

**Password + Mandatory PIN + Short Sessions:**

```yaml
# Layer 1: Password
max-login-attempts: 2

# Layer 2: Mandatory PIN
pin-code:
  enabled: true
  required: true
  length: 6
  max-attempts: 2

# Layer 3: Short Sessions
session:
  enabled: true
  duration-minutes: 15

# Layer 4: No Premium Bypass
premium-bypass:
  enabled: false

# Layer 5: Strict Monitoring
alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  log-failed-attempts: true
```

**Result:** Maximum security with 5 layers

---

### Time-Based Security

**Different timeouts for different times:**

*(Not built-in, requires manual config changes)*

**Day config (more lenient):**
```yaml
login-timeout-seconds: 120
max-login-attempts: 5
```

**Night config (stricter):**
```yaml
login-timeout-seconds: 60
max-login-attempts: 3
```

**Change via script:**
```bash
#!/bin/bash
HOUR=$(date +%H)
if [ $HOUR -ge 22 ] || [ $HOUR -le 6 ]; then
    cp config-night.yml config.yml
else
    cp config-day.yml config.yml
fi
```

---

## 📊 Performance Optimization

### Session Settings

**Balance convenience vs security:**

**High-traffic server (optimize for speed):**
```yaml
session:
  enabled: true
  duration-minutes: 120  # Longer sessions
```

**Low-traffic (optimize for security):**
```yaml
session:
  enabled: true
  duration-minutes: 15  # Shorter sessions
```

**Maximum security:**
```yaml
session:
  enabled: false  # No sessions
```

---

### Discord Optimization

**Reduce webhook calls:**

```yaml
discord:
  enabled: true
  log-premium-login: false  # Don't log every premium
  log-failed-attempts: false  # Don't log every fail
```

**Only critical events:**
- Successful logins (important players)
- New registrations
- Account freezes
- Admin actions

---

## 🎯 Scenario-Based Configurations

### Scenario 1: Economy Server (Maximum Security)

```yaml
server-name: "EconomyServer"

max-login-attempts: 2
login-timeout-seconds: 45

session:
  enabled: true
  duration-minutes: 30

pin-code:
  enabled: true
  required: true  # Mandatory
  length: 6       # Longer PIN
  max-attempts: 2

premium-bypass:
  enabled: false  # Everyone authenticates

login-method-choice:
  enabled: false  # Force password first

alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  log-premium-login: true
  log-failed-attempts: true
```

**Result:**
- Password required
- 6-digit PIN mandatory
- No bypass
- Full monitoring

---

### Scenario 2: Casual Community Server

```yaml
server-name: "CasualServer"

max-login-attempts: 5
login-timeout-seconds: 120

session:
  enabled: true
  duration-minutes: 120  # Long sessions

pin-code:
  enabled: true
  required: false  # Optional
  length: 4
  max-attempts: 5

premium-bypass:
  enabled: true  # Premium skip auth

login-method-choice:
  enabled: true  # Player choice

alt-detection:
  enabled: true
  notify-admins: false  # Silent

discord:
  enabled: true
  log-premium-login: false
  log-failed-attempts: false
```

**Result:**
- User-friendly
- Long sessions
- Optional PIN
- Premium bypass

---

### Scenario 3: Hybrid (Premium + Cracked)

```yaml
server-name: "HybridServer"

max-login-attempts: 3
login-timeout-seconds: 60

session:
  enabled: true
  duration-minutes: 60

pin-code:
  enabled: true
  required: false  # Optional for both
  length: 4
  max-attempts: 3

premium-bypass:
  enabled: true  # Premium auto-login

login-method-choice:
  enabled: true  # Choice for cracked

alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  login-webhook: "WEBHOOK_A"
  registration-webhook: "WEBHOOK_B"  # Separate
  log-premium-login: true  # Track premium
  log-failed-attempts: true
```

**Result:**
- Premium auto-login
- Cracked full auth
- Separate Discord channels

---

## 🔐 Multi-Server Setups

### BungeeCord/Velocity

**Proxy handles auth:**

**Proxy server:**
- Use another auth plugin (or BungeeCord auth)

**Backend servers:**
```yaml
# MBTH Config on backend
premium-bypass:
  enabled: false  # Proxy handles it

pin-code:
  enabled: true
  required: false  # Optional extra layer

session:
  enabled: true
  duration-minutes: 999999  # Effectively permanent
```

**Result:**
- Auth once on proxy
- Backend trusts proxy
- Optional PIN for extra security

---

### Shared Database

*(Not currently supported - future feature)*

**Would allow:**
- Multiple servers
- Shared auth
- One login for all

**Workaround:**
- Sync `players.yml` between servers
- Use rsync or similar

```bash
# Cron job to sync
*/5 * * * * rsync -avz server1:/players.yml server2:/players.yml
```

---

## 📝 Custom Titles Configuration

### Login Screen

**Advanced title:**
```yaml
titles:
  main-title: "&6&m                    &r &6✦ &e&lMY SERVER &6✦ &6&m                    "
  subtitle: "&7◆ &ePlease login to continue &7◆"
  scoreboard-title: "&6&l╔════════════════╗\n&6&l║ &e&lLOGIN REQUIRED &6&l║\n&6&l╚════════════════╝"
```

**Result:**
- Fancy borders
- Eye-catching
- Professional

---

### Per-Event Titles

*(Not currently customizable via config - hardcoded)*

**Future feature wishlist:**
```yaml
titles:
  login-title: "..."
  register-title: "..."
  pin-title: "..."
  success-title: "..."
```

---

## 🎨 GUI Customization

### PIN Vault

*(Currently uses built-in design)*

**Future customization:**
```yaml
pin-vault:
  background-color: LIGHT_BLUE_GLASS
  number-textures: BALLOONS  # or BLOCKS, SIGNS
  button-positions:
    clear: 48
    submit: 50
```

---

### Login Choice Menu

*(Currently uses built-in design)*

**Future customization:**
```yaml
login-menu:
  title: "Choose Login Method"
  pin-item: IRON_DOOR
  password-item: PAPER
  pin-name: "&aLogin with PIN"
  password-name: "&bLogin with Password"
```

---

## 🔄 Dynamic Configuration

### Config Reload

**Command:**
```
/mbthlsreload
```

**What reloads:**
- ✅ Messages
- ✅ Timeouts
- ✅ Attempt limits
- ✅ Discord settings
- ✅ PIN settings
- ✅ Premium bypass

**What DOESN'T reload:**
- ❌ Active sessions
- ❌ Current authentications
- ❌ Frozen accounts (still frozen)

---

### Hot-Swapping Configs

**Preparation:**
```bash
# Create variants
cp config.yml config-strict.yml
cp config.yml config-lenient.yml

# Edit each differently
nano config-strict.yml
nano config-lenient.yml
```

**Switch:**
```bash
# Backup current
cp config.yml config-current.yml

# Switch to strict
cp config-strict.yml config.yml

# Reload
screen -r minecraft
/mbthlsreload
```

---

## 📊 Advanced Monitoring

### Custom Discord Webhooks

**Different webhooks for different events:**

```yaml
discord:
  enabled: true
  login-webhook: "LOGINS_WEBHOOK"
  registration-webhook: "REGISTRATIONS_WEBHOOK"
```

**Plus external webhooks:**
- Security channel: Critical events
- Logs channel: All events
- Admin channel: Admin actions

---

### External Logging

**Log to file:**

*(Plugin logs to console - redirect it)*

```bash
# In server start script
java -jar server.jar 2>&1 | tee -a mbth-security.log
```

**Parse logs:**
```bash
grep "\[MBTH\]" mbth-security.log > mbth-only.log
```

---

## 🎯 Advanced Alt Detection

### IP Tracking

**Current behavior:**
- Tracks all IPs
- Notifies on detection

**Advanced usage:**

**Whitelist known IPs:**
*(Not built-in - manual process)*

1. Check `players.yml`
2. Note legitimate shared IPs
3. Document in notes
4. Don't auto-act on those IPs

---

### Alt Policies

**Define in `players.yml` notes:**

```yaml
players:
  uuid1:
    notes: "Main account - lives with uuid2 (brother)"
  uuid2:
    notes: "Alt account - uuid1's brother - APPROVED"
```

*(Notes field not built-in - can add manually)*

---

## 🔧 Troubleshooting Advanced Issues

### Performance

**If server lags on auth:**

1. **Check async operations** (should be automatic)
2. **Reduce Discord webhooks**
3. **Disable alt detection** temporarily
4. **Check for conflicts** with other plugins

---

### Conflicts

**Common plugin conflicts:**
- Other auth plugins (AuthMe, etc.)
- Login plugins
- Spawn plugins (interfere with freeze)

**Solution:**
- Disable conflicting plugin
- Or configure load order
- Or report compatibility issue

---

## 💡 Expert Tips

### Pro Configuration

```yaml
# Expert-level config
server-name: "ProServer"

# Strict but fair
max-login-attempts: 3
login-timeout-seconds: 60

# Smart sessions
session:
  enabled: true
  duration-minutes: 45  # Not too long, not too short

# Flexible PIN
pin-code:
  enabled: true
  required: false  # Let players choose
  length: 4        # Standard
  max-attempts: 3

# Premium convenience
premium-bypass:
  enabled: true

# Player choice
login-method-choice:
  enabled: true

# Full monitoring
alt-detection:
  enabled: true
  notify-admins: true

# Comprehensive Discord
discord:
  enabled: true
  login-webhook: "WEBHOOK_SECURITY"
  registration-webhook: "WEBHOOK_ACTIVITY"
  log-premium-login: true
  log-failed-attempts: true
  username: "Security System"
  avatar-url: "https://i.imgur.com/custom.png"

# Clear messages
messages:
  login-success: "&a✔ &lWelcome back!"
  register-success: "&a✔ &lAccount created!"
  # ... etc
```

---

## 🔗 Related Pages

- [Configuration](Configuration) - Basic settings
- [Security Best Practices](Security-Best-Practices) - Security tips
- [Troubleshooting](Troubleshooting) - Common issues

---

[← Back to Security Best Practices](Security-Best-Practices) | [Next: Troubleshooting →](Troubleshooting)


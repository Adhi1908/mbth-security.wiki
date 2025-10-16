# 🔔 Discord Webhooks Integration

Complete guide to setting up Discord notifications with native webhooks.

---

## 📋 Overview

MBTH Login Security features **native Discord webhook integration** - no DiscordSRV or other plugins required!

### Key Features
- 🚀 **Zero Dependencies** - No external plugins needed
- 🎨 **Rich Embeds** - Beautiful colored notifications
- ⚡ **Async** - No server lag
- 🎯 **Targeted** - Separate webhooks for different events
- 🔒 **Secure** - Direct Discord API integration

---

## 🚀 Quick Setup (5 Minutes)

### Step 1: Create Webhook (2 min)

1. **Open Discord** → Your Server
2. **Right-click** the channel you want notifications in
3. **Edit Channel** → **Integrations**
4. **Webhooks** → **New Webhook**
5. **Name it:** "MBTH Security - Logins" (or whatever)
6. **Copy Webhook URL**

**Your URL looks like:**
```
https://discord.com/api/webhooks/1234567890/ABCdef123XYZ-your-token-here
```

### Step 2: Add to Config (1 min)

Edit `config.yml`:

```yaml
discord:
  enabled: true
  login-webhook: "https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"
  registration-webhook: "https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"
```

**You can use the same webhook** for both, or create separate ones!

### Step 3: Reload (30 seconds)

In-game or console:
```
/mbthlsreload
```

### Step 4: Test! (1 min)

Login/register on the server and check Discord!

✅ **Done!** You should see beautiful notifications!

---

## ⚙️ Configuration

### Enable Discord

```yaml
discord:
  enabled: true
```

**Options:**
- `true` - Webhooks active
- `false` - No Discord notifications

---

### Webhook URLs

```yaml
discord:
  login-webhook: "https://discord.com/api/webhooks/..."
  registration-webhook: "https://discord.com/api/webhooks/..."
```

**login-webhook:**
- Login events
- PIN verifications
- Premium auto-logins
- Failed attempts

**registration-webhook:**
- New registrations
- PIN setups
- Account deletions

**Pro tip:** Use the same URL for both if you want everything in one channel!

---

### Event Logging

```yaml
discord:
  log-premium-login: true
  log-failed-attempts: true
```

**log-premium-login:**
- `true` - Log when premium players auto-login
- `false` - Don't log premium logins

**log-failed-attempts:**
- `true` - Log failed login attempts
- `false` - Only log successful events

---

### Webhook Customization

```yaml
discord:
  username: "MBTH Security"
  avatar-url: "https://i.imgur.com/AfFp7pu.png"
```

**username:**
- Bot name shown in Discord
- Default: "MBTH Security"
- Can be anything!

**avatar-url:**
- Bot profile picture
- Must be a direct image URL
- PNG/JPG/GIF supported

---

## 🎨 Notification Types

### 🟢 Login Events (Green)

**Color:** #2ECC71 (Green)
**Title:** 🔓 Login Event

**Messages:**
```
🔓 Steve logged in successfully (Password)
🔓 Alex logged in successfully (PIN)
🔓 Notch verified PIN successfully
⭐ Premium logged in (Premium Account)
```

**When sent:**
- Successful password login
- Successful PIN login
- PIN verification
- Premium player auto-login (if enabled)

---

### 🔵 Registration Events (Blue)

**Color:** #5865F2 (Blue)
**Title:** 📝 Registration Event

**Messages:**
```
🆕 Steve registered a new account!
🛡️ Alex completed PIN setup
```

**When sent:**
- New player registration
- PIN setup completion

---

### 🔴 Security Alerts (Red)

**Color:** #E74C3C (Red)
**Title:** ⚠️ Security Alert

**Messages:**
```
❌ Steve failed login attempt (1/3)
❌ Alex failed login attempt (2/3)
⚠️ Notch was kicked for too many failed login attempts!
🗑️ OldPlayer's account was unregistered by AdminName
```

**When sent:**
- Failed login attempts (if enabled)
- Player kicked for too many attempts
- Admin unregisters account

---

## 📸 Example Notifications

### Successful Login

```
┌─────────────────────────────────────┐
│ 🔓 Login Event                      │
│                                     │
│ 🔓 Steve logged in successfully     │
│ (Password)                          │
│                                     │
│ 📅 Oct 16, 2025 • 6:30 PM          │
└─────────────────────────────────────┘
[Green embed]
```

### New Registration

```
┌─────────────────────────────────────┐
│ 📝 Registration Event               │
│                                     │
│ 🆕 Alex registered a new account!   │
│                                     │
│ 📅 Oct 16, 2025 • 6:31 PM          │
└─────────────────────────────────────┘
[Blue embed]
```

### Failed Attempt

```
┌─────────────────────────────────────┐
│ ⚠️ Security Alert                   │
│                                     │
│ ❌ Notch failed login attempt (2/3) │
│                                     │
│ 📅 Oct 16, 2025 • 6:32 PM          │
└─────────────────────────────────────┘
[Red embed]
```

---

## 🔧 Advanced Setup

### Separate Channels

**Why?**
- Different channels for different events
- Better organization
- Different notification settings per channel

**How:**

1. **Create two webhooks:**
   - #login-logs → Webhook A
   - #registration-logs → Webhook B

2. **Add both to config:**
   ```yaml
   discord:
     login-webhook: "WEBHOOK_A_URL"
     registration-webhook: "WEBHOOK_B_URL"
   ```

3. **Result:**
   - Logins → #login-logs
   - Registrations → #registration-logs

---

### Custom Bot Name & Avatar

**1. Find/create an image:**
- Use Imgur, Discord CDN, or any image host
- Must be direct link (ends in .png, .jpg, .gif)

**2. Add to config:**
```yaml
discord:
  username: "🔒 Server Security Bot"
  avatar-url: "https://i.imgur.com/your-image.png"
```

**3. Reload:**
```
/mbthlsreload
```

---

### Filter Notifications

**Show only important events:**

```yaml
discord:
  log-premium-login: false     # Don't spam with premium
  log-failed-attempts: false   # Don't log every fail
```

**Result:**
- Only successful logins/registrations
- Cleaner Discord channel
- Less spam

**Show everything (paranoid mode):**

```yaml
discord:
  log-premium-login: true
  log-failed-attempts: true
```

**Result:**
- Every event logged
- Maximum visibility
- Know everything happening

---

## 🐛 Troubleshooting

### No Notifications

**Check 1: Enabled?**
```yaml
discord:
  enabled: true  # Must be true!
```

**Check 2: Valid URL?**
```
https://discord.com/api/webhooks/NUMBERS/LETTERS
         ^-- Must start with this!
```

**Check 3: Reload?**
```
/mbthlsreload
```

**Check 4: Console errors?**
```
[MBTH] Discord webhook returned code 404
```

---

### Wrong Notifications

**Issue:** Getting registration events in login channel

**Solution:**
```yaml
# Make sure you're using the right webhook for each
login-webhook: "WEBHOOK_FOR_LOGINS"
registration-webhook: "WEBHOOK_FOR_REGISTRATIONS"
```

---

### Webhook Deleted

**Error:** `Discord webhook returned code 404`

**Solution:**
1. Webhook was deleted in Discord
2. Create new webhook
3. Update config with new URL
4. `/mbthlsreload`

---

### Rate Limited

**Error:** `Discord webhook returned code 429`

**Cause:** Too many requests too fast

**Solution:**
- Discord has rate limits
- Plugin handles this automatically
- Wait a few seconds
- Should resolve automatically

---

### Wrong Bot Name/Avatar

**Issue:** Still showing old name/avatar

**Solution:**
1. Update config with new values
2. `/mbthlsreload`
3. Wait for next notification
4. **Note:** Old messages won't update

---

## 💡 Pro Tips

### Best Practices

✅ **Use separate webhooks** for login/registration
✅ **Create a #security-logs** channel
✅ **Mute channel** if too many notifications
✅ **Enable only important events**
✅ **Use descriptive webhook names**
✅ **Keep webhook URLs private!**

### Security

⚠️ **Keep URLs secret!**
- Anyone with URL can send to channel
- Don't share publicly
- Don't commit to GitHub
- Regenerate if compromised

🔒 **Regenerate webhook:**
1. Discord → Channel → Webhooks
2. Delete old webhook
3. Create new one
4. Update config

---

## 📊 Monitoring Setup

### Recommended Channels

**#security-logs:**
```yaml
discord:
  enabled: true
  login-webhook: "SECURITY_WEBHOOK"
  registration-webhook: "SECURITY_WEBHOOK"  # Same
  log-premium-login: true
  log-failed-attempts: true
```

**Notifications:** 🔔 All (for admins)

---

**#player-activity:**
```yaml
discord:
  enabled: true
  login-webhook: "ACTIVITY_WEBHOOK"
  registration-webhook: "ACTIVITY_WEBHOOK"
  log-premium-login: true
  log-failed-attempts: false  # Don't log fails
```

**Notifications:** 🔕 None (just logs)

---

## 🎨 Customization Examples

### Minimal (Clean)

```yaml
discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK"
  registration-webhook: "YOUR_WEBHOOK"
  log-premium-login: false
  log-failed-attempts: false
  username: "Security"
  avatar-url: "https://i.imgur.com/shield.png"
```

**Result:** Only important logins/registrations

---

### Paranoid (Everything)

```yaml
discord:
  enabled: true
  login-webhook: "LOGIN_WEBHOOK"
  registration-webhook: "REG_WEBHOOK"
  log-premium-login: true
  log-failed-attempts: true
  username: "🚨 SECURITY MONITOR 🚨"
  avatar-url: "https://i.imgur.com/alert.png"
```

**Result:** Every single event logged

---

### Professional

```yaml
discord:
  enabled: true
  login-webhook: "WEBHOOK_A"
  registration-webhook: "WEBHOOK_B"
  log-premium-login: true
  log-failed-attempts: true
  username: "MBTH Security System"
  avatar-url: "https://i.imgur.com/logo.png"
```

**Result:** Clean, professional notifications

---

## 📈 What Gets Logged

| Event | Login Webhook | Registration Webhook | Color |
|-------|--------------|---------------------|-------|
| Password login | ✅ | ❌ | 🟢 Green |
| PIN login | ✅ | ❌ | 🟢 Green |
| PIN verify | ✅ | ❌ | 🟢 Green |
| Premium login | ✅ (if enabled) | ❌ | 🟢 Green |
| New registration | ❌ | ✅ | 🔵 Blue |
| PIN setup | ❌ | ✅ | 🔵 Blue |
| Failed attempt | ✅ (if enabled) | ❌ | 🔴 Red |
| Too many fails | ✅ | ❌ | 🔴 Red |
| Account unregistered | ✅ | ❌ | 🔴 Red |

---

## 🔗 Related Pages

- [Configuration](Configuration) - Discord settings
- [Admin Commands](Admin-Commands) - Account management
- [Security Best Practices](Security-Best-Practices) - Monitoring tips

---

[← Back to Premium Detection](Premium-Detection) | [Next: Alt Detection →](Alt-Detection)


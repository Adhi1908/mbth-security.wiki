# ⭐ Premium Player Detection

Automatic authentication for players with genuine Minecraft accounts.

---

## 📋 Overview

**Premium Player Detection** automatically identifies players who own a legitimate copy of Minecraft and logs them in without requiring registration or password.

### Benefits
- ✅ **Instant Login** - No registration needed
- ✅ **Better UX** - Premium players skip auth
- ✅ **Hybrid Server** - Premium + Cracked players
- ✅ **Automatic** - No manual configuration
- ✅ **Secure** - Uses Minecraft's built-in auth

---

## 🔐 How It Works

### Detection Method

The plugin checks if the server is in **online mode**:

**Online Mode Server:**
- Minecraft authenticates players automatically
- Only genuine accounts can join
- Plugin detects this authentication
- Premium players skip our authentication

**Offline Mode Server:**
- No Minecraft authentication
- Anyone can join with any username
- All players treated as cracked
- Everyone must register/login

---

## ⚙️ Configuration

### Enable Premium Bypass

```yaml
premium-bypass:
  enabled: true
```

**When `true`:**
- Premium players auto-login
- No registration required
- Instant access to server
- Cracked players still authenticate

**When `false`:**
- ALL players must authenticate
- Even premium players register/login
- Maximum security mode

---

### Discord Logging

```yaml
discord:
  enabled: true
  log-premium-login: true
```

**What it logs:**
```
⭐ PlayerName logged in (Premium Account)
```

Shows in Discord with green embed.

---

## 🎮 Player Experience

### Premium Player Joins

**What they see:**
```
✔ Premium Account Detected!
Welcome to [Server]! You have been automatically authenticated.
```

**What happens:**
1. Player joins server
2. Plugin detects premium account
3. Automatically authenticated
4. No prompts shown
5. Can play immediately!

**No commands needed:**
- No `/register`
- No `/login`
- No PIN setup
- Just play!

---

### Cracked Player Joins

**What they see:**
```
Welcome! Please register to secure your account.
Use: /register <password> <confirm-password>
```

**What happens:**
1. Player joins server
2. Not premium detected
3. Shows registration prompt
4. Must create account
5. Must login each time (or use sessions)

---

## 🌐 Server Modes

### Online Mode (Premium)

**server.properties:**
```properties
online-mode=true
```

**What this means:**
- Only genuine Minecraft accounts can join
- Minecraft handles authentication
- All players are premium
- No cracked players allowed

**With Premium Bypass:**
```yaml
premium-bypass:
  enabled: true  # Everyone auto-login
```

**Result:**
- Everyone logs in automatically
- No authentication needed
- Still useful for PIN system
- Or session management

**With Premium Bypass OFF:**
```yaml
premium-bypass:
  enabled: false  # Everyone must auth
```

**Result:**
- Extra security layer
- Premium players must still register/login
- Useful for high-security servers

---

### Offline Mode (Cracked)

**server.properties:**
```properties
online-mode=false
```

**What this means:**
- Anyone can join
- No Minecraft authentication
- Cracked players allowed
- Usernames not protected

**With Premium Bypass:**
```yaml
premium-bypass:
  enabled: true  # Try to detect premium
```

**Result:**
- Plugin can't reliably detect premium in offline mode
- All players treated as cracked
- Everyone must authenticate
- This setting has no effect

**Recommendation:**
```yaml
premium-bypass:
  enabled: false  # Disable in offline mode
```

---

## 🔀 Hybrid Server Setup

**Goal:** Allow both premium and cracked players

### Option 1: Online Mode with Whitelist

```properties
# server.properties
online-mode=true
white-list=true
```

```yaml
# MBTH config
premium-bypass:
  enabled: true
```

**How to use:**
1. Run server in online mode
2. Whitelist premium players
3. They auto-login
4. Perfect for VIP/premium-only

**Limitations:**
- No cracked players allowed
- Must manage whitelist

---

### Option 2: Offline Mode (All Cracked)

```properties
# server.properties
online-mode=false
```

```yaml
# MBTH config
premium-bypass:
  enabled: false
```

**How to use:**
1. Run server in offline mode
2. Everyone authenticates via plugin
3. Premium players register once
4. Use sessions for convenience

**Limitations:**
- Premium players still need to register
- Can't auto-detect premium in offline mode

---

### Option 3: BungeeCord/Velocity Setup

If using a proxy:

**Proxy handles authentication:**
```yaml
# Proxy handles online mode
# Backend server in offline mode

# MBTH config (on backend)
premium-bypass:
  enabled: false  # Proxy handles it
```

---

## 📊 Premium vs Cracked Comparison

| Feature | Premium Players | Cracked Players |
|---------|----------------|-----------------|
| **Auto-login** | ✅ Yes (if enabled) | ❌ No |
| **Registration** | ❌ Not needed | ✅ Required |
| **Password** | ❌ Not needed | ✅ Required |
| **PIN** | ⚠️ Optional | ⚠️ Optional |
| **Session** | ✅ Can use | ✅ Can use |
| **Discord Log** | ✅ Yes | ✅ Yes |
| **Kicked for Timeout** | ❌ No | ✅ Yes (if don't login) |

---

## 🛡️ Security Considerations

### Premium Bypass Enabled

**Pros:**
✅ Better UX for premium players
✅ Faster login
✅ No password management
✅ Attracts premium players

**Cons:**
⚠️ Less control over premium players
⚠️ Can't force PIN for premium
⚠️ Rely on Minecraft auth
⚠️ Account theft = instant access

**Best for:**
- Hybrid servers
- Community servers
- Casual gameplay
- Better user experience

---

### Premium Bypass Disabled

**Pros:**
✅ Maximum security
✅ Uniform authentication
✅ Full control
✅ Can enforce PIN
✅ Better audit trail

**Cons:**
⚠️ Premium players must register
⚠️ Extra step for everyone
⚠️ May annoy legitimate players

**Best for:**
- High-security servers
- Economy servers
- Competitive servers
- Strict authentication needed

---

## 🔔 Discord Notifications

### Premium Login

**Webhook Message:**
```
🟢 Login Event
⭐ Steve logged in (Premium Account)
📅 2025-10-16 18:30:45 UTC
```

**Color:** Green (#2ECC71)

---

### Configuration

```yaml
discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK_URL"
  log-premium-login: true  # Enable this
```

**Result:**
- See who logs in as premium
- Monitor server activity
- Detect issues quickly

---

## 🐛 Troubleshooting

### Premium Players Must Login

**Issue:** Premium players not auto-logging in

**Solutions:**

1. **Check server mode:**
   ```properties
   # server.properties
   online-mode=true  # Must be true!
   ```

2. **Check config:**
   ```yaml
   premium-bypass:
     enabled: true  # Must be true!
   ```

3. **Restart server** after changes

4. **Check console:**
   ```
   [MBTH Login Security] Premium bypass enabled
   ```

---

### Cracked Players Can't Join

**Issue:** Server only allows premium

**This is correct behavior when:**
```properties
online-mode=true  # Premium only
```

**To allow cracked:**
```properties
online-mode=false  # Cracked allowed
```

⚠️ **Warning:** This allows username impersonation!

---

### Can't Tell Who's Premium

**Issue:** Want to know who's premium vs cracked

**Solutions:**

1. **Enable Discord logging:**
   ```yaml
   discord:
     log-premium-login: true
   ```

2. **Check console logs:**
   ```
   [MBTH] Steve logged in (Premium Account)
   [MBTH] Alex registered new account (Cracked)
   ```

3. **Check `players.yml`:**
   - Has password = Cracked/Registered
   - No password = Premium (if bypass enabled)

---

## 💡 Pro Tips

### For Server Owners

✅ **Use online mode** if you want premium-only
✅ **Enable premium bypass** for better UX
✅ **Use sessions** for cracked players (less re-login)
✅ **Enable Discord logs** to monitor premium logins
✅ **Consider optional PIN** for extra security

### Best Configurations

**Pure Premium Server:**
```properties
online-mode=true
```
```yaml
premium-bypass:
  enabled: true
pin-code:
  enabled: true
  required: false  # Optional extra security
```

**Cracked Server:**
```properties
online-mode=false
```
```yaml
premium-bypass:
  enabled: false  # No effect anyway
pin-code:
  enabled: true
  required: true   # Maximum security
```

**Hybrid (via BungeeCord):**
```yaml
# Backend server
premium-bypass:
  enabled: false  # Proxy handles it
pin-code:
  enabled: true
  required: false
```

---

## 📈 Use Cases

### Scenario 1: Public Server

**Goal:** Accept everyone, premium and cracked

**Setup:**
```properties
online-mode=false
```
```yaml
premium-bypass:
  enabled: false
alt-detection:
  enabled: true
```

**Result:**
- Everyone registers
- Alt detection for security
- Fair for all players

---

### Scenario 2: Premium VIP

**Goal:** Premium players get VIP treatment

**Setup:**
```properties
online-mode=true
```
```yaml
premium-bypass:
  enabled: true
pin-code:
  required: false  # Optional for them
```

**Result:**
- Premium auto-login (VIP feel)
- Can still add PIN if desired
- Exclusive community

---

### Scenario 3: Maximum Security

**Goal:** Authenticate everyone, even premium

**Setup:**
```properties
online-mode=true
```
```yaml
premium-bypass:
  enabled: false  # No bypass!
pin-code:
  required: true   # Mandatory PIN
```

**Result:**
- Everyone registers
- Everyone has PIN
- Maximum protection
- Same rules for all

---

## 🔗 Related Pages

- [Password Authentication](Password-Authentication) - For cracked players
- [PIN System](PIN-System) - Extra security
- [Session Management](Configuration#session-management) - Auto-login
- [Configuration](Configuration) - All settings

---

[← Back to PIN System](PIN-System) | [Next: Discord Webhooks →](Discord-Integration)


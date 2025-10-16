# 🚀 Quick Start Guide

Get up and running with MBTH Login Security in just 5 minutes!

---

## ⚡ 5-Minute Setup

### Step 1: Install Plugin (1 minute)

```bash
1. Download MBTHLoginSecurity.jar
2. Place in plugins/ folder
3. Restart server
```

✅ Plugin is now active with default settings!

### Step 2: Test Basic Auth (2 minutes)

**Join your server and try:**

```
/register mypassword mypassword
```

You should see:
```
✔ Successfully registered!
Your account is now secured.
```

**If PIN is required:**
```
Opening PIN Vault...
```
Enter a 4-digit PIN in the GUI.

✅ Authentication is working!

### Step 3: Configure (Optional, 2 minutes)

Edit `plugins/MBTHLoginSecurity/config.yml`:

```yaml
server-name: "My Server"  # Your server name

pin-code:
  enabled: true
  required: true  # true = mandatory, false = optional

premium-bypass:
  enabled: true  # Auto-login for premium players
```

Save and run:
```
/mbthlsreload
```

✅ You're all set!

---

## 👤 For Players

### First Join - Registration

When you join for the first time:

1. **You'll see a message:**
   ```
   Welcome! Please register to secure your account.
   Use: /register <password> <confirm-password>
   ```

2. **Register your account:**
   ```
   /register MyPassword123 MyPassword123
   ```

3. **Set up PIN (if required):**
   - GUI will open automatically
   - Click numbers to enter PIN
   - Click SUBMIT when done

4. **You're logged in!**

### Returning - Login

#### Method 1: Password Login
```
/login MyPassword123
```

#### Method 2: PIN Login (if enabled)
1. Choose "Login with PIN" from menu
2. Enter your PIN in the GUI
3. Click SUBMIT

#### Method 3: Premium Auto-Login
If you have a premium Minecraft account, you're logged in automatically!

---

## 👑 For Admins

### Basic Admin Commands

```bash
# Reset a player's password
/resetpassword PlayerName newpass123

# Reset a player's PIN
/resetpin PlayerName

# Check for alt accounts
/checkalt PlayerName

# Freeze suspicious account
/freezeaccount PlayerName

# Unfreeze account
/unfreezeaccount PlayerName

# Reload configuration
/mbthlsreload
```

All require `mbth.admin` permission or OP.

---

## 🎯 Common Scenarios

### Scenario 1: Cracked Server

**Goal:** Require authentication for all players

**Config:**
```yaml
premium-bypass:
  enabled: false  # Don't auto-login anyone

pin-code:
  enabled: true
  required: true  # Force everyone to use PIN
```

**Result:** Maximum security for offline servers

---

### Scenario 2: Hybrid Server

**Goal:** Premium players auto-login, cracked players authenticate

**Config:**
```yaml
premium-bypass:
  enabled: true  # Auto-login premium players

pin-code:
  enabled: true
  required: false  # Optional PIN for extra security
```

**Result:** Best of both worlds!

---

### Scenario 3: Premium Server with Extra Security

**Goal:** Add PIN protection to premium server

**Config:**
```yaml
premium-bypass:
  enabled: false  # Disable auto-login

pin-code:
  enabled: true
  required: true  # Everyone must use PIN

session:
  enabled: true
  duration-minutes: 60  # Stay logged in longer
```

**Result:** Extra security layer for VIP servers

---

## 🔔 Enable Discord Notifications (Optional)

### 1. Create Webhook

In Discord:
1. Right-click channel → Edit Channel
2. Integrations → Webhooks → New Webhook
3. Copy Webhook URL

### 2. Add to Config

```yaml
discord:
  enabled: true
  login-webhook: "https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"
  registration-webhook: "https://discord.com/api/webhooks/YOUR_ID/YOUR_TOKEN"
```

### 3. Reload

```
/mbthlsreload
```

### 4. Test

Login/register on the server and check Discord!

✅ You'll see beautiful notifications with colors!

---

## 🎨 Customize Messages

Make it yours! Edit messages in config:

```yaml
messages:
  login-success: "&a&l✔ Welcome back, {player}!"
  register-success: "&a&l✔ Account created! Welcome to {server}!"
  
titles:
  main-title: "&6✦ &e&lMY SERVER &6✦"
  subtitle: "&ePlease login to continue"
```

Colors:
- `&a` = Green
- `&c` = Red
- `&e` = Yellow
- `&6` = Gold
- `&b` = Aqua

---

## ✅ Quick Checklist

After setup, verify:

- [ ] Plugin loads without errors
- [ ] Players can register
- [ ] Players can login
- [ ] PIN system works (if enabled)
- [ ] Discord webhooks send (if enabled)
- [ ] Admin commands work
- [ ] Premium bypass works (if enabled)

---

## 🐛 Quick Troubleshooting

### Players Can't Move After Login

**Issue:** Walk speed not restored

**Fix:**
```
/forcelogout PlayerName
```
Then have them login again.

---

### Discord Webhooks Not Working

**Issue:** No notifications in Discord

**Fix:**
1. Check webhook URL is correct
2. Verify `enabled: true`
3. Run `/mbthlsreload`
4. Check console for errors

---

### Premium Detection Not Working

**Issue:** Premium players not auto-logged in

**Fix:**
1. Ensure server is in **online mode** (`server.properties`)
2. Verify `premium-bypass: enabled: true`
3. Restart server

---

## 📚 What's Next?

Now that you're set up, explore more features:

1. **[Advanced Configuration](Advanced-Configuration)** - Fine-tune settings
2. **[Discord Integration](Discord-Integration)** - Complete webhook guide
3. **[Security Best Practices](Security-Best-Practices)** - Protect your server
4. **[Admin Commands](Admin-Commands)** - Full command reference

---

## 💡 Pro Tips

✅ **Backup players.yml** regularly  
✅ **Test changes** on local server first  
✅ **Use Discord** for monitoring  
✅ **Enable sessions** for convenience  
✅ **Make PIN optional** unless high security needed  

---

## 🆘 Need Help?

- **Discord:** [Live support](https://discord.gg/Q4xe2Uhksj)
- **Wiki:** [Full documentation](Home)
- **GitHub:** [Report issues](https://github.com/Adhi1908/mbth-security/issues)
- **Spigot:** [Plugin Page](https://www.spigotmc.org/resources/mbth-login-security.129264/)

---

[← Back to Installation](Installation) | [Next: Configuration →](Configuration)


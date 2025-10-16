# 📥 Installation Guide

This guide will walk you through installing MBTH Login Security on your Minecraft server.

---

## ⚡ Quick Installation

### Step 1: Download

Download the latest version from:
- [GitHub Releases](https://github.com/Adhi1908/login-security/releases)
- [Spigot Resources](https://www.spigotmc.org/resources/mbth-login-security.129264/)

### Step 2: Install

1. **Stop your server** (if running)
2. **Place the JAR file** in your `plugins/` folder
3. **Start your server**
4. **Wait for files** to generate

### Step 3: Verify

Check console for:
```
[MBTH Login Security] Plugin enabled successfully!
[MBTH Login Security] Loaded 0 registered players
```

✅ **You're done!** The plugin is now active.

---

## 🔧 Detailed Installation

### Requirements

Before installing, ensure you have:

| Requirement | Version | Notes |
|-------------|---------|-------|
| Minecraft Server | 1.20.1+ | Spigot, Paper, Purpur |
| Java | 17+ | Check with `java -version` |
| Server Mode | Any | Works on offline & online mode |

### Download Options

#### Option 1: GitHub Releases (Recommended)
```
1. Go to: https://github.com/mbth/login-security/releases
2. Find the latest release
3. Download: MBTHLoginSecurity-X.X.X.jar
```

#### Option 2: Spigot Resources
```
1. Go to Spigot page
2. Click "Download Now"
3. Save the JAR file
```

#### Option 3: Build from Source
```bash
git clone https://github.com/mbth/login-security.git
cd login-security
mvn clean package
# JAR will be in target/ folder
```

---

## 📁 File Structure

After first startup, you'll see:

```
plugins/
└── MBTHLoginSecurity/
    ├── config.yml          # Main configuration
    ├── players.yml         # Player data (auto-generated)
    └── MBTHLoginSecurity-1.0.0.jar
```

---

## 🔍 Verify Installation

### Check Plugin List

Run in console or in-game:
```
/plugins
```

Look for:
```
[✔] MBTHLoginSecurity (v1.0.0)
```

### Check Console Logs

Successful startup shows:
```
[MBTH Login Security] ═══════════════════════════════
[MBTH Login Security] MBTH LOGIN SECURITY
[MBTH Login Security] Version 1.0.0 - ENABLED
[MBTH Login Security] ═══════════════════════════════
[MBTH Login Security] Configuration loaded
[MBTH Login Security] Loaded 0 registered players
```

### Test the Plugin

1. **Join the server**
2. **You should see:**
   - Title: "MBTH Security"
   - Message: "Please register"
3. **Try registering:**
   ```
   /register password123 password123
   ```

✅ If this works, installation is complete!

---

## 🔄 Updating

### From Older Version

1. **Stop the server**
2. **Backup your data:**
   ```bash
   cp -r plugins/MBTHLoginSecurity plugins/MBTHLoginSecurity.backup
   ```
3. **Replace the JAR file** with the new version
4. **Start the server**
5. **Check console** for migration messages
6. **Run `/mbthlsreload`** if needed

### Migration Notes

- **Player data is preserved** - All accounts remain
- **Config may update** - New options added automatically
- **No data loss** - Always safe to update

---

## 🐛 Installation Issues

### Plugin Won't Load

**Error:** `Could not load 'plugins/MBTHLoginSecurity.jar'`

**Solutions:**
1. Check Java version: `java -version` (need 17+)
2. Check server version (need 1.20.1+)
3. Verify file isn't corrupted (re-download)
4. Check file permissions

### No Config Generated

**Solutions:**
1. Check console for errors
2. Verify write permissions in `plugins/` folder
3. Restart server once more
4. Manually create folder: `mkdir plugins/MBTHLoginSecurity`

### Conflicts with Other Plugins

**Common conflicts:**
- Other auth plugins (AuthMe, LoginSecurity, etc.)

**Solution:**
1. Remove or disable conflicting plugins
2. Restart server
3. Only keep one authentication plugin

---

## 🚀 Next Steps

Now that the plugin is installed:

1. **[Configure the plugin](Configuration)** - Customize settings
2. **[Set up Discord](Discord-Integration)** - Enable webhooks
3. **[Learn commands](Admin-Commands)** - Admin tools
4. **[Read best practices](Security-Best-Practices)** - Secure your server

---

## 💡 Pro Tips

✅ **Always backup** before updating  
✅ **Test on local server** first  
✅ **Read changelog** before updating  
✅ **Join Discord** for update notifications  
✅ **Enable Discord webhooks** for monitoring  

---

## 🆘 Still Having Issues?

- **Discord:** [Get live support](https://discord.gg/mbth)
- **GitHub:** [Open an issue](https://github.com/mbth/login-security/issues)
- **Email:** support@mbth.dev

---

[← Back to Home](Home) | [Next: Quick Start →](Quick-Start)


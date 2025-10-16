# 🔧 Troubleshooting Guide

Solutions to common problems and issues with MBTH Login Security.

---

## 📋 Quick Diagnosis

### Is the Plugin Loaded?

**Check:**
```
/plugins
```

**Should see:**
```
[✔] MBTHLoginSecurity (v1.0.0)
```

**If not:**
1. Check JAR is in `plugins/` folder
2. Check Java version (need 17+)
3. Check server version (need 1.20.1+)
4. Check console for errors

---

## 🔐 Authentication Issues

### Players Can't Register

**Error:** `/register` doesn't work

**Solutions:**

1. **Check if already registered:**
   ```
   /checkalt PlayerName
   ```

2. **Password too short:**
   - Min 4 characters required
   - Tell player to use longer password

3. **Passwords don't match:**
   ```
   /register pass123 pass456  ❌
   /register pass123 pass123  ✅
   ```

4. **Plugin not loaded:**
   ```
   /plugins
   ```

5. **Check console:**
   ```
   [MBTH] Error in register command...
   ```

---

### Players Can't Login

**Error:** Correct password but can't login

**Solutions:**

1. **Check caps lock / typos**

2. **Account frozen:**
   ```
   /checkalt PlayerName
   ```
   If frozen:
   ```
   /unfreezeaccount PlayerName
   ```

3. **Too many attempts:**
   - Wait 5 minutes
   - Or kick and rejoin

4. **Password was changed:**
   - Reset it:
   ```
   /resetpassword PlayerName temp123
   ```

5. **Check `players.yml`:**
   ```yaml
   players:
     uuid:
       password: "should-be-here"
   ```

---

### PIN Vault Won't Open

**Error:** GUI doesn't open when expected

**Solutions:**

1. **Check PIN enabled:**
   ```yaml
   pin-code:
     enabled: true
   ```

2. **Player hasn't set PIN yet:**
   - Use `/setuppin 1234 1234` first

3. **Inventory plugin conflict:**
   - Temporarily disable other inventory plugins
   - Test if vault opens

4. **Check console for errors:**
   ```
   [MBTH] Error opening PIN vault...
   ```

5. **Reload plugin:**
   ```
   /mbthlsreload
   ```

---

### Session Not Working

**Error:** Must login every time

**Solutions:**

1. **Check enabled:**
   ```yaml
   session:
     enabled: true
   ```

2. **Session expired:**
   - Check duration:
   ```yaml
   session:
     duration-minutes: 30
   ```

3. **Server restarted:**
   - Sessions cleared on restart
   - This is normal

4. **Player logged out:**
   - `/forcelogout` clears session

5. **Check `players.yml`:**
   ```yaml
   players:
     uuid:
       session-end: 1634567890  # Should be in future
   ```

---

## 🎮 Player Experience Issues

### Can't Move After Login

**Error:** Player stuck in place

**Solutions:**

1. **Walk speed not restored:**
   ```
   /forcelogout PlayerName
   ```
   Then have them login again

2. **Still authenticating:**
   - Check if PIN required
   - Open PIN vault

3. **Plugin conflict:**
   - Check for other freeze plugins
   - Disable temporarily

4. **Reload plugin:**
   ```
   /mbthlsreload
   ```

---

### Kicked for Timeout

**Error:** Player kicked before can type password

**Solutions:**

1. **Increase timeout:**
   ```yaml
   login-timeout-seconds: 120  # 2 minutes
   ```

2. **Check lag:**
   - Server TPS low?
   - Network issues?

3. **Use PIN instead:**
   - Faster than typing password
   - Enable PIN system

---

### Title Won't Disappear

**Error:** Login title stuck on screen

**Solutions:**

1. **Relog**

2. **Use `/forcelogout` then login again**

3. **F3+D** (Minecraft debug) to clear

---

## 🔔 Discord Issues

### No Notifications

**Error:** Discord webhooks not sending

**Solutions:**

1. **Check enabled:**
   ```yaml
   discord:
     enabled: true
   ```

2. **Check webhook URL:**
   - Must start with: `https://discord.com/api/webhooks/`
   - Copy exact URL from Discord
   - No extra spaces

3. **Reload config:**
   ```
   /mbthlsreload
   ```

4. **Check webhook still exists:**
   - Discord → Channel → Webhooks
   - If deleted, create new one

5. **Console errors:**
   ```
   [MBTH] Discord webhook returned code 404
   ```
   Means webhook invalid

6. **Test manually:**
   - Login/register on server
   - Check Discord immediately

---

### Wrong Channel

**Error:** Notifications in wrong Discord channel

**Solutions:**

1. **Check webhook URL:**
   - Each webhook = specific channel
   - Copy correct webhook URL

2. **Update config:**
   ```yaml
   discord:
     login-webhook: "CORRECT_WEBHOOK"
     registration-webhook: "CORRECT_WEBHOOK"
   ```

3. **Reload:**
   ```
   /mbthlsreload
   ```

---

## 👑 Admin Command Issues

### Commands Don't Work

**Error:** Admin commands not recognized

**Solutions:**

1. **Check permission:**
   ```
   /lp user YourName permission check mbth.admin
   ```

2. **Check OP:**
   ```
   /op YourName
   ```

3. **Check spelling:**
   ```
   /resetpassword  ✅
   /resetpass      ✅ (alias)
   /reset          ❌ (wrong)
   ```

4. **Console only:**
   - Some commands work from console
   - Try from server console

---

### Can't Find Player

**Error:** `Player not found!`

**Solutions:**

1. **Check spelling:**
   - Case sensitive!
   - `Steve` ≠ `steve`

2. **Player never joined:**
   - Must have joined at least once

3. **Use exact username:**
   ```
   /resetpassword Steve temp123  ✅
   /resetpassword Ste temp123    ❌
   ```

4. **Check `players.yml`:**
   - Search for player UUID

---

## ⚙️ Configuration Issues

### Changes Not Applied

**Error:** Config edits not working

**Solutions:**

1. **Reload config:**
   ```
   /mbthlsreload
   ```

2. **YAML syntax error:**
   - Check indentation (2 spaces!)
   - No tabs allowed
   - Use [YAML Validator](https://www.yamllint.com/)

3. **Restart server:**
   - Some changes need restart
   - Stop and start server

4. **Check console:**
   ```
   [MBTH] Error loading config...
   ```

5. **Backup and regenerate:**
   ```bash
   mv config.yml config.yml.old
   # Restart server - generates new config
   # Re-apply your changes
   ```

---

### Colors Not Working

**Error:** Color codes not showing

**Solutions:**

1. **Use `&` not `§`:**
   ```yaml
   message: "&aGreen text"  ✅
   message: "§aGreen text"  ❌
   ```

2. **Quote the string:**
   ```yaml
   message: &aText    ❌
   message: "&aText"  ✅
   ```

3. **Test in-game:**
   - File looks correct
   - Game renders colors

---

## 🛡️ Security Issues

### Premium Detection Not Working

**Error:** Premium players not auto-logged in

**Solutions:**

1. **Server must be online mode:**
   ```properties
   # server.properties
   online-mode=true
   ```

2. **Check config:**
   ```yaml
   premium-bypass:
     enabled: true
   ```

3. **Player must be genuine:**
   - Paid Minecraft account
   - Authenticated with Mojang

4. **Restart server** after changing online-mode

5. **Check console:**
   ```
   [MBTH] Premium bypass enabled
   ```

---

### Alt Detection Not Working

**Error:** Known alts not detected

**Solutions:**

1. **Check enabled:**
   ```yaml
   alt-detection:
     enabled: true
   ```

2. **Player using VPN/proxy:**
   - Different IPs = not detected

3. **Players not registered:**
   - Only tracks registered players

4. **Check `players.yml`:**
   ```yaml
   ip-tracking:
     192_168_1_100:
       - uuid1
       - uuid2
   ```

---

## 📁 Data Issues

### Data Loss

**Error:** Players lost/need to re-register

**Solutions:**

1. **Restore from backup:**
   ```bash
   cp players.yml.backup players.yml
   ```

2. **Check file exists:**
   ```bash
   ls plugins/MBTHLoginSecurity/players.yml
   ```

3. **Check file permissions:**
   ```bash
   chmod 644 players.yml
   ```

4. **Check disk space:**
   ```bash
   df -h
   ```

---

### Corrupted `players.yml`

**Error:** Plugin won't load / errors on startup

**Solutions:**

1. **Restore from backup:**
   ```bash
   cp players.yml.backup players.yml
   ```

2. **Check YAML syntax:**
   - Use YAML validator
   - Look for malformed entries

3. **Delete and start fresh:**
   ```bash
   mv players.yml players.yml.corrupt
   # Restart - creates new file
   # All players must re-register!
   ```

---

## ⚡ Performance Issues

### Server Lag

**Error:** TPS drops / lag spikes

**Solutions:**

1. **Check async operations:**
   - Discord webhooks should be async
   - Check console for blocking operations

2. **Reduce Discord logging:**
   ```yaml
   discord:
     log-failed-attempts: false
   ```

3. **Disable alt detection temporarily:**
   ```yaml
   alt-detection:
     enabled: false
   ```

4. **Check other plugins:**
   - Disable others one by one
   - Find the culprit

5. **Update to latest version**

---

### Slow Authentication

**Error:** Login takes long time

**Solutions:**

1. **Use PIN instead of password:**
   - Much faster

2. **Enable sessions:**
   ```yaml
   session:
     enabled: true
   ```

3. **Reduce timeout:**
   ```yaml
   login-timeout-seconds: 30
   ```

---

## 🔄 Plugin Conflicts

### Conflict with AuthMe

**Both plugins active = problems**

**Solution:**
- Choose one plugin only
- Disable AuthMe if using MBTH
- Or vice versa

---

### Conflict with Spawn Plugin

**Can't move at spawn**

**Solution:**
1. Configure spawn plugin to allow movement
2. Or set different spawn location
3. Check load order in `bukkit.yml`

---

### Conflict with Inventory Plugin

**PIN vault won't open**

**Solution:**
1. Temporarily disable inventory plugin
2. Test if vault opens
3. Report compatibility issue

---

## 🆘 Getting Help

### Before Asking for Help

**Gather information:**

1. **Server version:**
   ```
   /version
   ```

2. **Plugin version:**
   ```
   /plugins
   ```

3. **Console errors:**
   - Copy full error message
   - Include stack trace

4. **Config file:**
   - Share `config.yml` (remove webhook URLs!)

5. **Steps to reproduce:**
   - What did you do?
   - What happened?
   - What should happen?

---

### Where to Get Help

1. **Discord:** [https://discord.gg/Q4xe2Uhksj](https://discord.gg/Q4xe2Uhksj)
   - Live support
   - Community help
   - Fastest response

2. **GitHub Issues:** [https://github.com/Adhi1908/mbth-security/issues](https://github.com/Adhi1908/mbth-security/issues)
   - Bug reports
   - Feature requests
   - Technical issues

3. **Spigot:** [https://www.spigotmc.org/resources/mbth-login-security.129264/](https://www.spigotmc.org/resources/mbth-login-security.129264/)
   - Discussion tab
   - Reviews
   - General questions

---

### How to Report Bugs

**Template:**

```
**Description:**
Clear description of the bug

**Steps to Reproduce:**
1. Do this
2. Then do this
3. Bug happens

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Server Info:**
- Minecraft version: 
- Server software: (Spigot/Paper)
- Plugin version:
- Java version:

**Console Errors:**
[Paste errors here]

**Config:**
[Paste relevant config here]
```

---

## 💡 Prevention Tips

**Avoid issues:**

✅ **Regular backups** of `players.yml`
✅ **Test changes** on local server first
✅ **Read wiki** before changing config
✅ **Update regularly** to latest version
✅ **Monitor console** for warnings
✅ **Join Discord** for announcements

---

## 🔗 Related Pages

- [Configuration](Configuration) - Settings reference
- [Admin Commands](Admin-Commands) - Command help
- [Installation](Installation) - Setup guide
- [Advanced Configuration](Advanced-Configuration) - Expert tips

---

[← Back to Advanced Configuration](Advanced-Configuration) | [Next: API Documentation →](API-Documentation)


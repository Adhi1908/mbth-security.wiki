# 👑 Admin Commands Reference

Complete reference for all administrative commands in MBTH Login Security.

---

## 🔑 Permission Required

All admin commands require:
- **Permission:** `mbth.admin`
- **OR:** Server OP status

Grant permission:
```
/lp user <player> permission set mbth.admin true
```

---

## 📋 Command List

| Command | Description | Console |
|---------|-------------|---------|
| `/resetpassword` | Reset player password | ✅ Yes |
| `/resetpin` | Remove player PIN | ✅ Yes |
| `/unregister` | Delete player account | ✅ Yes |
| `/freezeaccount` | Lock player account | ✅ Yes |
| `/unfreezeaccount` | Unlock account | ✅ Yes |
| `/forcelogout` | Force re-authentication | ✅ Yes |
| `/checkalt` | Check alt accounts | ✅ Yes |
| `/mbthlsreload` | Reload configuration | ✅ Yes |

---

## 🔧 Command Details

### /resetpassword

Reset a player's password to a new one.

**Syntax:**
```
/resetpassword <player> <new-password>
```

**Aliases:** `/resetpass`, `/passreset`

**Examples:**
```
/resetpassword Steve newpass123
/resetpass Alex temporarypass
```

**What it does:**
- Changes player's password
- Logs out player if online
- Kicks player with new password
- Logs action to console
- Sends Discord notification

**Console Output:**
```
[SECURITY] Password reset for Steve by AdminName
```

**Player sees (if online):**
```
✦ MBTH Security ✦

Your password has been reset by an administrator.
New password: newpass123

Please rejoin and use /login newpass123
Then change your password with /changepassword
```

**Use cases:**
- Player forgot password
- Security breach
- Account recovery

---

### /resetpin

Remove a player's PIN code.

**Syntax:**
```
/resetpin <player>
```

**Aliases:** `/pinreset`

**Examples:**
```
/resetpin Steve
/pinreset Alex
```

**What it does:**
- Removes player's PIN
- Player can set up new PIN
- Logs action to console
- Notifies player if online

**Console Output:**
```
[SECURITY] PIN reset for Steve by AdminName
```

**Player sees (if online):**
```
⚠ Your PIN has been reset by an administrator!
Use /setuppin to create a new PIN.
```

**Use cases:**
- Player forgot PIN
- PIN compromise
- Troubleshooting

---

### /unregister

Completely delete a player's account.

**Syntax:**
```
/unregister <player>
```

**Aliases:** `/unreg`, `/deleteaccount`

**Examples:**
```
/unregister Steve
/unreg OldPlayer
```

**What it does:**
- Deletes ALL player data
- Removes password & PIN
- Clears from registered list
- Updates IP tracking
- Kicks player if online
- Logs action to console
- Sends Discord notification

**Console Output:**
```
[SECURITY] Account unregistered: Steve by AdminName
```

**Player sees (if online):**
```
✦ MBTH Security ✦

Your account has been unregistered by an administrator.
You can register a new account by rejoining the server.

Use: /register <password> <confirm>
```

**⚠️ WARNING:** This action is **irreversible**!

**Use cases:**
- Account reset request
- Data corruption
- Cleaning old accounts
- Testing

**NOT for:**
- Password issues → Use `/resetpassword`
- PIN issues → Use `/resetpin`
- Temporary locks → Use `/freezeaccount`

---

### /freezeaccount

Lock a player's account preventing login.

**Syntax:**
```
/freezeaccount <player>
```

**Aliases:** `/freeze`, `/lockaccount`

**Examples:**
```
/freezeaccount Steve
/freeze SuspiciousPlayer
```

**What it does:**
- Prevents player from logging in
- Kicks player immediately
- Saves freeze metadata
- Logs action to console

**Console Output:**
```
[SECURITY] Account frozen: Steve by AdminName
```

**Player sees (when trying to join):**
```
✘ ACCOUNT FROZEN

Your account has been frozen by an administrator.
Please contact server staff for assistance.
```

**Use cases:**
- Suspicious activity
- Security investigation
- Temporary ban
- Alt account control

---

### /unfreezeaccount

Unlock a frozen account.

**Syntax:**
```
/unfreezeaccount <player>
```

**Aliases:** `/unfreeze`, `/unlockaccount`

**Examples:**
```
/unfreezeaccount Steve
/unfreeze ClearedPlayer
```

**What it does:**
- Removes account freeze
- Player can join normally
- Logs action to console

**Console Output:**
```
[SECURITY] Account unfrozen: Steve by AdminName
```

---

### /forcelogout

Force a player to re-authenticate.

**Syntax:**
```
/forcelogout <player>
```

**Aliases:** `/forcelog`, `/logout`

**Examples:**
```
/forcelogout Steve
/logout Alex
```

**What it does:**
- Logs out authenticated player
- Freezes player in place
- Shows login prompt
- Does NOT kick player

**Player sees:**
```
✘ You have been logged out by an administrator!

[Login prompt appears]
```

**Use cases:**
- Security check
- Testing authentication
- Force re-login after changes

---

### /checkalt

Check for alt accounts of a player.

**Syntax:**
```
/checkalt <player>
```

**Aliases:** `/checkalts`, `/alts`

**Examples:**
```
/checkalt Steve
/alts SuspiciousPlayer
```

**What it shows:**

**If no alts:**
```
✔ No alt accounts found!
Player: Steve
IP: 192.168.1.100
```

**If alts found:**
```
⚠ ALT ACCOUNTS FOUND
Player: Steve
IP Address: 192.168.1.100
Total Accounts: 3
Accounts on this IP:
  [ONLINE] [MAIN] Steve
  [OFFLINE] [ALT] Alex
  [ONLINE] [ALT] Notch
```

**Legend:**
- `[ONLINE]` / `[OFFLINE]` - Current status
- `[MAIN]` - First account on this IP
- `[ALT]` - Alternative account

**Use cases:**
- Alt account detection
- Ban evasion check
- Security investigation

---

### /mbthlsreload

Reload plugin configuration.

**Syntax:**
```
/mbthlsreload
```

**Aliases:** `/mbthlsr`, `/reloadmbthls`

**Examples:**
```
/mbthlsreload
/mbthlsr
```

**What it does:**
- Reloads config.yml
- Updates all settings
- Shows reload confirmation
- Preserves player sessions

**Output:**
```
✔ Configuration Reloaded!
All settings have been updated from config.yml

Server Name: My Server
Discord Integration: Enabled
Premium Bypass: Enabled
Login Method Choice: Enabled
```

**Use cases:**
- After config changes
- Updating messages
- Enabling features

**Note:** Some changes may require full restart

---

## 🎯 Common Admin Tasks

### Player Forgot Password

```bash
# 1. Reset password
/resetpassword PlayerName temp123

# 2. Tell player to login
# They use: /login temp123

# 3. Player changes password
# They use: /changepassword temp123 newpass newpass
```

### Player Forgot PIN

```bash
# 1. Reset PIN
/resetpin PlayerName

# 2. Player can setup new PIN
# They use: /setuppin 1234 1234
```

### Suspicious Account

```bash
# 1. Check for alts
/checkalt SuspiciousPlayer

# 2. Freeze account
/freezeaccount SuspiciousPlayer

# 3. Investigate...

# 4a. If clear: Unfreeze
/unfreezeaccount SuspiciousPlayer

# 4b. If guilty: Keep frozen or ban
```

### Account Cleanup

```bash
# Check if player has account
/checkalt OldPlayer

# Delete old account
/unregister OldPlayer
```

### Config Update

```bash
# 1. Edit config.yml
nano plugins/MBTHLoginSecurity/config.yml

# 2. Save changes

# 3. Reload
/mbthlsreload
```

---

## 📊 Command Output Examples

### Successful Command

```
✔ Password reset successfully!
Player: Steve
New password: newpass123
(Make sure to share this with the player securely)
```

### Error - Player Not Found

```
✘ Player not found!
```

### Error - Player Not Registered

```
✘ This player is not registered!
```

### Error - No Permission

```
✘ You don't have permission to use this command!
```

### Error - Already Frozen

```
✘ This account is already frozen!
```

---

## 🔒 Security Best Practices

### Password Reset
✅ **DO:**
- Use temporary passwords
- Tell player to change it
- Log the action
- Verify player identity first

❌ **DON'T:**
- Share passwords publicly
- Use player's real info
- Skip verification

### Account Freezing
✅ **DO:**
- Document the reason
- Notify the player
- Set a review date
- Unfreeze when resolved

❌ **DON'T:**
- Freeze without reason
- Forget frozen accounts
- Use as permanent ban

### Unregistering
✅ **DO:**
- Backup player data first
- Confirm with player
- Document the reason
- Double-check the name

❌ **DON'T:**
- Delete active accounts
- Skip verification
- Use for password issues

---

## 📝 Command Permissions

```yaml
permissions:
  mbth.admin:
    description: Administrator permissions for all commands
    default: op
    children:
      mbth.resetpassword: true
      mbth.resetpin: true
      mbth.unregister: true
      mbth.freeze: true
      mbth.unfreeze: true
      mbth.forcelogout: true
      mbth.checkalt: true
      mbth.reload: true
```

### Granular Permissions

If you want to give specific permissions:

```yaml
# Only password reset
mbth.resetpassword: true

# Only freeze/unfreeze
mbth.freeze: true
mbth.unfreeze: true

# Only alt checking
mbth.checkalt: true

# Full admin access
mbth.admin: true
```

---

## 🆘 Troubleshooting

### Command Not Working

1. Check permission: `/lp user <you> permission check mbth.admin`
2. Verify syntax
3. Check console for errors
4. Try with OP

### Player Not Found

- Check spelling (case-sensitive)
- Player must have joined at least once
- Try exact username

### Changes Not Applied

- Run `/mbthlsreload`
- If still not working, restart server
- Check `players.yml` was updated

---

[← Back to Configuration](Configuration) | [Next: Discord Integration →](Discord-Integration)


# 👥 Player Management

Complete guide to managing player accounts and security.

---

## 📋 Overview

This guide covers all aspects of player account management, from creation to deletion, and everything in between.

---

## 🎮 Player Lifecycle

### 1. Registration

**Player command:**
```
/register password123 password123
```

**What happens:**
1. Password is hashed (SHA-256)
2. Account created in `players.yml`
3. UUID added to registered players
4. IP tracked
5. Alt detection runs
6. If PIN required: Opens PIN vault
7. Player authenticated

---

### 2. First Login (With PIN)

If PIN is mandatory:

```
1. Player registers (password saved)
2. PIN Vault opens automatically
3. Player creates 4-digit PIN
4. PIN saved (hashed)
5. Player can now play
```

---

### 3. Subsequent Logins

**With session:**
```
1. Player joins within session time
2. Auto-authenticated
3. Can play immediately
```

**Without session:**
```
1. Player joins
2. Shows login method choice (if enabled)
3. Player chooses PIN or Password
4. Authenticates
5. Can play
```

---

## 👑 Admin Management

### Password Management

#### Reset Password

```
/resetpassword <player> <new-password>
```

**When to use:**
- Player forgot password
- Security breach
- Account recovery

**Example:**
```
/resetpassword Steve temp123
```

**Player sees:**
```
Your password has been reset by an administrator.
New password: temp123

Please rejoin and use /login temp123
Then change your password with /changepassword
```

---

### PIN Management

#### Reset PIN

```
/resetpin <player>
```

**When to use:**
- Player forgot PIN
- PIN compromise
- Troubleshooting

**Example:**
```
/resetpin Alex
```

**Result:**
- PIN deleted
- Player can setup new PIN
- Logged to console

---

### Account Status

#### Freeze Account

```
/freezeaccount <player>
```

**What it does:**
- Prevents player from logging in
- Kicks player if online
- Account locked until unfrozen

**When to use:**
- Suspicious activity
- Under investigation
- Temporary punishment
- Alt account control

**Example:**
```
/freezeaccount Hacker123
```

**Player sees when trying to join:**
```
✘ ACCOUNT FROZEN

Your account has been frozen by an administrator.
Please contact server staff for assistance.
```

---

#### Unfreeze Account

```
/unfreezeaccount <player>
```

**What it does:**
- Removes freeze status
- Player can login normally
- Logged to console

**Example:**
```
/unfreezeaccount Hacker123
```

---

#### Force Logout

```
/forcelogout <player>
```

**What it does:**
- Logs out authenticated player
- Player must re-authenticate
- Does NOT kick player

**When to use:**
- Testing authentication
- Security check
- Force re-login

**Example:**
```
/forcelogout Steve
```

**Player sees:**
```
✘ You have been logged out by an administrator!
[Login prompt appears]
```

---

### Account Deletion

#### Unregister

```
/unregister <player>
```

**What it does:**
- Deletes ALL player data
- Removes password & PIN
- Clears from all tracking
- Updates IP tracking
- Kicks player if online

**⚠️ WARNING:** Irreversible!

**When to use:**
- Player requests account deletion
- Cleaning old accounts
- Data corruption
- Starting fresh

**Example:**
```
/unregister OldPlayer
```

**What's deleted:**
```yaml
players:
  uuid:
    password: ❌ DELETED
    pin: ❌ DELETED
    registered-date: ❌ DELETED
    last-login: ❌ DELETED
    session-end: ❌ DELETED
    last-ip: ❌ DELETED
    # Everything removed!
```

---

## 📊 Monitoring Players

### Check Alt Accounts

```
/checkalt <player>
```

**Shows:**
- Player's IP
- All accounts from same IP
- Main/Alt designation
- Online/Offline status

**Example:**
```
/checkalt Steve
```

**Output:**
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

---

### Console Logs

Monitor player activity in console:

```
[MBTH] Steve registered new account
[MBTH] Steve logged in successfully
[MBTH] Steve failed login attempt (1/3)
[MBTH] Alex logged in (PIN)
[MBTH] Notch logged in (Premium Account)
```

---

### Discord Monitoring

Enable webhooks for real-time notifications:

```yaml
discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK"
  log-failed-attempts: true
```

**You'll see:**
- 🟢 Successful logins
- 🔵 New registrations
- 🔴 Failed attempts
- 🔴 Security events

---

## 🎯 Common Scenarios

### Scenario 1: Player Forgot Password

**Steps:**

1. **Verify player identity** (Discord, etc.)
2. **Reset password:**
   ```
   /resetpassword PlayerName temp123
   ```
3. **Tell player new password** (privately!)
4. **Player logs in:**
   ```
   /login temp123
   ```
5. **Player changes password:**
   ```
   /changepassword temp123 mynewpass mynewpass
   ```

---

### Scenario 2: Suspected Alt

**Steps:**

1. **Check for alts:**
   ```
   /checkalt SuspiciousPlayer
   ```
2. **If alts found:**
   ```
   ⚠ ALT ACCOUNTS FOUND
   Total Accounts: 2
   Accounts:
     [MAIN] MainPlayer (banned)
     [ALT] SuspiciousPlayer (new)
   ```
3. **Freeze the alt:**
   ```
   /freezeaccount SuspiciousPlayer
   ```
4. **Investigate**
5. **Decision:**
   - Unfreeze if legitimate
   - Keep frozen if ban evasion

---

### Scenario 3: Account Compromise

**Steps:**

1. **Freeze account immediately:**
   ```
   /freezeaccount CompromisedPlayer
   ```
2. **Contact real player**
3. **Verify identity**
4. **Reset password:**
   ```
   /resetpassword CompromisedPlayer newsecurepass
   ```
5. **Reset PIN:**
   ```
   /resetpin CompromisedPlayer
   ```
6. **Unfreeze:**
   ```
   /unfreezeaccount CompromisedPlayer
   ```
7. **Tell player to change password again**

---

### Scenario 4: Cleaning Old Accounts

**Steps:**

1. **Check when last played** (check `players.yml`)
2. **Backup `players.yml`** first!
3. **Unregister old accounts:**
   ```
   /unregister InactivePlayer1
   /unregister InactivePlayer2
   ```
4. **Verify deletion** in `players.yml`

---

## 📁 Data Management

### Player Data File

**Location:** `plugins/MBTHLoginSecurity/players.yml`

**Structure:**
```yaml
players:
  uuid-here:
    password: "hashed-password"
    pin: "hashed-pin"
    registered-date: 1634567890
    last-login: 1634567890
    session-end: 1634567890
    last-ip: "192.168.1.100"
    alt-of: "main-uuid"
    detected-date: 1634567890
    frozen-by: "AdminName"
    frozen-date: 1634567890
    password-reset-by: "AdminName"
    password-reset-date: 1634567890
```

---

### Backups

**Why backup:**
- Prevent data loss
- Recover from corruption
- Undo mistakes

**How to backup:**

**Manual:**
```bash
cp plugins/MBTHLoginSecurity/players.yml players.yml.backup
```

**Scheduled (Linux):**
```bash
# Add to crontab
0 0 * * * cp /path/to/players.yml /backups/players.yml.$(date +\%Y\%m\%d)
```

**Recommended:**
- Daily backups
- Keep 7-14 days
- Test restores occasionally

---

### Restore from Backup

1. **Stop server**
2. **Replace file:**
   ```bash
   cp players.yml.backup plugins/MBTHLoginSecurity/players.yml
   ```
3. **Start server**
4. **Verify** in console

---

## 🛡️ Security Best Practices

### Password Security

✅ **DO:**
- Use temp passwords when resetting
- Tell players to change it
- Log all resets
- Verify identity first

❌ **DON'T:**
- Share passwords publicly
- Use player's personal info
- Skip verification
- Reuse passwords

---

### Account Freezing

✅ **DO:**
- Document reason for freeze
- Set review date
- Notify player (if possible)
- Unfreeze when resolved

❌ **DON'T:**
- Freeze without reason
- Forget frozen accounts
- Use as permanent ban
- Skip investigation

---

### Data Handling

✅ **DO:**
- Regular backups
- Secure file permissions
- Limit admin access
- Log all actions

❌ **DON'T:**
- Share player data
- Modify files manually (use commands)
- Skip backups
- Give unnecessary access

---

## 📊 Player Statistics

### View in Console

```
/mbthls stats
```

*(Not currently implemented - future feature)*

**Would show:**
- Total registered players
- Active sessions
- Frozen accounts
- Recent logins
- Failed attempts today

---

### Manual Check

**Count registered players:**
```bash
grep -c "password:" plugins/MBTHLoginSecurity/players.yml
```

**Count frozen accounts:**
```bash
grep -c "frozen-by:" plugins/MBTHLoginSecurity/players.yml
```

---

## 🔧 Bulk Operations

### Mass Password Reset

**Not directly supported - manual process:**

1. **Backup first!**
2. **Stop server**
3. **Edit `players.yml`**
4. **Remove password lines** for affected players
5. **Start server**
6. **Players must re-register**

---

### Mass Unfreeze

**Manual process:**

```bash
# For each frozen player
/unfreezeaccount Player1
/unfreezeaccount Player2
/unfreezeaccount Player3
```

Or edit `players.yml` directly (risky!)

---

## 💡 Pro Tips

### For Daily Management

✅ **Check Discord** for notifications
✅ **Monitor console** for failed attempts
✅ **Weekly backups** of `players.yml`
✅ **Review frozen accounts** monthly
✅ **Check alts** on suspicious players

### Automation Ideas

✅ **Backup script** - Daily `players.yml` backups
✅ **Log parser** - Track failed attempts
✅ **Discord bot** - Respond to alerts
✅ **Stats dashboard** - Monitor trends

---

## 🐛 Common Issues

### Player Can't Login

**Checklist:**
1. Account frozen? `/checkalt <player>`
2. Correct password?
3. Too many attempts?
4. Session expired?

**Solutions:**
- Unfreeze if frozen
- Reset password
- Wait 5 minutes
- Clear session

---

### Lost Admin Access

**If you can't use commands:**

1. **Check OP status:**
   ```
   op YourUsername
   ```
2. **Check permission:**
   ```yaml
   permissions:
     mbth.admin: true
   ```
3. **Edit via console**
4. **Restart server**

---

### Data Corruption

**Signs:**
- Plugin won't load
- Players can't login
- Errors in console

**Solutions:**
1. **Restore from backup**
2. **Or delete `players.yml`** (loses all data!)
3. **Restart server**
4. **Check console for errors**

---

## 🔗 Related Pages

- [Admin Commands](Admin-Commands) - Full command reference
- [Security Best Practices](Security-Best-Practices) - Security tips
- [Alt Detection](Alt-Detection) - Managing alts
- [Configuration](Configuration) - Settings

---

[← Back to Alt Detection](Alt-Detection) | [Next: Security Best Practices →](Security-Best-Practices)


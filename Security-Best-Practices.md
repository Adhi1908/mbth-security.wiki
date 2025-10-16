# 🛡️ Security Best Practices

Complete guide to keeping your server and players secure.

---

## 📋 Overview

This guide provides comprehensive security recommendations for server owners using MBTH Login Security.

---

## 🔒 Configuration Security

### Recommended Settings

**Maximum Security:**
```yaml
# Strong authentication
max-login-attempts: 2
login-timeout-seconds: 45

# Mandatory PIN
pin-code:
  enabled: true
  required: true
  length: 6
  max-attempts: 2

# No premium bypass
premium-bypass:
  enabled: false

# Sessions disabled
session:
  enabled: false

# Full monitoring
alt-detection:
  enabled: true
  notify-admins: true

discord:
  enabled: true
  log-failed-attempts: true
```

**Balanced Security:**
```yaml
# Normal authentication
max-login-attempts: 3
login-timeout-seconds: 60

# Optional PIN
pin-code:
  enabled: true
  required: false
  length: 4
  max-attempts: 3

# Premium bypass OK
premium-bypass:
  enabled: true

# Short sessions
session:
  enabled: true
  duration-minutes: 30

# Alt detection
alt-detection:
  enabled: true

discord:
  enabled: true
  log-failed-attempts: true
```

**User-Friendly:**
```yaml
# Lenient authentication
max-login-attempts: 5
login-timeout-seconds: 120

# PIN optional
pin-code:
  enabled: true
  required: false

# Premium bypass
premium-bypass:
  enabled: true

# Long sessions
session:
  enabled: true
  duration-minutes: 120

# Alt detection only
alt-detection:
  enabled: true
  notify-admins: false
```

---

## 🔐 Password Security

### Enforce Strong Passwords

**Currently:** 4 character minimum

**Recommendations for players:**

✅ **At least 8 characters**
```
Bad:  pass
Good: MyPass123
```

✅ **Mix of letters and numbers**
```
Bad:  password
Good: Pass123word
```

✅ **Unique to this server**
```
Bad:  Using same as email
Good: Unique server password
```

✅ **Not personal info**
```
Bad:  YourName123
Good: RandomPhrase456
```

---

### Password Messages

Educate players via config messages:

```yaml
messages:
  register-prompt: "&eRegister with &a/register <password> <confirm>\n&7Use a strong password (8+ characters, mix letters & numbers)"
```

---

## 📱 PIN Security

### PIN Best Practices

✅ **Make PIN mandatory** for high-security servers
```yaml
pin-code:
  required: true
```

✅ **Use 6-digit PINs** for better security
```yaml
pin-code:
  length: 6
```

✅ **Limit attempts**
```yaml
pin-code:
  max-attempts: 2
```

❌ **Don't allow:**
- 0000, 1111, 2222, etc.
- 1234, 4321, etc.
- Birthday PINs

*(Future feature: PIN validation)*

---

## 🌐 Server Security

### Server Mode

**Online Mode (Recommended for Premium):**
```properties
# server.properties
online-mode=true
```

**Pros:**
- Minecraft handles authentication
- Username protection
- Skin/cape support
- UUID stability

**Cons:**
- Only premium players
- Can't allow cracked

---

**Offline Mode (For Cracked):**
```properties
# server.properties
online-mode=false
```

**Pros:**
- Allows cracked players
- More players

**Cons:**
- Username spoofing possible
- Need strong auth plugin (like MBTH!)
- No skin/cape (unless using plugin)

---

### Firewall

**Protect your server:**

```bash
# Allow only Minecraft port
ufw allow 25565/tcp

# Block everything else
ufw deny in from any

# Enable
ufw enable
```

---

### DDoS Protection

**Use:**
- TCPShield
- OVH Anti-DDoS
- Cloudflare Spectrum
- BungeeCord with IP forwarding

**Configure:**
```yaml
# Limit connections
max-players: 100
```

---

## 🔍 Monitoring

### Enable Discord Webhooks

**Why:**
- Real-time alerts
- Track login patterns
- Detect attacks
- Audit trail

**Setup:**
```yaml
discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK"
  registration-webhook: "YOUR_WEBHOOK"
  log-premium-login: true
  log-failed-attempts: true
```

**Monitor for:**
- ⚠️ Failed login spikes
- ⚠️ Same IP many accounts
- ⚠️ Rapid registrations
- ⚠️ Premium bypass abuse

---

### Console Monitoring

**Check regularly:**
```
[MBTH] Player failed login attempt (3/3)
[MBTH] ALT ACCOUNT DETECTED
[MBTH] Account frozen
```

**Red flags:**
- Many failed attempts
- Same IP many accounts
- Rapid re-logins
- Unusual times (3 AM, etc.)

---

### Regular Audits

**Weekly:**
- Review Discord logs
- Check frozen accounts
- Monitor alt accounts

**Monthly:**
- Backup `players.yml`
- Review admin actions
- Check for anomalies

**Quarterly:**
- Full security audit
- Update plugin
- Review policies

---

## 👥 Alt Account Management

### Detection

**Enable:**
```yaml
alt-detection:
  enabled: true
  notify-admins: true
```

**Check suspicious players:**
```
/checkalt NewPlayer
```

---

### Policies

**Define rules:**

✅ **Allow:**
- Family members (same house)
- Legitimate alts (storage, etc.)

❌ **Don't allow:**
- Ban evasion
- Vote manipulation
- Exploit abuse

**Document:**
```
/rules
1. Max 2 accounts per IP
2. No ban evasion alts
3. Must declare alts to staff
```

---

### Enforcement

**Suspicious alt:**
```
1. /checkalt SuspiciousPlayer
2. /freezeaccount SuspiciousPlayer
3. Investigate
4. Decide: Unfreeze or ban
```

---

## 💾 Data Protection

### Backups

**Automate backups:**

```bash
#!/bin/bash
# backup.sh
DATE=$(date +%Y%m%d)
cp plugins/MBTHLoginSecurity/players.yml backups/players-$DATE.yml
# Keep only last 14 days
find backups/ -name "players-*.yml" -mtime +14 -delete
```

**Cron:**
```bash
0 2 * * * /path/to/backup.sh
```

**Test restores!**

---

### File Permissions

**Secure the files:**

```bash
# Owner only can read/write
chmod 600 plugins/MBTHLoginSecurity/players.yml

# Directory owner only
chmod 700 plugins/MBTHLoginSecurity/
```

---

### Encryption at Rest

**Encrypt server disk:**

**Linux:**
```bash
# Use LUKS for disk encryption
cryptsetup luksFormat /dev/sdX
```

**Windows:**
- Use BitLocker

---

## 🚨 Incident Response

### Account Compromise

**Steps:**

1. **Freeze immediately:**
   ```
   /freezeaccount CompromisedPlayer
   ```

2. **Reset credentials:**
   ```
   /resetpassword CompromisedPlayer temp123
   /resetpin CompromisedPlayer
   ```

3. **Contact player** (Discord, etc.)

4. **Verify identity**

5. **Unfreeze** after password change

6. **Monitor** account closely

---

### Mass Attack

**If many failed logins:**

1. **Check Discord/console** for patterns

2. **Identify targets** (same player repeatedly?)

3. **Freeze targeted accounts:**
   ```
   /freezeaccount TargetedPlayer
   ```

4. **Temporary measures:**
   - Reduce max attempts
   - Enable whitelist
   - Block IPs at firewall

5. **After attack:**
   - Unfreeze accounts
   - Review logs
   - Improve security

---

### Data Breach

**If `players.yml` leaked:**

1. **Assess damage:**
   - Passwords are hashed (safe!)
   - PINs are hashed (safe!)
   - IPs are visible (concern)

2. **Notify players** (if IPs leaked)

3. **Force password reset:**
   - Delete `players.yml`
   - All players re-register

4. **Improve security:**
   - Fix leak source
   - Better file permissions
   - Review admin access

---

## 👑 Admin Security

### Admin Accounts

**Secure admin accounts:**

✅ **Strong password** (even admins!)
✅ **Unique PIN**
✅ **2FA** (if possible)
✅ **No sharing** credentials

---

### Permission Management

**Limit who has:**
- `mbth.admin` permission
- Server OP
- Console access
- FTP/SFTP access

**Regular review:**
```
/lp user <admin> permission list
```

---

### Logging Admin Actions

**All admin commands are logged:**
```
[SECURITY] Password reset for Player by Admin1
[SECURITY] Account frozen: Player by Admin2
[SECURITY] Account unregistered: Player by Admin3
```

**Review logs regularly!**

---

## 🌟 Best Practices Summary

### Must-Do

1. ✅ **Enable Discord webhooks**
2. ✅ **Enable alt detection**
3. ✅ **Daily backups** of `players.yml`
4. ✅ **Monitor failed attempts**
5. ✅ **Secure file permissions**
6. ✅ **Strong admin passwords**
7. ✅ **Regular audits**

### Should-Do

1. ✅ Make PIN mandatory
2. ✅ Use 6-digit PINs
3. ✅ Reduce attempt limits
4. ✅ Shorter sessions
5. ✅ Document security policies
6. ✅ Train staff on procedures

### Consider

1. ⚠️ Disable premium bypass (max security)
2. ⚠️ Disable sessions (max security)
3. ⚠️ Firewall rules
4. ⚠️ DDoS protection
5. ⚠️ Disk encryption

---

## 📊 Security Checklist

### Daily
- [ ] Check Discord notifications
- [ ] Monitor console for issues
- [ ] Review failed attempts

### Weekly
- [ ] Backup `players.yml`
- [ ] Review frozen accounts
- [ ] Check alt accounts

### Monthly
- [ ] Full security audit
- [ ] Review admin logs
- [ ] Update plugin (if available)
- [ ] Test backup restore

### Quarterly
- [ ] Review security policies
- [ ] Train new admins
- [ ] Security assessment
- [ ] Update documentation

---

## 🔗 Related Pages

- [Configuration](Configuration) - Security settings
- [Player Management](Player-Management) - Managing accounts
- [Admin Commands](Admin-Commands) - Security commands
- [Discord Integration](Discord-Integration) - Monitoring

---

[← Back to Player Management](Player-Management) | [Next: Advanced Configuration →](Advanced-Configuration)


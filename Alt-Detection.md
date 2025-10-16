# 👥 Alt Account Detection

Automatic detection and tracking of alternative accounts using IP-based monitoring.

---

## 📋 Overview

The **Alt Account Detection** system automatically identifies and tracks players using the same IP address, helping admins detect ban evasion, multi-accounting, and suspicious activity.

### Key Features
- 🔍 **Automatic Detection** - No manual checking needed
- 📊 **IP Tracking** - Monitors accounts from same IP
- 👑 **Main/Alt Labels** - Identifies primary account
- 🔔 **Admin Notifications** - Real-time alerts
- 📝 **Detailed Reports** - View all accounts per IP
- 💾 **Persistent Storage** - Survives restarts

---

## ⚙️ Configuration

### Enable Alt Detection

```yaml
alt-detection:
  enabled: true
```

**Options:**
- `true` - System active
- `false` - System disabled

---

### Admin Notifications

```yaml
alt-detection:
  notify-admins: true
```

**When `true`:**
- Admins get notified when alts join
- Shows in chat with colors
- Logged to console

**When `false`:**
- Silent detection
- Only logged to console
- Check with `/checkalt` command

---

## 🎮 How It Works

### First Join (No Alts)

```
Player: Steve
IP: 192.168.1.100

1. Steve joins for first time
2. IP tracked: 192.168.1.100 → [Steve]
3. No alts detected
4. Steve is MAIN account
```

---

### Alt Account Detected

```
Player: Alex
IP: 192.168.1.100 (same as Steve!)

1. Alex joins
2. Plugin checks IP: 192.168.1.100
3. Finds existing account: Steve
4. ALT DETECTED!
5. Notification sent
```

**Admin sees:**
```
⚠ ALT ACCOUNT DETECTED
Player: Alex
IP Address: 192.168.1.100
Account Type: Alt Account
Total Accounts: 2
Other Accounts:
  • Steve
```

---

## 🔍 Detection Logic

### Main Account

**First account on an IP = Main account**

```
IP: 192.168.1.100
Accounts:
  1. Steve    [MAIN] ← First account
  2. Alex     [ALT]
  3. Notch    [ALT]
```

**Main account:**
- First to register from that IP
- Marked as [MAIN] in reports
- Primary account identifier

---

### Alt Accounts

**Any subsequent account = Alt account**

**Features:**
- Linked to main account
- Tracked in `players.yml`
- Shows detected date
- Listed in reports

**Storage:**
```yaml
players:
  alex-uuid:
    alt-of: steve-uuid
    detected-date: 1634567890
```

---

## 👑 Admin Commands

### Check Alt Accounts

**Command:** `/checkalt <player>`

**Aliases:** `/checkalts`, `/alts`

**Example:**
```
/checkalt Steve
```

**No alts found:**
```
✔ No alt accounts found!
Player: Steve
IP: 192.168.1.100
```

**Alts found:**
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

**Status indicators:**
- `[ONLINE]` - Currently on server
- `[OFFLINE]` - Not on server
- `[MAIN]` - Primary account
- `[ALT]` - Alternative account

---

## 🔔 Notifications

### In-Game Alert

**When alt joins, admins with `mbth.admin` see:**

```
⚠ ALT ACCOUNT DETECTED
Player: Alex
IP Address: 192.168.1.100
Account Type: Alt Account
Total Accounts: 2
Other Accounts:
  • Steve
```

**Color coded:**
- 🟡 Yellow header
- 🟢 Player info
- ⚪ Account list

---

### Console Log

```
[MBTH Login Security] ALT ACCOUNT DETECTED: Alex (IP: 192.168.1.100)
```

---

### Discord Notification

**Not currently implemented**

*Future feature: Discord alerts for alt detection*

---

## 📊 Use Cases

### Ban Evasion Detection

**Scenario:** Banned player creates alt

```
1. BadPlayer gets banned
   IP: 192.168.1.100

2. Player joins as "InnocentGuy"
   IP: 192.168.1.100 (same!)

3. ALT DETECTED!
   Admin: "InnocentGuy is BadPlayer's alt!"

4. Ban the alt too
```

---

### Multi-Account Monitoring

**Scenario:** Server limits alts

```
Server Rule: Max 2 accounts per IP

1. Check player: /checkalt Steve
2. See total: 3 accounts
3. Warning to player
4. Freeze extra accounts if needed
```

---

### Family Members

**Scenario:** Siblings playing together

```
1. Brother1 joins - IP: 192.168.1.100
2. Brother2 joins - IP: 192.168.1.100
3. ALT DETECTED! (but legitimate)
4. Admin verifies: Same house
5. Whitelist both
```

**Note:** Alt detection doesn't mean ban automatically!

---

## 🛡️ Security Features

### IP Tracking

**What's tracked:**
```yaml
ip-tracking:
  192_168_1_100:
    - steve-uuid
    - alex-uuid
    - notch-uuid
```

**Per player:**
```yaml
players:
  steve-uuid:
    last-ip: "192.168.1.100"
  alex-uuid:
    last-ip: "192.168.1.100"
    alt-of: "steve-uuid"
    detected-date: 1634567890
```

---

### Privacy Considerations

**IPs are stored but:**
- Hashed in filenames (`192_168_1_100`)
- Not shown to regular players
- Only admins can see
- Used for tracking only

---

## 🎯 Admin Actions

### When Alt Detected

**Option 1: Allow**
```
Legitimate alt (family member, etc.)
→ Do nothing
→ Maybe note in player file
```

**Option 2: Monitor**
```
Suspicious but not confirmed
→ Keep watching
→ Check `/checkalt` regularly
```

**Option 3: Freeze**
```
Ban evasion suspected
→ /freezeaccount AltName
→ Investigate
```

**Option 4: Ban**
```
Confirmed ban evasion
→ Ban the alt
→ Update main ban
```

---

## 🐛 Troubleshooting

### False Positives

**Issue:** Legitimate players flagged as alts

**Common causes:**
1. **Same household** - Family members
2. **Same school/cafe** - Public IP
3. **VPN** - Shared IP
4. **NAT** - Router shared IP

**Solutions:**
- Investigate before acting
- Talk to players
- Whitelist if legitimate
- Note in player file

---

### Not Detecting Alts

**Issue:** Known alts not detected

**Causes:**
1. **Different IPs** - VPN/proxy
2. **System disabled:**
   ```yaml
   alt-detection:
     enabled: false  # Check this!
   ```
3. **Player never registered** - Only tracks registered players

---

### Too Many Notifications

**Issue:** Spam of alt detections

**Solutions:**

**Option 1: Disable notifications**
```yaml
alt-detection:
  notify-admins: false
```

**Option 2: Check manually**
```
/checkalt <player>
```

---

## 💡 Pro Tips

### For Admins

✅ **Don't auto-ban** - Verify first
✅ **Ask players** - Could be legitimate
✅ **Document** - Note why alts exist
✅ **Use with freezing** - Freeze suspicious alts
✅ **Regular checks** - `/checkalt` on new players

### Server Rules

✅ **Be clear** - State alt policy in rules
✅ **Be fair** - Family members are OK
✅ **Be consistent** - Same rules for everyone
✅ **Communicate** - Explain to players

---

## 📈 Advanced Usage

### Auto-Actions (Future)

*Currently not implemented*

**Possible future features:**
- Auto-freeze alts after X accounts
- Auto-notify on Discord
- Whitelist for known good alts
- Blacklist for known bad alts

---

### Integration with Bans

**Manual workflow:**

```
1. Ban main account
2. Check alts: /checkalt MainPlayer
3. Ban all alts found
4. Update ban reason with alt info
```

---

## 📊 Reports

### Quick Check

```
/checkalt Steve
```

**Shows:**
- Player name
- IP address
- Total accounts on IP
- List of all accounts
- Online/offline status
- Main/alt designation

---

### Detailed View

Check `players.yml`:

```yaml
players:
  steve-uuid:
    last-ip: "192.168.1.100"
    
  alex-uuid:
    last-ip: "192.168.1.100"
    alt-of: "steve-uuid"
    detected-date: 1634567890
    
ip-tracking:
  192_168_1_100:
    - steve-uuid
    - alex-uuid
```

---

## 🔒 Privacy & GDPR

### Data Stored

**Per player:**
- UUID
- Last known IP
- Alt relationship (if alt)
- Detection date

**IP tracking:**
- IP address
- List of UUIDs

---

### Data Retention

**Currently:**
- Stored forever in `players.yml`

**To comply with deletion requests:**
1. `/unregister <player>` - Deletes all data
2. Or manually edit `players.yml`
3. Remove from `ip-tracking`

---

## 🔗 Related Pages

- [Admin Commands](Admin-Commands) - `/checkalt` command
- [Security Best Practices](Security-Best-Practices) - How to handle alts
- [Configuration](Configuration) - Alt detection settings

---

[← Back to Discord Integration](Discord-Integration) | [Next: Player Management →](Player-Management)


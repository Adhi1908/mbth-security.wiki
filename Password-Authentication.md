# 🔐 Password Authentication

Complete guide to the password authentication system in MBTH Login Security.

---

## 📋 Overview

MBTH Login Security uses **SHA-256 encryption** to securely hash and store player passwords. Passwords are never stored in plain text, ensuring maximum security.

---

## 🔒 Security Features

### SHA-256 Hashing
- Industry-standard encryption
- One-way hashing (cannot be reversed)
- Unique hash for each password
- 256-bit security

### Password Storage
```yaml
players:
  uuid-here:
    password: "a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3"
    # This is "123" hashed - actual password never stored!
```

### Protection During Login
While not authenticated, players:
- ❌ Cannot move (X/Z coordinates)
- ❌ Cannot chat
- ❌ Cannot use commands (except /login, /register)
- ❌ Cannot interact with world
- ❌ Cannot take damage
- ❌ Cannot open inventories

---

## 👤 Player Commands

### Registration

**Command:** `/register <password> <confirm-password>`

**Aliases:** `/reg`

**Example:**
```
/register MySecurePass123 MySecurePass123
```

**Requirements:**
- Password must be at least 4 characters
- Both passwords must match
- Player must not be already registered

**Success:**
```
✔ Successfully registered!
Your account is now secured.
```

---

### Login

**Command:** `/login <password>`

**Aliases:** `/l`

**Example:**
```
/login MySecurePass123
```

**What happens:**
1. Password is hashed
2. Compared with stored hash
3. If match: Player authenticated
4. Movement/chat unlocked
5. Session started (if enabled)

**Success:**
```
✔ Successfully logged in!
Welcome back to [Server]!
```

**Failed attempt:**
```
✘ Incorrect password!
Attempts remaining: 2
```

---

### Change Password

**Command:** `/changepassword <old-password> <new-password> <confirm-new>`

**Aliases:** `/changepass`, `/chpass`

**Example:**
```
/changepassword OldPass123 NewPass456 NewPass456
```

**Requirements:**
- Must be logged in
- Old password must be correct
- New password at least 4 characters
- New passwords must match

**Success:**
```
✔ Password changed successfully!
```

---

## 👑 Admin Commands

### Reset Password

**Command:** `/resetpassword <player> <new-password>`

**Example:**
```
/resetpassword Steve temp123
```

**What it does:**
- Changes player's password
- Kicks player if online
- Tells them new password
- Logs action to console

**Player sees:**
```
✦ MBTH Security ✦

Your password has been reset by an administrator.
New password: temp123

Please rejoin and use /login temp123
Then change your password with /changepassword
```

---

## ⚙️ Configuration

### Maximum Login Attempts

```yaml
max-login-attempts: 3
```

**What it does:**
- Limits failed login attempts
- Kicks player after max attempts
- Prevents brute force attacks

**Recommended values:**
- Lenient: `5`
- Normal: `3`
- Strict: `2`

---

### Login Timeout

```yaml
login-timeout-seconds: 60
```

**What it does:**
- Time limit to authenticate
- Kicks if player doesn't login in time
- Prevents AFK on login screen

**Recommended values:**
- Fast: `30` seconds
- Normal: `60` seconds
- Slow: `120` seconds

---

### Session System

```yaml
session:
  enabled: true
  duration-minutes: 30
```

**What it does:**
- Remembers authenticated players
- Auto-login on reconnect
- Expires after duration

**How it works:**
1. Player logs in successfully
2. Session created with expiry time
3. Player disconnects
4. Player rejoins within duration
5. Auto-logged in!

**Benefits:**
- ✅ Convenience for players
- ✅ Faster reconnection
- ✅ Better user experience

---

## 🔐 Password Requirements

### Current Requirements
- **Minimum length:** 4 characters
- **Maximum length:** Unlimited
- **Characters allowed:** Any

### Best Practices

**For Players:**
✅ Use at least 8 characters
✅ Mix letters and numbers
✅ Don't reuse Minecraft passwords
✅ Don't share passwords

**For Admins:**
✅ Encourage strong passwords
✅ Set reasonable timeout
✅ Monitor failed attempts
✅ Use Discord webhooks for alerts

---

## 🚨 Security Events

### Failed Login Attempts

When a player fails to login:

1. **Attempt counter increases**
   ```
   Attempts: 1/3
   ```

2. **Player warned**
   ```
   ✘ Incorrect password!
   Attempts remaining: 2
   ```

3. **If max reached:**
   ```
   Player kicked: "Too many failed login attempts!"
   ```

4. **Discord notification (if enabled)**
   ```
   ⚠️ Steve failed login attempt (3/3)
   ```

---

### Successful Login

1. **Authentication granted**
2. **Restrictions removed**
3. **Session created**
4. **Console log:**
   ```
   [MBTH Login Security] Steve logged in successfully
   ```

5. **Discord notification:**
   ```
   🔓 Steve logged in successfully (Password)
   ```

---

## 🛡️ Attack Prevention

### Brute Force Protection

**How it works:**
1. Player has max 3 attempts (default)
2. Each wrong password = 1 attempt
3. After 3 attempts = kicked
4. Must rejoin to try again

**Why it's effective:**
- Slows down attackers
- Alerts admins (via Discord)
- Logged to console
- Player reconnect delay

---

### Session Hijacking Prevention

**How it works:**
1. Session tied to UUID
2. Timeout enforced
3. Cleared on server restart
4. IP tracking (optional)

---

## 📊 Login Flow

### First Time Join

```
1. Player joins server
   ↓
2. Plugin detects: Not registered
   ↓
3. Shows registration prompt
   ↓
4. Player: /register pass pass
   ↓
5. Password hashed & saved
   ↓
6. Player authenticated
   ↓
7. If PIN required: Open PIN vault
   ↓
8. Player can play!
```

---

### Returning Player (No Session)

```
1. Player joins server
   ↓
2. Plugin checks: Registered? Yes
   ↓
3. Session valid? No
   ↓
4. Shows login prompt
   ↓
5. Player: /login password
   ↓
6. Hash compared
   ↓
7. If match: Authenticated
   ↓
8. If PIN exists: Verify PIN
   ↓
9. Player can play!
```

---

### Returning Player (With Session)

```
1. Player joins server
   ↓
2. Plugin checks session
   ↓
3. Session valid? Yes
   ↓
4. Auto-authenticated!
   ↓
5. Player can play immediately!
```

---

## 🎨 Custom Messages

All password messages are customizable in `config.yml`:

```yaml
messages:
  # Registration
  register-prompt: "&eWelcome! Please register with &a/register <password> <confirm>"
  register-success: "&a&l✔ Successfully registered!"
  
  # Login
  login-prompt: "&eWelcome back! Please login with &a/login <password>"
  login-success: "&a&l✔ Successfully logged in!"
  
  # Errors
  incorrect-password: "&c&l✘ Incorrect password!"
  too-many-attempts: "&cToo many failed attempts!"
  
  # Welcome
  welcome-back: "&7Welcome back to {server}!"
  welcome-registered: "&7Your account is now secured."
```

---

## 🐛 Troubleshooting

### Can't Register

**Issue:** `/register` doesn't work

**Solutions:**
1. Check if already registered: `/checkalt <you>`
2. Check password length (min 4 chars)
3. Make sure passwords match
4. Check console for errors

---

### Can't Login

**Issue:** Correct password but can't login

**Solutions:**
1. Check caps lock
2. Verify password in `players.yml` exists
3. Try password reset: `/resetpassword <you> newpass`
4. Check console logs

---

### Kicked for Timeout

**Issue:** Kicked before can login

**Solutions:**
1. Increase timeout in config:
   ```yaml
   login-timeout-seconds: 120
   ```
2. Check for lag/connection issues
3. Use faster login method (PIN)

---

### Session Not Working

**Issue:** Must login every time

**Solutions:**
1. Check config:
   ```yaml
   session:
     enabled: true
     duration-minutes: 30
   ```
2. Verify `players.yml` has session data
3. Check if server restarted (clears sessions)
4. Try `/mbthlsreload`

---

## 📈 Statistics & Monitoring

### Console Logs

```
[MBTH Login Security] Steve registered new account
[MBTH Login Security] Steve logged in successfully
[MBTH Login Security] Steve failed login attempt (1/3)
[MBTH Login Security] Steve kicked for too many attempts
```

---

### Discord Webhooks

Enable monitoring with Discord:

```yaml
discord:
  enabled: true
  login-webhook: "YOUR_WEBHOOK_URL"
  log-failed-attempts: true
```

**You'll receive:**
- 🟢 Successful logins
- 🔵 New registrations
- 🔴 Failed attempts
- 🔴 Player kicks

---

## 💡 Pro Tips

### For Players
✅ Use a password manager
✅ Don't share your password
✅ Change password if compromised
✅ Use PIN for faster login

### For Admins
✅ Enable Discord webhooks
✅ Monitor failed attempts
✅ Set reasonable timeouts
✅ Keep session duration balanced
✅ Regular `players.yml` backups

---

## 🔗 Related Pages

- [PIN Code System](PIN-System) - Extra security layer
- [Session Management](Configuration#session-management) - Auto-login
- [Premium Detection](Premium-Detection) - Auto-auth for paid accounts
- [Admin Commands](Admin-Commands) - Password reset & more

---

[← Back to Home](Home) | [Next: PIN System →](PIN-System)


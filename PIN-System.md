# 📱 PIN Code System

Complete guide to the PIN authentication system with GUI vault in MBTH Login Security.

---

## 📋 Overview

The **PIN Code System** adds an extra layer of security to your server with a beautiful graphical PIN vault featuring custom balloon number heads.

### Key Features
- 🎨 **GUI-Based Entry** - Beautiful graphical interface
- 🎈 **Balloon Number Heads** - Custom textured heads for numbers
- 🔢 **4-Digit PIN** - Quick and secure
- ⚡ **Fast Login** - Faster than typing passwords
- 🔒 **Optional/Mandatory** - Your choice
- 🎯 **Separate Attempts** - Independent from password attempts

---

## 🎮 How It Works

### For Players

#### Setup PIN (First Time)

After registering, if PIN is required:

1. **Message appears:**
   ```
   ⚠ PIN REQUIRED
   You must setup a PIN to secure your account.
   Opening PIN Vault...
   ```

2. **GUI Opens automatically:**
   ```
   ┌─────────────────────────────────────┐
   │  ✦ Setup PIN Vault ✦                │
   ├─────────────────────────────────────┤
   │  PIN: ○ ○ ○ ○                       │
   │                                     │
   │   [1] [2] [3]                       │
   │   [4] [5] [6]                       │
   │   [7] [8] [9]                       │
   │       [0]                           │
   │                                     │
   │  [CLEAR]      [SUBMIT]              │
   └─────────────────────────────────────┘
   ```

3. **Click numbers** to enter your PIN
4. **Click SUBMIT** when done
5. **Success!** You're logged in

#### Login with PIN

If you have a PIN:

1. **Choose login method:**
   ```
   ✦ Choose Login Method ✦
   
   🚪 Login with PIN
   Use your secure PIN code
   
   📄 Login with Password
   Use your account password
   ```

2. **Click "Login with PIN"**
3. **Enter PIN in GUI**
4. **You're in!**

---

## ⚙️ Configuration

### Enable/Disable PIN System

```yaml
pin-code:
  enabled: true
```

**Options:**
- `true` - PIN system available
- `false` - PIN system disabled

---

### Make PIN Mandatory

```yaml
pin-code:
  required: true
```

**Options:**
- `true` - All players MUST set up PIN
- `false` - PIN is optional

**When mandatory:**
- Players can't skip PIN setup
- Must create PIN after registration
- Vault reopens if closed

---

### PIN Length

```yaml
pin-code:
  length: 4
```

**Options:**
- `4` - Four digits (recommended)
- `6` - Six digits (more secure)
- `8` - Eight digits (maximum security)

**Examples:**
- 4 digits: `1234`
- 6 digits: `123456`
- 8 digits: `12345678`

---

### Maximum Attempts

```yaml
pin-code:
  max-attempts: 3
```

**Options:** Any positive number

**What it does:**
- Limits wrong PIN attempts
- Kicks after max attempts
- Separate from password attempts

---

## 🎨 GUI PIN Vault

### Visual Design

The PIN vault features:

**Number Buttons (0-9):**
- 🎈 Custom balloon head textures
- 🔵 Light blue glass pane backgrounds
- ✨ Beautiful 3D appearance
- 📱 Touch-friendly layout

**Control Buttons:**
- 🔴 **CLEAR** - Red X head (reset input)
- 🟢 **SUBMIT** - Green checkmark head (confirm)

**Display:**
- Shows current input as dots
- ● = Entered digit
- ○ = Empty slot

---

### Layout

```
Row 1: [Display] PIN: ● ● ○ ○
Row 2: (decorative glass)
Row 3: [1] [2] [3]
Row 4: [4] [5] [6]
Row 5: [7] [8] [9]
Row 6: [0] in center
Row 7: [CLEAR] [SUBMIT]
```

---

## 👤 Player Commands

### Setup PIN

**Command:** `/setuppin <pin> <confirm-pin>`

**Aliases:** `/setpin`, `/createpin`

**Example:**
```
/setuppin 1234 1234
```

**Requirements:**
- Must be logged in (password)
- PIN enabled in config
- PIN must be correct length
- Both PINs must match

**Success:**
```
✔ PIN code setup successfully!
Your account now has an extra layer of security.
You will be asked for this PIN after logging in.
```

---

### Verify PIN

**Command:** `/verifypin <pin>`

**Aliases:** `/pin`, `/enterpin`

**Example:**
```
/verifypin 1234
```

**When to use:**
- After password login (if you have PIN)
- Alternative to GUI vault

**Success:**
```
✔ PIN verified successfully!
Welcome back to [Server]!
```

**Failed:**
```
✘ Incorrect PIN!
Attempts remaining: 2
```

---

### Change PIN

**Command:** `/changepin <old-pin> <new-pin> <confirm-new>`

**Aliases:** `/modifypin`

**Example:**
```
/changepin 1234 5678 5678
```

**Requirements:**
- Must be fully authenticated
- Old PIN must be correct
- New PIN must be valid length
- New PINs must match

**Success:**
```
✔ PIN changed successfully!
```

---

## 👑 Admin Commands

### Reset PIN

**Command:** `/resetpin <player>`

**Aliases:** `/pinreset`

**Example:**
```
/resetpin Steve
```

**What it does:**
- Removes player's PIN
- Player can create new PIN
- Logs action to console
- Notifies player if online

**Player sees:**
```
⚠ Your PIN has been reset by an administrator!
Use /setuppin to create a new PIN.
```

**Console:**
```
[SECURITY] PIN reset for Steve by AdminName
```

---

## 🔄 Login Methods

### With Login Choice (enabled)

```yaml
login-method-choice:
  enabled: true
```

**Player sees GUI:**
```
┌─────────────────────────────┐
│  ✦ Choose Login Method ✦    │
├─────────────────────────────┤
│                             │
│  🚪 Login with PIN          │
│  Use your secure PIN code   │
│                             │
│  📄 Login with Password     │
│  Use your account password  │
│                             │
└─────────────────────────────┘
```

**Options:**
- Click **PIN** → Opens PIN vault
- Click **Password** → Shows `/login` prompt

---

### Without Login Choice (disabled)

```yaml
login-method-choice:
  enabled: false
```

**Player sees:**
```
Welcome back! Please login.
Use: /login <password>
```

**After password login:**
- If has PIN → Opens PIN vault automatically
- If no PIN → Fully logged in

---

## 🎯 PIN vs Password

| Feature | PIN | Password |
|---------|-----|----------|
| **Speed** | ⚡ Very Fast (4 digits) | 🐢 Slower (typing) |
| **Security** | 🔒 Good (10,000 combos) | 🔐 Better (unlimited) |
| **GUI** | ✅ Yes (Beautiful vault) | ❌ No (Command only) |
| **Convenience** | ✅ Easy to remember | ⚠️ Need to remember long text |
| **Mobile Friendly** | ✅ Yes (Click numbers) | ❌ Harder on mobile |
| **Brute Force** | ⚠️ 10,000 attempts max | ✅ Nearly impossible |

---

## 🛡️ Security Features

### Attempt Limiting

```yaml
pin-code:
  max-attempts: 3
```

**How it works:**
1. Player enters wrong PIN: Attempt 1/3
2. Player enters wrong PIN again: Attempt 2/3
3. Player enters wrong PIN final: Attempt 3/3
4. **Player kicked!**

**Benefits:**
- Prevents brute force
- 10,000 possible 4-digit PINs
- Only 3 attempts = Very secure

---

### Mandatory PIN Mode

```yaml
pin-code:
  required: true
```

**What happens:**
1. Player registers account
2. **PIN vault opens automatically**
3. Player **MUST** create PIN
4. Vault **reopens if closed**
5. Cannot play until PIN set

**Use case:**
- Maximum security servers
- High-value servers
- Strict authentication

---

### Optional PIN Mode

```yaml
pin-code:
  required: false
```

**What happens:**
1. Player registers account
2. Can **choose** to setup PIN
3. Use `/setuppin` command
4. Or skip PIN entirely

**Use case:**
- Casual servers
- User convenience
- Flexible security

---

## 🎨 Customization

### PIN Vault Appearance

The vault uses:

**Balloon Textures:**
```
Number 0: Blue balloon with "0"
Number 1: Blue balloon with "1"
... through ...
Number 9: Blue balloon with "9"
```

**Glass Panes:**
- Light blue stained glass
- Matches balloon theme
- Clean, modern look

**Buttons:**
- CLEAR: Red X textured head
- SUBMIT: Green checkmark head

---

### Custom Messages

```yaml
messages:
  pin-prompt: "&eEnter your PIN with &a/verifypin <pin>"
  pin-setup-prompt: "&eSetup your PIN with &a/setuppin <pin> <confirm>"
  pin-verified: "&a&l✔ PIN verified successfully!"
  incorrect-pin: "&c&l✘ Incorrect PIN!"
```

---

## 📊 PIN Workflows

### Setup Flow (Mandatory)

```
Player registers
    ↓
Password saved
    ↓
PIN required? Yes
    ↓
Walk speed = 0 (frozen)
    ↓
PIN Vault opens
    ↓
Player enters PIN
    ↓
Player clicks SUBMIT
    ↓
PIN saved (hashed)
    ↓
Walk speed restored
    ↓
Player can play!
```

---

### Login Flow (With PIN)

```
Player joins
    ↓
Login method choice?
    ↓
Player chooses PIN
    ↓
PIN Vault opens
    ↓
Player enters PIN
    ↓
PIN verified
    ↓
Authenticated!
```

---

### Login Flow (Password → PIN)

```
Player joins
    ↓
/login password
    ↓
Password verified
    ↓
Has PIN? Yes
    ↓
PIN Vault opens
    ↓
PIN verified
    ↓
Fully authenticated!
```

---

## 🐛 Troubleshooting

### PIN Vault Won't Open

**Solutions:**
1. Check config:
   ```yaml
   pin-code:
     enabled: true
   ```
2. Verify player has PIN: Check `players.yml`
3. Check for inventory conflicts
4. Look for errors in console

---

### Can't Close PIN Vault

**This is intentional!**

If PIN is mandatory:
- Vault reopens when closed
- Must complete PIN setup
- Cannot skip

**To disable:**
```yaml
pin-code:
  required: false
```

---

### Forgot PIN

**For Players:**
Ask admin to reset your PIN

**For Admins:**
```
/resetpin PlayerName
```

Player can then setup new PIN

---

### PIN Not Saving

**Solutions:**
1. Check console for errors
2. Verify `players.yml` permissions
3. Try `/mbthlsreload`
4. Check disk space

---

## 💡 Pro Tips

### For Players
✅ Use memorable but unique PIN
✅ Don't use 0000, 1234, etc.
✅ Don't share your PIN
✅ Use PIN for quick login
✅ Use password for security

### For Admins
✅ Make PIN optional for casual servers
✅ Make PIN mandatory for strict security
✅ Set reasonable attempt limits
✅ Monitor PIN failures via Discord
✅ Test PIN vault before requiring

---

## 📈 Advanced Configuration

### Hybrid Security

**Scenario:** Optional PIN, but encouraged

```yaml
pin-code:
  enabled: true
  required: false  # Optional
  
messages:
  welcome-registered: "&7Account secured! &aSetup PIN for faster login: &e/setuppin"
```

**Result:**
- Players can choose
- Encouraged to use PIN
- Better UX

---

### Maximum Security

**Scenario:** Mandatory everything

```yaml
pin-code:
  enabled: true
  required: true   # Mandatory
  length: 6        # Longer PIN
  max-attempts: 2  # Fewer attempts
  
login-method-choice:
  enabled: false   # Force password first
```

**Result:**
- Password required first
- Then mandatory 6-digit PIN
- Maximum protection

---

## 🔗 Related Pages

- [Password Authentication](Password-Authentication) - Primary auth
- [Login Method Choice](Configuration#login-method-choice) - Choose PIN/Password
- [Admin Commands](Admin-Commands) - Reset PINs
- [Configuration](Configuration) - All PIN settings

---

[← Back to Password Auth](Password-Authentication) | [Next: Premium Detection →](Premium-Detection)


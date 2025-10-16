# 🔌 API Documentation

Developer guide for integrating with MBTH Login Security.

---

## 📋 Overview

This guide is for plugin developers who want to integrate their plugins with MBTH Login Security.

**Current Status:** API is not yet published. This page describes the future API.

---

## ⚠️ Note

The API is currently in development. This documentation describes the planned API structure.

**Planned for:** Version 1.1.0+

---

## 🚀 Getting Started (Future)

### Add Dependency

**Maven:**
```xml
<dependency>
    <groupId>com.mbth.loginsecurity</groupId>
    <artifactId>MBTHLoginSecurity</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

**Gradle:**
```gradle
dependencies {
    compileOnly 'com.mbth.loginsecurity:MBTHLoginSecurity:1.0.0'
}
```

---

### plugin.yml

```yaml
depend: [MBTHLoginSecurity]
# or
softdepend: [MBTHLoginSecurity]
```

---

## 📚 API Classes (Planned)

### MBTHLoginSecurityAPI

**Main API class:**

```java
import com.mbth.loginsecurity.api.MBTHLoginSecurityAPI;

public class YourPlugin extends JavaPlugin {
    private MBTHLoginSecurityAPI mbthAPI;
    
    @Override
    public void onEnable() {
        Plugin mbth = getServer().getPluginManager().getPlugin("MBTHLoginSecurity");
        if (mbth != null && mbth.isEnabled()) {
            mbthAPI = MBTHLoginSecurityAPI.getInstance();
            getLogger().info("MBTH Login Security API hooked!");
        }
    }
}
```

---

## 🔐 Authentication Methods

### Check if Player is Authenticated

```java
boolean isAuthenticated(Player player);
```

**Example:**
```java
Player player = ...;
if (mbthAPI.isAuthenticated(player)) {
    // Player has logged in with password
} else {
    // Player needs to login
}
```

---

### Check if Player is Fully Authenticated

```java
boolean isFullyAuthenticated(Player player);
```

**Checks both password AND PIN verification**

**Example:**
```java
if (mbthAPI.isFullyAuthenticated(player)) {
    // Player has completed all auth (password + PIN)
    // Safe to allow actions
}
```

---

### Check if Player is Registered

```java
boolean isRegistered(UUID uuid);
```

**Example:**
```java
UUID uuid = player.getUniqueId();
if (mbthAPI.isRegistered(uuid)) {
    // Player has an account
} else {
    // Player needs to register
}
```

---

## 📱 PIN Methods

### Check if Player Has PIN

```java
boolean hasPin(UUID uuid);
```

**Example:**
```java
if (mbthAPI.hasPin(player.getUniqueId())) {
    // Player has set up a PIN
}
```

---

### Check if PIN is Verified

```java
boolean isPinVerified(Player player);
```

**Example:**
```java
if (mbthAPI.isPinVerified(player)) {
    // Player has entered correct PIN this session
}
```

---

## ⭐ Premium Methods

### Check if Player is Premium

```java
boolean isPremiumPlayer(Player player);
```

**Example:**
```java
if (mbthAPI.isPremiumPlayer(player)) {
    // Player has genuine Minecraft account
    // Auto-authenticated if premium-bypass enabled
}
```

---

## 👥 Alt Detection Methods

### Get Alt Accounts

```java
List<UUID> getAltAccounts(UUID uuid);
```

**Example:**
```java
UUID playerUUID = player.getUniqueId();
List<UUID> alts = mbthAPI.getAltAccounts(playerUUID);

if (!alts.isEmpty()) {
    player.sendMessage("You have " + alts.size() + " alt accounts");
}
```

---

### Get Main Account

```java
UUID getMainAccount(UUID uuid);
```

**Example:**
```java
UUID mainUUID = mbthAPI.getMainAccount(player.getUniqueId());
if (!mainUUID.equals(player.getUniqueId())) {
    // This is an alt account
    OfflinePlayer main = Bukkit.getOfflinePlayer(mainUUID);
    player.sendMessage("Main account: " + main.getName());
}
```

---

## 🔒 Account Status Methods

### Check if Account is Frozen

```java
boolean isFrozen(UUID uuid);
```

**Example:**
```java
if (mbthAPI.isFrozen(player.getUniqueId())) {
    // Account is frozen - can't login
}
```

---

## 📊 Session Methods

### Check if Session is Valid

```java
boolean hasValidSession(UUID uuid);
```

**Example:**
```java
if (mbthAPI.hasValidSession(player.getUniqueId())) {
    // Player has active session
    // Will auto-login on join
}
```

---

### Get Session End Time

```java
long getSessionEndTime(UUID uuid);
```

**Returns:** Timestamp (milliseconds) when session expires

**Example:**
```java
long endTime = mbthAPI.getSessionEndTime(player.getUniqueId());
if (endTime > System.currentTimeMillis()) {
    long remaining = (endTime - System.currentTimeMillis()) / 1000 / 60;
    player.sendMessage("Session valid for " + remaining + " more minutes");
}
```

---

## 🎯 Events API

### AuthenticationEvent

**Fired when player completes password login:**

```java
import com.mbth.loginsecurity.api.events.AuthenticationEvent;

@EventHandler
public void onAuth(AuthenticationEvent event) {
    Player player = event.getPlayer();
    
    // Player just logged in with password
    player.sendMessage("Welcome back!");
}
```

**Methods:**
- `Player getPlayer()`
- `boolean isCancelled()`
- `void setCancelled(boolean)`

---

### PINVerificationEvent

**Fired when player verifies PIN:**

```java
import com.mbth.loginsecurity.api.events.PINVerificationEvent;

@EventHandler
public void onPinVerify(PINVerificationEvent event) {
    Player player = event.getPlayer();
    
    // Player just verified PIN
    // Now fully authenticated
}
```

---

### RegistrationEvent

**Fired when player registers:**

```java
import com.mbth.loginsecurity.api.events.RegistrationEvent;

@EventHandler
public void onRegister(RegistrationEvent event) {
    Player player = event.getPlayer();
    
    // New player registered
    broadcastMessage(player.getName() + " joined the server!");
}
```

---

### FailedLoginEvent

**Fired on failed login attempt:**

```java
import com.mbth.loginsecurity.api.events.FailedLoginEvent;

@EventHandler
public void onFailedLogin(FailedLoginEvent event) {
    Player player = event.getPlayer();
    int attempts = event.getAttempts();
    int maxAttempts = event.getMaxAttempts();
    
    if (attempts >= maxAttempts - 1) {
        // Notify admins - player about to be kicked
        notifyAdmins(player.getName() + " is about to be kicked!");
    }
}
```

**Methods:**
- `Player getPlayer()`
- `int getAttempts()`
- `int getMaxAttempts()`

---

### AccountFreezeEvent

**Fired when account is frozen:**

```java
import com.mbth.loginsecurity.api.events.AccountFreezeEvent;

@EventHandler
public void onAccountFreeze(AccountFreezeEvent event) {
    UUID playerUUID = event.getPlayerUUID();
    String adminName = event.getAdminName();
    
    // Account was frozen by admin
    logToDatabase(playerUUID, "Frozen by " + adminName);
}
```

**Methods:**
- `UUID getPlayerUUID()`
- `String getAdminName()`
- `boolean isCancelled()`
- `void setCancelled(boolean)`

---

## 🔧 Utility Methods

### Force Logout

```java
void forceLogout(Player player);
```

**Example:**
```java
// Force player to re-authenticate
mbthAPI.forceLogout(player);
player.sendMessage("Please login again");
```

---

### Authenticate Player Programmatically

```java
void authenticatePlayer(Player player);
```

**Example:**
```java
// Auto-authenticate (use carefully!)
mbthAPI.authenticatePlayer(player);
```

⚠️ **Warning:** Only use if you've verified the player yourself!

---

## 📝 Example Integrations

### Example 1: Economy Plugin

**Only allow trading if fully authenticated:**

```java
public class MyEconomyPlugin extends JavaPlugin {
    private MBTHLoginSecurityAPI mbthAPI;
    
    @Override
    public void onEnable() {
        Plugin mbth = getServer().getPluginManager().getPlugin("MBTHLoginSecurity");
        if (mbth != null) {
            mbthAPI = MBTHLoginSecurityAPI.getInstance();
        }
    }
    
    public boolean canTrade(Player player) {
        if (mbthAPI != null) {
            return mbthAPI.isFullyAuthenticated(player);
        }
        return true; // Fallback if MBTH not installed
    }
}
```

---

### Example 2: Alt Checker

**Show alts in /whois command:**

```java
@Command("whois")
public void onWhois(Player sender, String[] args) {
    String targetName = args[0];
    Player target = Bukkit.getPlayer(targetName);
    
    if (target == null) return;
    
    sender.sendMessage("=== " + target.getName() + " ===");
    
    if (mbthAPI != null) {
        List<UUID> alts = mbthAPI.getAltAccounts(target.getUniqueId());
        if (!alts.isEmpty()) {
            sender.sendMessage("Alt Accounts: " + alts.size());
            for (UUID altUUID : alts) {
                OfflinePlayer alt = Bukkit.getOfflinePlayer(altUUID);
                sender.sendMessage("  - " + alt.getName());
            }
        }
    }
}
```

---

### Example 3: Auto-Auth for Staff

**Auto-authenticate staff members:**

```java
@EventHandler(priority = EventPriority.LOWEST)
public void onStaffJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();
    
    if (player.hasPermission("staff.autoauth")) {
        // Wait for MBTH to load
        Bukkit.getScheduler().runTaskLater(this, () -> {
            if (mbthAPI != null && !mbthAPI.isAuthenticated(player)) {
                mbthAPI.authenticatePlayer(player);
                player.sendMessage("Staff auto-authentication enabled");
            }
        }, 20L); // 1 second delay
    }
}
```

---

## 🎯 Best Practices

### Check for MBTH

**Always check if MBTH is installed:**

```java
if (mbthAPI == null) {
    // MBTH not installed
    // Use fallback behavior
    return;
}
```

---

### Use Soft Dependency

**Don't require MBTH:**

```yaml
# plugin.yml
softdepend: [MBTHLoginSecurity]
```

**Handle both cases:**
```java
if (mbthAPI != null) {
    // MBTH installed - use API
} else {
    // MBTH not installed - allow action
}
```

---

### Event Priority

**Listen early for auth events:**

```java
@EventHandler(priority = EventPriority.LOWEST)
public void onAuth(AuthenticationEvent event) {
    // Run before other plugins
}
```

---

## 🔮 Future API Features

### Planned for 1.2.0+

- **Database API** - Access player data
- **Statistics API** - Get login stats
- **Webhook API** - Custom Discord notifications
- **Admin API** - Programmatic admin actions
- **Config API** - Read/modify settings

---

## 📞 API Support

### Questions?

- **Discord:** [https://discord.gg/Q4xe2Uhksj](https://discord.gg/Q4xe2Uhksj)
- **GitHub:** [https://github.com/Adhi1908/mbth-security](https://github.com/Adhi1908/mbth-security)

### Request Features

Open an issue on GitHub with:
- What you want to do
- Why current API doesn't support it
- Example use case

---

## 📝 Version History

### 1.0.0
- ⚠️ No public API yet
- Internal methods only

### 1.2.0 (Future)
- ✨ Extended API
- Database access
- Statistics
- Admin methods

---

## 🔗 Related Pages

- [Home](Home) - Plugin overview
- [Configuration](Configuration) - Settings
- [Advanced Configuration](Advanced-Configuration) - Expert tips

---

[← Back to Troubleshooting](Troubleshooting) | [Home](Home)


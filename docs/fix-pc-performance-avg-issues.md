# Fix PC Performance Issues After Installing AVG Products

## Problem Summary

After installing **AVG TuneUp**, **AVG Internet Security**, and **AVG AntiTrack**, the PC experiences:
- Extremely slow internet browsing (pages failing to load, ERR_NETWORK_CHANGED, ERR_CONNECTION_CLOSED errors)
- General system slowness (menu lag, music playback glitches, constant pauses)
- WiFi appears broken even though other devices work fine on the same network
- Issues started after reboot following AVG installation

## Root Cause Analysis

### 1. AVG AntiTrack Is Breaking Network Connections
AVG AntiTrack works by **intercepting and modifying all browser traffic** to randomize your fingerprint. This:
- Injects itself as a proxy between your browser and the internet
- Causes `ERR_NETWORK_CHANGED` errors because it resets connections during fingerprint randomization cycles
- Causes `ERR_CONNECTION_CLOSED` errors when its proxy fails to relay traffic properly
- The "Browser protection" feature modifies browser settings and injects extensions that slow page loads

### 2. Multiple Security Products Conflicting
Running **AVG Internet Security** alongside **Kaspersky Password Manager** (visible in screenshots) creates conflicts:
- Both products hook into system-level network and file operations
- Their real-time scanning overlaps, causing double-scanning of every file and network request
- Browser extensions from both products compete for control

### 3. Triple AVG Products = Triple Resource Drain
Each AVG product runs multiple background services:
- **AVG Internet Security**: Real-time file shield, web shield, email shield, firewall
- **AVG TuneUp**: Background optimization, startup scanning, bloatware detection
- **AVG AntiTrack**: Browser proxy, fingerprint randomization timer, browser monitoring

Combined, these can easily consume 1-2 GB of RAM and significant CPU, especially right after boot.

---

## Fix Steps (In Order of Priority)

### STEP 1: Disable AVG AntiTrack Browser Protection (Immediate Relief)

This is the #1 cause of your internet issues.

1. Open **AVG AntiTrack** (visible in your taskbar)
2. Click on **"Browser protection"**
3. **Disable protection** for all browsers (Chrome, Edge, Firefox, etc.)
4. Click on **"Anti-tracking"** and toggle it **OFF** temporarily
5. Test browsing - pages should load significantly faster immediately

If you want to keep AntiTrack installed but functional:
- Turn OFF "Browser protection" permanently (this is what breaks connections)
- You can leave "Anti-tracking" on at a reduced level
- Turn OFF "System privacy" (it's already off per your screenshots)

### STEP 2: Disable AVG Web Shield Temporarily (Test Network Speed)

AVG Internet Security's Web Shield also scans all web traffic:

1. Open **AVG Internet Security**
2. Click on **"Web & Email"** protection
3. Toggle **"Web Shield"** to OFF temporarily
4. Choose "Stop for 10 minutes" to test
5. Try loading websites - if they load fast, Web Shield is also contributing to slowness

If this helps:
- Re-enable Web Shield but go to **Menu > Settings > Protection > Web Shield**
- Under **"Scanning"**, uncheck **"Enable HTTPS scanning"** - this is the most resource-intensive feature
- This still protects you from malicious downloads while reducing the traffic interception overhead

### STEP 3: Uninstall AVG AntiTrack (Recommended)

AVG AntiTrack provides minimal real security benefit and causes the most problems:

1. Press **Windows key**, type **"Add or remove programs"**
2. Search for **"AVG AntiTrack"**
3. Click **Uninstall**
4. Restart your PC
5. Your browser fingerprint protection can be replaced by free, lightweight alternatives:
   - Use Firefox with **Enhanced Tracking Protection** set to "Strict" (built-in, free)
   - Install **uBlock Origin** browser extension (free, lightweight)
   - These provide better protection with zero performance impact

### STEP 4: Remove Conflicting Security Products

Do NOT run Kaspersky and AVG products simultaneously:

1. **Choose one**: Either keep AVG Internet Security OR Kaspersky, not both
2. If keeping AVG: Uninstall Kaspersky Password Manager and any other Kaspersky products
3. If keeping Kaspersky: Uninstall all AVG products
4. Restart after uninstalling

**Note**: Windows Defender (built-in) is genuinely excellent in 2026 and is free. You could uninstall both third-party security suites and rely on Windows Defender + a good ad blocker (uBlock Origin) for equivalent protection with far less overhead.

### STEP 5: Reduce AVG TuneUp Background Activity

If you keep AVG TuneUp:

1. Open **AVG TuneUp**
2. Go to **Settings** (gear icon)
3. Disable **"Automatic Maintenance"** - this runs background scans that cause the pauses and music glitches
4. Disable **"Sleep Mode"** background monitoring if you don't need it
5. Set scans to **manual only** - run them when you're not using the PC

### STEP 6: Check Startup Programs

Multiple AVG products add startup entries that slow boot and consume resources:

1. Press **Ctrl + Shift + Esc** to open Task Manager
2. Click the **"Startup"** tab
3. Look for these and disable non-essential ones:
   - `AVG TuneUp` - can be disabled (run manually when needed)
   - `AVG AntiTrack` - disable if you haven't uninstalled it yet
   - `Kaspersky Password Manager` - disable if uninstalling Kaspersky
4. Keep **AVG Internet Security** enabled at startup if you're keeping it as your antivirus

### STEP 7: Clear Browser State After AVG AntiTrack Changes

AVG AntiTrack modifies browser proxy settings and installs extensions:

1. Open **Chrome** (or your browser)
2. Go to **Settings > Extensions** and remove any AVG-related extensions
3. Go to **Settings > System** and make sure "Use a proxy" is OFF (or set to automatic)
4. Go to **Settings > Privacy and Security > Clear browsing data**
5. Clear **"Cached images and files"** and **"Cookies"** (you'll need to log in to sites again)
6. Restart the browser

### STEP 8: Windows Network Reset (If Still Having Issues)

If browsing is still slow after the steps above, AVG may have left proxy/DNS settings behind:

1. Press **Windows key**, type **"cmd"**, right-click **Command Prompt** > **Run as administrator**
2. Run these commands one at a time:
   ```
   netsh winsock reset
   netsh int ip reset
   ipconfig /flushdns
   ipconfig /release
   ipconfig /renew
   ```
3. Restart your PC

---

## Recommended Final Configuration

For the best balance of security and performance:

| Keep | Remove | Why |
|------|--------|-----|
| AVG Internet Security (or Windows Defender) | AVG AntiTrack | AntiTrack causes network issues; browser-based alternatives are better |
| uBlock Origin (browser extension) | AVG TuneUp (optional) | TuneUp is useful for occasional cleanup but not needed running 24/7 |
| One password manager only | Duplicate security products | Pick either Kaspersky PM or switch to Bitwarden/1Password |

## Quick Verification Checklist

After making changes, verify everything is working:

- [ ] Websites load quickly in Chrome (test: google.com, ign.com, boards.ie)
- [ ] No ERR_NETWORK_CHANGED or ERR_CONNECTION_CLOSED errors
- [ ] Music plays without glitches or stuttering
- [ ] Right-click context menus appear instantly (no delay)
- [ ] Task Manager shows reasonable CPU usage at idle (under 10%)
- [ ] Task Manager shows reasonable RAM usage at idle (under 60%)
- [ ] Boot time is acceptable (under 2 minutes to usable desktop)

## If Problems Persist

If your PC is still slow after all the above:

1. **Check Task Manager** (Ctrl+Shift+Esc) > **"Processes"** tab > sort by CPU or Memory to find what's consuming resources
2. **Check disk health**: Open CMD as admin, run `wmic diskdrive get status` - if it says anything other than "OK", your hard drive may be failing
3. **Check for Windows updates**: Settings > Windows Update > Check for updates (a pending update can cause slowness)
4. **Consider an SSD upgrade**: If you're still on a traditional hard drive (HDD), upgrading to an SSD is the single biggest performance improvement you can make

# Aura 2.0 - Manual Installation Steps (Test Dashboard)

**⚠️ IMPORTANT:** This guide creates a **NEW TEST DASHBOARD** without modifying your existing setup.

---

## Prerequisites Check

Before starting, verify you have:
- ✅ Home Assistant 2024.10 or later (tested on 2026.11.0)
- ✅ Access to File Editor, Samba, or SSH
- ✅ Local copy of this repo at: `D:\code\aura-2-home-assistant\aura-2`

---

## Step 1: Install button-card (5 minutes)

**Only if you don't already have button-card:**

1. Open Home Assistant in browser
2. Go to: **Settings** → **Devices & services** → **Add-ons**
3. Click **Marketplace** (bottom right corner)
4. Search: `button-card`
5. Click **Install**
6. **Restart Home Assistant**
7. Wait for restart to complete (~2 minutes)

**Verify installation:**
- Settings → System → Repairs
- Should see no errors related to button-card

---

## Step 2: Copy motor.js to Home Assistant (3 minutes)

### File to copy:
```
From: D:\code\aura-2-home-assistant\aura-2\www\aura\motor.js
To:   /config/www/aura/motor.js (in Home Assistant)
```

### Method A: File Editor (Recommended)

1. **Open File Editor:**
   - Settings → Add-ons → Store
   - Search "File editor" if not installed
   - Install and start File editor
   - Click "Open Web UI"

2. **Create folder structure:**
   - Click folder icon (📁) in left sidebar
   - Navigate to root `/config/`
   - Right-click → New folder → Name: `www`
   - Enter `www` folder
   - Right-click → New folder → Name: `aura`

3. **Upload motor.js:**
   - Enter `aura` folder (should show `/config/www/aura/`)
   - Click upload icon (⬆️) in top toolbar
   - Browse to: `D:\code\aura-2-home-assistant\aura-2\www\aura\motor.js`
   - Select file and upload
   - Click **Save** (💾 icon)

4. **Verify file exists:**
   - You should see: `/config/www/aura/motor.js` (516 KB)

### Method B: Samba Share (Alternative)

1. **Open Windows Explorer**
2. In address bar, type: `\\your-ha-ip\config`
3. Navigate to: `www\` (create if missing)
4. Create folder: `aura\`
5. Copy `motor.js` from `D:\code\aura-2-home-assistant\aura-2\www\aura\` to `\\your-ha-ip\config\www\aura\`

### Method C: SSH/SCP (Advanced)

```bash
scp D:\code\aura-2-home-assistant\aura-2\www\aura\motor.js root@your-ha-ip:/config/www/aura/
```

**Verify URL is accessible:**
- Open browser: `http://your-ha-ip:8123/local/aura/motor.js`
- Should download or show JavaScript code

---

## Step 3: Prepare dashboard YAML (2 minutes)

### File to use:
```
D:\code\aura-2-home-assistant\aura-2\docs\english\aura_dashboard_english.yaml
```

1. **Open file in text editor:**
   - Right-click → Open with → Notepad++ / VS Code / Notepad
   - Select ALL content (Ctrl+A)
   - Copy to clipboard (Ctrl+C)

2. **Keep editor open** - you'll paste this in Step 4

---

## Step 4: Create test dashboard in Home Assistant (3 minutes)

1. **Navigate to Dashboards:**
   - Home Assistant → Settings → Dashboards

2. **Add new dashboard:**
   - Click **+ Add Dashboard** button (bottom right)

3. **Configure dashboard:**
   - Title: `Aura Test`
   - Icon: `mdi:home` (or leave default)
   - Show in sidebar: ✅ (checked)
   - Admin only: ☐ (unchecked, unless you want)
   - Click **Create**

4. **Open Raw Configuration Editor:**
   - Click on "Aura Test" in sidebar (opens blank dashboard)
   - Click **✏️ Edit** button (top right)
   - Click **⋮** (three dots menu, top right)
   - Select **"Raw configuration editor"**

5. **Paste YAML:**
   - **DELETE** everything currently in the editor (usually just `views: []`)
   - **PASTE** the full content from `aura_dashboard_english.yaml` (from Step 3)
   - Scroll to verify content was pasted (should be ~350+ lines)
   - Click **Save** (top right)

6. **Exit edit mode:**
   - Click **✕** or **Done** to close editor
   - Dashboard should now load with Aura interface

---

## Step 5: Verify Installation (2 minutes)

### Visual checks:

**Navigation (left sidebar or bottom menu):**
- ✅ Should show: Home, Lights, Blinds, Energy, Security, Weather, Household
- ✅ Text should be in **English**

**Home page:**
- ✅ Shows your entity data (lights, motion sensors, power, etc.)
- ✅ Theme selector visible (Light/Dark/Noir)

**Test navigation:**
- Click "Lights" → Should show lights grouped by room
- Click "Blinds" → Should show your covers
- Click "Security" → Should show motion sensors and cameras

**Test theme switching:**
- Find theme switcher (usually under Household)
- Try changing between Light, Dark, and Noir themes
- Interface colors should change immediately

---

## Step 6: Test Basic Functionality (5 minutes)

### SAFE to test:

**Lights:**
1. Go to Lights page
2. Click on "Balcony string light" (or any non-critical light)
3. Should toggle on/off
4. Verify light actually responds

**Theme switching:**
1. Navigate to Household page (if visible)
2. Or look for theme selector
3. Switch between themes: Light → Dark → Noir
4. Verify colors change

**Navigation:**
1. Click through all pages in sidebar
2. Verify each page loads correctly
3. Check for JavaScript errors (F12 → Console)

### DO NOT test (safety):

❌ **Garage activation** (if visible - it should NOT be)
❌ **Alarm controls** (if configured)
❌ **Any automation scripts**
❌ **"Turn off all" buttons** (unless you want to!)

---

## Step 7: Garage Safety Verification (1 minute)

**CRITICAL: Verify garage is NOT auto-detected**

1. Go to "Blinds" page
2. **Should NOT see:** Any garage door controls
3. **Should see:** Only your blinds/covers (livingroom, kitchen, stairs)

**This is correct!** Garage is intentionally excluded because:
- Your setup uses relay-based switch (non-standard)
- Configuration has `_portar_auto: false`
- Configuration has `_garage: []` (empty)

**Continue using your existing dashboard for garage control.**

---

## Troubleshooting

### Dashboard is blank
**Problem:** White/blank screen after pasting YAML
**Solution:**
1. Edit dashboard → Raw configuration editor
2. Check browser console (F12) for errors
3. Verify motor.js is accessible: `http://your-ha-ip:8123/local/aura/motor.js`
4. Verify button-card is installed: Settings → Integrations

### Shows Swedish text instead of English
**Problem:** Interface shows Swedish labels
**Solution:**
1. Edit dashboard → Raw configuration editor
2. Find line: `_language: en`
3. Verify it says `en` not `sv`
4. Save and reload

### "button-card doesn't exist" error
**Problem:** Red banner about missing button-card
**Solution:**
1. Settings → Devices & services → Add-ons → Marketplace
2. Search "button-card"
3. Install
4. Restart Home Assistant
5. Reload dashboard

### Motor.js not loading
**Problem:** Console shows 404 error for motor.js
**Solution:**
1. Verify file exists: File Editor → `/config/www/aura/motor.js`
2. File should be ~516 KB
3. Test URL directly: `http://your-ha-ip:8123/local/aura/motor.js`
4. If missing, repeat Step 2

### Entities show "unavailable"
**Problem:** Cards show entity unavailable
**Solution:**
1. This is normal if your entity IDs differ from configuration
2. Edit dashboard → Raw configuration editor
3. Find `mitt_hem:` section
4. Update entity IDs to match your actual entities
5. Find your entity IDs: Developer Tools → States
6. Save and reload

---

## Configuration Customization (Optional)

### Location already set in YAML:

The dashboard is pre-configured with your entities:
- ✅ 14 lights across 9 rooms
- ✅ 7 blinds/covers
- ✅ 7 motion sensors
- ✅ Roborock S5 Max vacuum
- ✅ Tibber Pulse power monitoring
- ✅ 5 cameras

### If you need to adjust:

1. **Edit dashboard:**
   - Aura Test → Edit → ⋮ → Raw configuration editor

2. **Find `mitt_hem:` section** (around line 16)

3. **Key settings:**
   ```yaml
   _language: en              # Keep as 'en' for English
   _hem_namn: Home            # Your home name
   _tema: mork                # ljus, mork, or noir
   ```

4. **Update entity IDs if needed:**
   - Find entities under `_rum:` (rooms)
   - Match to your actual entity IDs
   - Get IDs from: Developer Tools → States

5. **Save and reload**

---

## Files Used in This Installation

| Local File | Destination in HA | Purpose |
|------------|-------------------|---------|
| `www/aura/motor.js` | `/config/www/aura/motor.js` | Engine with English translation |
| `docs/english/aura_dashboard_english.yaml` | Dashboard YAML (paste) | Dashboard configuration |

---

## Next Steps

### If test is successful:

1. **Keep using as test dashboard** - No changes to existing dashboards
2. **Customize entity IDs** - Edit YAML to match your setup
3. **Add custom images** (optional) - Put in `/config/www/aura/bilder/`

### If you want to make it your main dashboard:

1. Navigate to: Settings → Dashboards
2. Find "Aura Test"
3. Click ⋮ → Set as default
4. Remove or archive old dashboard

### If you encounter issues:

1. Check browser console (F12)
2. Verify button-card is installed
3. Verify motor.js is accessible
4. Review entity IDs in configuration

---

## Rollback (Remove Test Dashboard)

If you want to remove the test:

1. **Settings** → **Dashboards**
2. Find "Aura Test"
3. Click **⋮** → **Delete**
4. Confirm deletion

Motor.js file remains in `/config/www/aura/` and won't affect anything.

---

## Summary

**What you did:**
1. ✅ Installed button-card via Marketplace
2. ✅ Copied motor.js to `/config/www/aura/motor.js`
3. ✅ Created new "Aura Test" dashboard
4. ✅ Pasted English configuration YAML
5. ✅ Verified English interface works
6. ✅ Tested basic functionality

**What was NOT modified:**
- ❌ Your existing dashboards
- ❌ Your entities or devices
- ❌ Your automations
- ❌ Your garage control setup
- ❌ Any configuration.yaml settings

**Result:**
- ✅ New test dashboard "Aura Test" with English UI
- ✅ Original design preserved (animations, themes, layout)
- ✅ Safe to test without affecting production setup

---

**Installation complete! Navigate to "Aura Test" in sidebar to start using. 🎉**

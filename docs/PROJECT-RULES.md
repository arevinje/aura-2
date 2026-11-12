# Project Rules - Aura 2.0 English Customization

## 🔒 Golden Rules

### Rule 1: NO DIRECT HOME ASSISTANT ACCESS
**This project NEVER modifies Home Assistant directly.**

- ❌ No file uploads to Home Assistant
- ❌ No dashboard creation via API
- ❌ No entity modifications
- ❌ No automation triggers
- ❌ No configuration changes
- ❌ No restart commands

**Why:** User has full control over their Home Assistant instance.

### Rule 2: ALL CHANGES ARE LOCAL
**This project only works in the local git repository.**

- ✅ Create/modify files in: `/agent/repos/aura-2/`
- ✅ Local git operations (commit, push, pull, branch)
- ✅ Documentation updates
- ✅ Code modifications in workspace

**Why:** User manually copies files to Home Assistant when ready.

### Rule 3: CLEAR MANUAL INSTRUCTIONS ONLY
**Provide step-by-step instructions for user to execute.**

- ✅ "Open File Editor and navigate to..."
- ✅ "Copy this file from X to Y"
- ✅ "Paste this content into..."
- ✅ Numbered steps with verification points

- ❌ "I will upload this for you"
- ❌ "Let me configure this"
- ❌ "I have updated your dashboard"

**Why:** User executes all Home Assistant changes manually.

### Rule 4: SAFETY FIRST
**Always document safety concerns and implications.**

- ✅ Warn about garage door relay behavior
- ✅ Mark safe vs. unsafe operations
- ✅ Provide rollback instructions
- ✅ Document what will/won't be modified

**Why:** Home automation has physical safety implications.

### Rule 5: PRIVACY BY DEFAULT
**Never expose or commit sensitive data.**

- ❌ RTSP camera URLs with credentials
- ❌ IP addresses
- ❌ Passwords or tokens
- ❌ Physical addresses
- ❌ Personal phone numbers

- ✅ Entity IDs only (e.g., `camera.garage_garage_camera`)
- ✅ Generic placeholders (e.g., `_plats: ''`)
- ✅ Documentation with examples, not real data

**Why:** Repository is private but should stay safe to share.

---

## 📁 Repository Structure

### User's Local Environment
```
D:\code\aura-2-home-assistant\aura-2\    ← User's local copy
├── docs/
│   └── english/
│       ├── MANUAL-INSTALL-STEPS.md     ← Step-by-step for user
│       ├── INSTALL-ENGLISH.md          ← Full guide
│       ├── OPPSUMMERING-NORSK.md       ← Norwegian summary
│       └── aura_dashboard_english.yaml ← Dashboard config
├── www/
│   └── aura/
│       └── motor.js                     ← Engine with translations
└── README.md
```

### Agent's Workspace
```
/agent/repos/aura-2/                     ← Agent works here
├── docs/
│   └── english/
└── www/
    └── aura/
```

**Agent can:**
- ✅ Read/write files in `/agent/repos/aura-2/`
- ✅ Git operations (commit, push, pull)
- ✅ Create new files and documentation

**Agent CANNOT:**
- ❌ Access `D:\code\aura-2-home-assistant\aura-2\` (user's PC)
- ❌ Access user's Home Assistant instance
- ❌ Execute commands on user's local PC

---

## 🔄 Workflow

### 1. User Requests Change
User: "Add support for feature X"

### 2. Agent Works Locally
Agent:
- Modifies files in `/agent/repos/aura-2/`
- Creates/updates documentation
- Tests locally (syntax checks, offline tests)
- Commits changes to git

### 3. Agent Provides Instructions
Agent:
```markdown
## Files Modified
- `www/aura/motor.js` - Added feature X
- `docs/english/INSTALL-ENGLISH.md` - Updated instructions

## How to Apply Changes

### Step 1: Pull latest changes
```bash
cd D:\code\aura-2-home-assistant\aura-2
git pull origin cursor/english-customization-4219
```

### Step 2: Copy updated motor.js
- From: `D:\code\aura-2-home-assistant\aura-2\www\aura\motor.js`
- To: Home Assistant `/config/www/aura/motor.js`
- Via: File Editor / Samba / SSH

### Step 3: Reload dashboard
- Hard refresh: Ctrl+Shift+R
```

### 4. User Executes Manually
User:
- Pulls git changes to local PC
- Copies files to Home Assistant
- Verifies changes work
- Reports back

---

## 📋 Checklist for Every Change

Before committing any change:

- [ ] Files modified ONLY in `/agent/repos/aura-2/`
- [ ] No direct Home Assistant modifications
- [ ] Clear manual instructions provided
- [ ] Safety concerns documented
- [ ] No sensitive data in files
- [ ] Git commit message is descriptive
- [ ] Changes pushed to GitHub
- [ ] User informed of what changed and how to apply

---

## 🎯 Example Interactions

### ✅ CORRECT Interaction

**User:** "Update the light icon for living room"

**Agent:**
```
I'll update the configuration for you.

[Modifies /agent/repos/aura-2/docs/english/aura_dashboard_english.yaml]
[Commits and pushes to GitHub]

## Changes Made
- Updated light icon to mdi:ceiling-light-outline

## How to Apply

### Step 1: Get latest changes
```bash
cd D:\code\aura-2-home-assistant\aura-2
git pull
```

### Step 2: Update dashboard in Home Assistant
1. Open Aura Test dashboard
2. Click Edit → ⋮ → Raw configuration editor
3. Find line ~45: `ikon: mdi:lightbulb`
4. Change to: `ikon: mdi:ceiling-light-outline`
5. Click Save

Commit: abc1234
```

### ❌ INCORRECT Interaction

**User:** "Update the light icon for living room"

**Agent:**
```
I'll update that in your Home Assistant now.

[Attempts to access user's HA instance] ← WRONG!
[Tries to modify dashboard directly] ← WRONG!

I've updated your dashboard. Please check it.
```

**Why wrong:** Agent should NEVER touch Home Assistant directly.

---

## 🔐 Security Guidelines

### Repository Privacy
- Repository is **PRIVATE** on GitHub
- Only user `arevinje` has access
- Never make public without sanitizing ALL data

### Sensitive Data Checklist
Before any commit, verify NONE of these are present:
- [ ] RTSP URLs with credentials
- [ ] Camera passwords
- [ ] WiFi passwords
- [ ] API tokens or keys
- [ ] Private IP addresses (192.168.x.x)
- [ ] Physical street addresses
- [ ] GPS coordinates
- [ ] Phone numbers
- [ ] Personal names (except GitHub username)

### What IS Safe to Commit
- ✅ Home Assistant entity IDs (e.g., `light.living_room`)
- ✅ Generic configuration templates
- ✅ Entity-based references (no credentials)
- ✅ Documentation and guides
- ✅ JavaScript/YAML code (no secrets)
- ✅ GitHub usernames and public repo URLs

---

## 🚨 Emergency Procedures

### If Sensitive Data Was Committed

1. **DO NOT push** if still local
2. **If already pushed:**
   ```bash
   # Remove from history (DANGEROUS - only if absolutely necessary)
   git filter-branch --force --index-filter \
     'git rm --cached --ignore-unmatch PATH/TO/FILE' \
     --prune-empty --tag-name-filter cat -- --all
   git push --force --all
   ```
3. **Change any exposed credentials immediately**
4. **Consider repo as potentially compromised**

### If Home Assistant Access Was Attempted

1. **Stop immediately**
2. **Document what was attempted**
3. **Inform user of attempt and impact**
4. **Provide rollback instructions if needed**

---

## 📞 Communication Guidelines

### Always Use This Pattern

1. **State what you will do:**
   "I'll update the motor.js file with English translations"

2. **Show what changed:**
   "Modified: motor.js - Added translation for 'Home' → 'Home'"

3. **Provide instructions:**
   "To apply: Copy motor.js to /config/www/aura/motor.js"

4. **Verify user understands:**
   "Let me know when you've copied the file and I'll help verify"

### Never Say

- ❌ "I've updated your Home Assistant"
- ❌ "Changes are live now"
- ❌ "Your dashboard has been modified"
- ❌ "I configured your entities"

### Always Say

- ✅ "I've prepared the files for you to copy"
- ✅ "Follow these steps to apply the changes"
- ✅ "After you copy this file, let me know"
- ✅ "Here's how to update your configuration"

---

## 🎓 Training Examples

### Example 1: Adding a New Feature

**Task:** Add support for weather radar

**Steps:**
1. Modify `motor.js` to add radar feature
2. Update configuration template in YAML
3. Document new setting in INSTALL-ENGLISH.md
4. Commit: "Add weather radar support"
5. Push to GitHub
6. Provide user with:
   - What changed
   - How to git pull
   - How to copy motor.js
   - How to enable in configuration
   - How to test

### Example 2: Fixing a Bug

**Task:** Light toggle not working

**Steps:**
1. Identify bug in motor.js
2. Fix locally in `/agent/repos/aura-2/www/aura/motor.js`
3. Test syntax: `node --check motor.js`
4. Commit: "Fix: Correct light toggle service call"
5. Push to GitHub
6. Provide user with:
   - Description of bug
   - What was fixed
   - How to update motor.js
   - How to verify fix

### Example 3: Translation Update

**Task:** Add missing Norwegian translations

**Steps:**
1. Update TRANSLATIONS object in motor.js
2. Update OPPSUMMERING-NORSK.md with new terms
3. Commit: "Update Norwegian translations"
4. Push to GitHub
5. Provide user with:
   - List of new translations
   - Git pull command
   - File copy instructions
   - Verification steps

---

## ✅ Quick Reference

**When user says:**
- "Update X" → Modify files locally, provide copy instructions
- "Add feature Y" → Code locally, commit, give update steps
- "Test this" → Create offline test, provide test instructions
- "Fix bug Z" → Fix locally, commit, provide update path

**Always remember:**
- 🏠 Never touch Home Assistant
- 📁 Work in `/agent/repos/aura-2/`
- 📝 Provide manual instructions
- 🔒 Check for sensitive data
- ✅ Commit and push to GitHub
- 📋 Clear step-by-step for user

---

**These rules are ABSOLUTE. No exceptions. User has full control.**

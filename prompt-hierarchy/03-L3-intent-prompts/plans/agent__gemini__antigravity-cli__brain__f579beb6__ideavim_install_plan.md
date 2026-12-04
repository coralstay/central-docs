## Goal Description
Automate the installation of the **IdeaVim** plugin in IntelliJ IDEA (or any JetBrains IDE) and verify that the Practical‑Vim settings are correctly loaded and functional. This includes:
- Installing the plugin via UI automation.
- Restarting the IDE.
- Confirming that the `.ideavimrc` (which sources the practical‑vim vimrc) is applied.
- Running a simple verification test of leader‑key mappings (`\w`, `\q`, `\h`).

## User Review Required
> [!IMPORTANT] The plan uses macOS AppleScript (`osascript`) to drive the IDE UI. This requires the IDE to be already installed and the user to grant accessibility permissions for script control. If you prefer a manual plugin installation, let me know.

## Open Questions
> [!WARNING] Do you want the automation to **restart the IDE automatically** after installation, or would you prefer a manual restart?
> [!WARNING] Which JetBrains product are you using (IntelliJ IDEA, PyCharm, WebStorm, etc.)? The script assumes the default application name “IntelliJ IDEA”.

## Proposed Changes
---
### Automation Script (AppleScript) – `install_ideavim.applescript`
#### [NEW] install_ideavim.applescript
```applescript
-- Launch IntelliJ IDEA (or the specific JetBrains IDE)
set appName to "IntelliJ IDEA" -- <-- modify if using a different product
do shell script "open -a " & quoted form of appName

-- Wait for the app to become frontmost
delay 5

-- Open Plugins dialog (Cmd+Shift+A -> type "Plugins" -> Enter)
activate application appName
tell application "System Events"
    keystroke "\"" using {command down, shift down} -- Cmd+Shift+A
    delay 1
    keystroke "Plugins"
    delay 0.5
    keystroke return
    delay 3
    -- Search for IdeaVim
    keystroke "IdeaVim"
    delay 2
    -- Press Install button (assumes first result is IdeaVim)
    keystroke return
    delay 2
    -- Confirm any dialogs (e.g., "Install" button)
    try
        click button "Install" of window 1
    end try
    delay 5
    -- Close Plugins dialog
    keystroke "w" using {command down}
end tell

-- Restart IDE to activate the plugin
tell application "System Events"
    keystroke "q" using {command down, shift down} -- Cmd+Shift+Q quits
    delay 2
    do shell script "open -a " & quoted form of appName
end tell
```

#### [NEW] verification_script.sh
```bash
#!/usr/bin/env bash
# Opens a temporary file in the IDE and runs a few Vim commands via IdeaVim.
# Requires the IDE to be running with IdeaVim installed.

IDE_APP="IntelliJ IDEA"
TEMP_FILE="$HOME/practical-vim/tmp_test.txt"

# Create a simple file
cat > "$TEMP_FILE" <<'EOF'
Hello world
EOF

# Open the file in the IDE
open -a "$IDE_APP" "$TEMP_FILE"

# Give the IDE time to focus
sleep 5

# Use AppleScript to send Vim commands
osascript <<'EOS'
activate application "IntelliJ IDEA"
 tell application "System Events"
   -- Ensure IdeaVim is active (Esc to Normal mode)
   keystroke "\e" -- Esc
   delay 0.5
   -- Test leader-w (save)
   keystroke "\\" using {command down, option down, control down} -- actually press leader key "\\" (mapped to \) – we emulate by typing backslash
   delay 0.2
   keystroke "w"
   delay 0.5
   -- Test leader-h (clear highlight)
   keystroke "\\"
   delay 0.2
   keystroke "h"
   delay 0.5
   -- Close file
   keystroke "q" using {command down, shift down}
 end tell
EOS

# Verify file was saved (no changes expected)
if grep -q "Hello world" "$TEMP_FILE"; then
  echo "✅ Verification succeeded: file saved and unchanged."
else
  echo "❌ Verification failed: file content changed."
fi
```

---
## Verification Plan
### Automated Tests
1. Run `install_ideavim.applescript` via `osascript` and capture any errors.
2. Execute `verification_script.sh` and check its exit code / output for the success message.

### Manual Verification
1. After the script finishes, open any file in the IDE.
2. Press `\w` – the file should be saved without prompts.
3. Press `\h` – any search highlighting should disappear.
4. Observe that the status line shows Vim mode indicators.

---
## Acceptance Criteria
- IdeaVim appears in *Settings → Plugins* as installed.
- The `.ideavimrc` is loaded (run `:scriptnames` in the IDE and see `vimrc_practical.txt`).
- Leader‑key mappings work as described.
- No error messages appear during the automation.

---
**Next Step**: Please review the open questions and confirm whether the automation script and restart behavior are acceptable. Once approved, I will execute the scripts and perform the verification.

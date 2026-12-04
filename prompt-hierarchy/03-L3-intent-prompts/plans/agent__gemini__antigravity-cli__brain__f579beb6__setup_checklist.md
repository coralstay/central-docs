# Setup Checklist for Practical Vim Environment

## ✅ Completed
- [x] Created `~/practical-vim/vimrc_practical.txt` with recommended settings.
- [x] Created `~/.ideavimrc` that sources the above vimrc.
- [x] Created VS Code `settings.json` with Vim extension configuration and customRC.
- [x] Installed VS Code Vim extension (`vscodevim.vim`).

## ⬜ Pending (requires user confirmation / manual steps)
- [ ] Install **IdeaVim** plugin in IntelliJ IDEA (or other JetBrains IDE).
- [ ] Restart IntelliJ IDEA to load the new `.ideavimrc`.
- [ ] Restart VS Code to apply the new settings (if not already running).
- [ ] Verify that the leader key (`\`) and mappings work in both IDEs.

## 📋 Next Actions
1. **IdeaVim installation** – we can attempt UI automation, or you can install via *Settings → Plugins → Marketplace → search "IdeaVim" → Install*.
2. Restart both IDEs.
3. Test the following commands in each editor:
   - `<leader>w` → save file
   - `<leader>q` → quit editor
   - `<leader>h` → clear search highlight
   - `:set number` → show line numbers

Feel free to let me know if you want me to try automating the IdeaVim install, or if you'd like any additional custom mappings.

Here's a clean, well-structured **README.md** template you can use for your VSCodium configuration repository.

You can copy and paste this directly into your `README.md` file and customize the parts in **bold**.

---

```markdown
# My VSCodium Configuration

Personal VSCodium settings, keybindings, snippets, and extensions backup.

This repository contains my complete VSCodium configuration so I can easily restore it on any machine.

## What's Included

- `settings.json` – Editor settings and preferences
- `keybindings.json` – Custom keyboard shortcuts
- `snippets/` – User-defined code snippets
- `extensions.txt` – List of installed extensions **with pinned versions**
- `install.sh` – Script to install all extensions automatically

## Folder Structure

```
.
├── README.md
├── install.sh
└── vscodium/
    ├── User/
    │   ├── settings.json
    │   ├── keybindings.json
    │   └── snippets/
    └── extensions.txt
```

## How to Restore on a New Machine

### 1. Clone this repository

### 2. Copy the settings

Copy the contents of the `vscodium/User/` folder to your VSCodium user directory:

**Linux:**
```bash
cp -r vscodium/User/* ~/.config/VSCodium/User/
```

**macOS:**
```bash
cp -r vscodium/User/* ~/Library/Application\ Support/VSCodium/User/
```

**Windows (PowerShell):**
```powershell
Copy-Item "vscodium\User\*" -Destination "$env:APPDATA\VSCodium\User" -Recurse -Force
```

### 3. Install all extensions

Run the install script:

```bash
chmod +x install.sh
./install.sh
```

This will install every extension listed in `extensions.txt` (with the exact versions recorded).

## Updating Extensions

When you install or update extensions on your main machine:

1. Update your extensions in VSCodium normally.
2. Regenerate the extensions list:

   ```bash
   codium --list-extensions --show-versions > vscodium/extensions.txt
   ```

3. Commit and push the changes:

   ```bash
   git add vscodium/extensions.txt
   git commit -m "Update extensions"
   git push
   ```

## Notes

- Extension **versions are pinned** in `extensions.txt`. This gives you full control over which versions are installed.
- The big `extensions` folder (containing `.vsix` files) is **not** stored in this repo. Only the list of extensions is version-controlled.
- This setup works on **Linux, macOS, and Windows**.
- If you want to exclude certain extensions from being synced, simply remove or comment them out in `extensions.txt`.

## Requirements

- [VSCodium](https://vscodium.com/) installed
- Git installed
# Windows-Specific MCP Issues and Solutions

This document covers issues that are specific to Windows when setting up MCP servers with Claude Code.

---

## 🪟 The Windows `cmd /c` Requirement

### The Problem

On Windows, you **CANNOT** directly execute `npx` as a command. This fails:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "D:/1337"]
    }
  }
}
```

**Error in `/doctor`:**
```
[Warning] [filesystem] Windows requires 'cmd /c' wrapper to execute npx
```

### The Solution

Wrap the npx command with `cmd /c`:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/1337"]
    }
  }
}
```

### Why This Is Required

**Technical explanation:**
- Windows executable lookup works differently than Unix
- `npx` is actually `npx.cmd` (a batch file)
- Node.js `child_process.spawn()` can't execute `.cmd` files directly
- `cmd /c` tells Windows to use the command interpreter
- This allows `.cmd`, `.bat`, and other shell commands to work

**Unix vs Windows:**

| Platform | Works | Doesn't Work |
|----------|-------|--------------|
| Linux/Mac | `"command": "npx"` | N/A |
| Windows | `"command": "cmd"` + `"/c"` arg | `"command": "npx"` |

---

## 🛣️ Path Format Issues

### Forward Slashes vs Backslashes

**Windows uses backslashes in paths:** `D:\1337\project`

**But in JSON, backslashes need escaping:** `"D:\\1337\\project"`

**Solution: Use forward slashes instead:**

```json
"args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/1337"]
```

✅ **Forward slashes work fine on Windows!**

### Path Examples

| ❌ DON'T USE | ✅ USE INSTEAD |
|-------------|---------------|
| `"D:\1337"` | `"D:/1337"` |
| `"D:\\1337"` (works but ugly) | `"D:/1337"` |
| `"D:\Users\Bob\Documents"` | `"D:/Users/Bob/Documents"` |
| `"C:\Program Files\Project"` | `"C:/Program Files/Project"` |

### Path with Spaces

Paths with spaces work fine - **no extra quoting needed in JSON**:

```json
"args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/My Projects/Website"]
```

The JSON parser handles the spacing correctly.

---

## 🔒 Permission & Security Issues

### Windows Defender / Antivirus

**Problem:** Windows Defender may block npx subprocess spawning.

**Symptoms:**
- MCP servers fail to start
- No error messages
- `/doctor` shows servers configured but not running

**Solution:**

1. **Check Windows Security:**
   - Open Windows Security
   - Go to "Virus & threat protection"
   - Check "Protection history"
   - Look for blocked `npx.cmd` or `node.exe`

2. **Add exclusion if needed:**
   - Windows Security → Virus & threat protection
   - Manage settings → Exclusions
   - Add folder: `C:\Program Files\nodejs\`
   - Add folder: `%APPDATA%\npm\`

### Execution Policy (PowerShell)

**Problem:** PowerShell execution policy might block scripts.

**Check current policy:**
```powershell
Get-ExecutionPolicy
```

**If it shows "Restricted":**

```powershell
# Run PowerShell as Administrator
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Note:** This only affects PowerShell scripts, not cmd /c commands, but can cause related issues.

### Firewall Issues

**Problem:** Windows Firewall might block MCP server network operations.

**Check if blocked:**
1. Windows Security → Firewall & network protection
2. Allow an app through firewall
3. Look for "Node.js"

**Solution:**
- Allow Node.js through firewall (both private and public networks)
- Or run Claude Code once as Administrator to set permissions

---

## 📂 File System Issues

### Hidden Files

`.mcp.json` starts with a dot, making it a "hidden" file on Unix systems.

**Windows treats dot-files normally**, but some tools hide them:

**To see hidden files in File Explorer:**
1. Open File Explorer
2. View tab → Show → Hidden items (check it)

**To create `.mcp.json` in File Explorer:**
- Just name it `.mcp.json` directly
- Windows will create it correctly

**In CMD:**
```cmd
echo {} > .mcp.json
notepad .mcp.json
```

**In PowerShell:**
```powershell
New-Item -Name .mcp.json -ItemType File
notepad .mcp.json
```

### Case Sensitivity

**Windows file paths are case-insensitive:**
- `D:\1337` = `D:\1337` = `d:\1337`

**But JSON keys ARE case-sensitive:**
- `"mcpServers"` ≠ `"mcpservers"` ≠ `"MCPServers"`

**Always use exactly:** `"mcpServers"` (camelCase)

---

## 🎯 Git Bash vs PowerShell vs CMD

### Which Terminal to Use?

Claude Code works with all three, but there are differences:

| Terminal | MCP Support | Notes |
|----------|-------------|-------|
| **CMD** | ✅ Perfect | Recommended, most reliable |
| **PowerShell** | ✅ Good | Works well, execution policy may interfere |
| **Git Bash** | ⚠️ Mixed | Path translation issues (see below) |

### Git Bash Path Translation

Git Bash auto-translates Windows paths:
- You type: `D:\1337`
- Bash sees: `/d/1337`

This can cause mismatches if Claude Code expects Windows paths.

**Solution when using Git Bash:**

**Option 1:** Use POSIX-style paths in `.mcp.json`:
```json
"args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "/d/1337"]
```

**Option 2:** Use CMD or PowerShell instead (recommended)

---

## 🔧 npx Cache Issues

### Problem: Corrupted npx Cache

**Symptoms:**
- MCP servers fail to download
- Error: "ENOENT" or "ENOTFOUND"
- Works on other machines but not yours

**Solution:**

```bash
# Clear npm cache
npm cache clean --force

# Clear npx cache
npx clear-npx-cache

# Or manually delete cache folders:
rmdir /s "%LOCALAPPDATA%\npm-cache"
rmdir /s "%APPDATA%\npm-cache"
```

Then try again.

---

## 🌐 Node.js Installation Issues

### Multiple Node.js Versions

**Problem:** You have multiple Node.js installations (nvm, direct install, etc.)

**Check which node is active:**
```bash
where node
where npx
```

**Should show:**
```
C:\Program Files\nodejs\node.exe
C:\Program Files\nodejs\npx.cmd
```

**If you see multiple paths:**
- Claude Code might use a different Node.js than your terminal
- Solution: Uninstall conflicting versions or fix PATH order

### 32-bit vs 64-bit Node.js

**Always use 64-bit Node.js on 64-bit Windows.**

**Check your version:**
```bash
node -p "process.arch"
# Should show: x64
# NOT: ia32
```

If it shows `ia32`, uninstall and reinstall 64-bit Node.js.

---

## 🚀 Performance Issues

### Slow MCP Server Startup

**Problem:** MCP servers take 10-30 seconds to start on Windows.

**Causes:**
1. Windows Defender scanning npx packages
2. Slow disk (HDD vs SSD)
3. Large node_modules

**Solutions:**

**1. Global Install MCP Packages:**
```bash
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @modelcontextprotocol/server-sequential-thinking
npm install -g @modelcontextprotocol/server-puppeteer
```

This caches packages and speeds up subsequent starts.

**2. Exclude npx cache from antivirus:**
- Add exclusion: `%LOCALAPPDATA%\npm-cache\`
- Add exclusion: `%APPDATA%\npm\`

**3. Use SSD for project:**
- Move project to SSD if possible
- HDD can cause significant slowdowns

---

## 🐛 Common Windows Error Messages

### "spawn npx ENOENT"

**Cause:** npx not in PATH or not found

**Solutions:**
1. Verify installation: `npx --version`
2. Restart terminal (PATH update)
3. Reinstall Node.js
4. Use full path: `"C:/Program Files/nodejs/npx.cmd"`

### "EACCES: permission denied"

**Cause:** File/folder permissions issue

**Solutions:**
1. Run as Administrator (one time to set permissions)
2. Check folder permissions: Right-click → Properties → Security
3. Make sure user has "Full Control"

### "Cannot find module"

**Cause:** npm package failed to install

**Solutions:**
```bash
# Clear cache and reinstall
npm cache clean --force
npm install -g @modelcontextprotocol/server-filesystem --force
```

---

## 💡 Best Practices for Windows

### 1. Always Use `cmd /c`

```json
"command": "cmd",
"args": ["/c", "npx", ...]
```

### 2. Use Forward Slashes in Paths

```json
"args": [..., "D:/1337"]
```

### 3. Start from Project Directory

```bash
cd D:\your-project
claude
```

### 4. Use CMD or PowerShell (Not Git Bash)

For most reliable MCP setup.

### 5. Keep Node.js Updated

```bash
node --version
# Should be v18.x.x or newer
```

### 6. Run Diagnostics Regularly

```
/doctor
```

Check for warnings after any config changes.

---

## 🔍 Debugging Windows Issues

### Step 1: Verify Environment

```bash
node --version
npx --version
where node
where npx
```

### Step 2: Check Claude Code Version

```bash
claude --version
# Should be 2.0.37+
```

### Step 3: Test npx Directly

```bash
npx -y @modelcontextprotocol/server-filesystem --help
```

Should download package and show help. If this fails, npx itself is broken.

### Step 4: Check Windows Event Viewer

1. Press `Win + X` → Event Viewer
2. Windows Logs → Application
3. Look for errors from "Node.js" or "npm"

### Step 5: Check File Permissions

```bash
icacls .mcp.json
# Should show your user with "F" (Full control)
```

---

## 📞 Getting Help

If you're still stuck:

1. **Run diagnostics:**
   ```
   /doctor
   ```
   Copy output

2. **Check environment:**
   ```bash
   node --version
   npx --version
   where node
   claude --version
   ```
   Copy output

3. **Check config:**
   ```bash
   cat .mcp.json
   ```
   Copy contents (remove API keys!)

4. **Report issue:**
   - Claude Code GitHub: https://github.com/anthropics/claude-code/issues
   - Include all outputs above
   - Mention Windows version (Win 10/11)

---

## ✅ Windows Setup Checklist

- [ ] Node.js 18+ installed (64-bit)
- [ ] npx works: `npx --version`
- [ ] Using CMD or PowerShell (not Git Bash)
- [ ] `.mcp.json` in project root
- [ ] Using `"command": "cmd"` with `"/c"` arg
- [ ] Using forward slashes in paths
- [ ] No antivirus blocking npx
- [ ] Started Claude Code from project directory
- [ ] Approved MCP servers when prompted
- [ ] `/doctor` shows no warnings
- [ ] `/mcp` shows servers running

---

**Back to:** [Main README](../README.md) | **Next:** [Troubleshooting Guide](TROUBLESHOOTING.md)

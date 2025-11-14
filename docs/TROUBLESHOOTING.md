# MCP Troubleshooting Guide

Complete troubleshooting guide for MCP server issues on Windows with Claude Code.

---

## 🔍 Diagnostic Flow

```
Start Here
   ↓
Run /doctor → Warnings? → Fix warnings → Restart
   ↓ No warnings
Run /mcp → Servers listed? → NO → Check config file location
   ↓ YES                              ↓
Test tools → Working? → YES → Success!
   ↓ NO
Debug specific server
```

---

## 🚨 "No MCP servers configured"

### Symptom

When you run `/mcp`, you see:
```
No MCP servers configured. Please run /doctor if this is unexpected.
```

### Causes & Solutions

#### Cause 1: Wrong file location

**Check:**
```bash
ls -la .mcp.json
# Should show: .mcp.json in current directory
```

**Wrong locations:**
- ❌ `.claude/.mcp.json`
- ❌ `.claude/mcp.json`
- ❌ `mcp.json` (without leading dot)

**Correct location:**
- ✅ `.mcp.json` in project root

**Fix:**
```bash
# Move file to correct location
mv .claude/.mcp.json ./.mcp.json

# Or create in correct location
# See SETUP-GUIDE.md
```

#### Cause 2: Wrong directory when starting Claude

**Check:**
```bash
pwd
# Should show your project directory
```

**Fix:**
```bash
cd D:\your-project  # Go to project root
claude               # Start from here
```

#### Cause 3: File doesn't exist

**Check:**
```bash
cat .mcp.json
# Should show JSON content
```

**Fix:** Create the file (see [Setup Guide](SETUP-GUIDE.md))

#### Cause 4: Invalid JSON syntax

**Check with `/doctor`:**
```
/doctor
```

Look for parse errors.

**Common JSON errors:**
- Missing comma between objects
- Trailing comma after last item
- Unescaped backslashes in strings
- Missing quotes around keys/values

**Fix:** Validate JSON:
- Use online validator: https://jsonlint.com/
- Or in PowerShell:
```powershell
Get-Content .mcp.json | ConvertFrom-Json
```

---

## ⚠️ "Windows requires 'cmd /c' wrapper"

### Symptom

`/doctor` shows:
```
[Warning] [filesystem] mcpServers.filesystem: Windows requires 'cmd /c' wrapper to execute npx
```

### Cause

Using `"command": "npx"` directly (doesn't work on Windows).

### Fix

Change to use `cmd /c` wrapper:

**Before (doesn't work):**
```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-filesystem", "D:/1337"]
}
```

**After (works):**
```json
{
  "command": "cmd",
  "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/1337"]
}
```

**Steps:**
1. Edit `.mcp.json`
2. Change `"command": "npx"` → `"command": "cmd"`
3. Add `"/c"` as first argument
4. Save file
5. Restart Claude Code

---

## 🔴 MCP Servers Show as "Not Running"

### Symptom

`/mcp` shows servers but status is not "Running":
```
filesystem
  Status: Failed to start
```

### Cause 1: npx not in PATH

**Check:**
```bash
npx --version
# Should show version number
```

**If command not found:**

**Fix:**
1. Verify Node.js installation: `node --version`
2. Restart terminal (PATH update)
3. Reinstall Node.js if needed
4. Check PATH includes: `C:\Program Files\nodejs\`

### Cause 2: Firewall/Antivirus blocking

**Check:**
- Windows Security → Protection history
- Look for blocked `npx.cmd` or `node.exe`

**Fix:**
1. Windows Security → Virus & threat protection
2. Manage settings → Exclusions
3. Add folder: `C:\Program Files\nodejs\`

### Cause 3: Invalid path to project

**Check config:**
```json
"args": [..., "D:/your-project"]
```

**Verify path exists:**
```bash
ls D:/your-project
# Should show files
```

**Fix:** Use correct path with forward slashes.

### Cause 4: Package failed to download

**Try manual download:**
```bash
npx -y @modelcontextprotocol/server-filesystem --help
```

**If this fails:**
```bash
# Clear cache
npm cache clean --force

# Try again
npx -y @modelcontextprotocol/server-filesystem --help
```

---

## 🛑 Servers Load But Tools Don't Work

### Symptom

- `/mcp` shows servers running
- But when you ask Claude to use them, nothing happens
- Or Claude asks you to run commands manually

### Cause 1: Permissions not granted

**Check:**
When you first start Claude, did you approve the servers?

**Fix:**
1. Exit Claude (Ctrl+C)
2. Delete approval cache:
   ```bash
   # Edit .claude.json and reset approvals
   # Or just restart and re-approve
   ```
3. Start Claude again
4. Approve servers when prompted

### Cause 2: Wrong server for the task

**Example:** Asking Puppeteer to list files

**Fix:** Use correct server for task:
- **Filesystem** → File operations
- **Sequential Thinking** → Complex reasoning
- **Puppeteer** → Browser automation
- **GitHub** → Repository operations

### Cause 3: Server crashed after starting

**Check logs:** Look for errors when Claude tries to use tools.

**Fix:**
```bash
# Try global install
npm install -g @modelcontextprotocol/server-filesystem

# Then restart Claude
```

---

## 📛 Permission Errors

### "EACCES: permission denied"

**Cause:** File/folder permissions issue

**Fix:**

**Option 1: Fix permissions**
```powershell
# PowerShell as Administrator
icacls D:\your-project /grant $env:USERNAME:F /t
```

**Option 2: Run as Administrator (one time)**
```powershell
# Right-click PowerShell → Run as Administrator
cd D:\your-project
claude
```

After first run as admin, should work normally.

---

## 🌐 Network/Download Errors

### "ENOTFOUND" or "ETIMEDOUT"

**Cause:** Can't download MCP packages from npm

**Check connection:**
```bash
ping registry.npmjs.org
```

**Fix:**

**Behind proxy:**
```bash
# Set proxy
npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080
```

**Use different registry:**
```bash
npm config set registry https://registry.npm.taobao.org/
```

**Firewall blocking:**
- Allow Node.js through firewall
- Allow port 443 outbound

---

## 🔄 Path Issues

### "Cannot find module" or "ENOENT"

**Symptoms:**
- Server fails to start
- Error mentions missing path or file

**Cause:** Incorrect path format in config

**Common mistakes:**
```json
// ❌ WRONG: Backslashes need escaping
"args": [..., "D:\1337"]

// ❌ WRONG: Unescaped backslashes
"args": [..., "D:\Users\Bob\Project"]

// ✅ CORRECT: Forward slashes
"args": [..., "D:/1337"]

// ✅ CORRECT: Escaped backslashes (but ugly)
"args": [..., "D:\\1337"]
```

**Fix:** Always use forward slashes on Windows.

---

## 🔧 Config File Issues

### JSON Syntax Errors

**Symptoms:**
- `/doctor` shows parse errors
- Claude Code won't start
- No servers detected

**Common errors:**

**1. Trailing comma:**
```json
{
  "mcpServers": {
    "filesystem": { ... },  // ← Remove this comma
  }
}
```

**2. Missing comma:**
```json
{
  "mcpServers": {
    "filesystem": { ... }   // ← Add comma here
    "puppeteer": { ... }
  }
}
```

**3. Unquoted keys:**
```json
{
  mcpServers: { ... }  // ❌ WRONG
  "mcpServers": { ... } // ✅ CORRECT
}
```

**Fix:** Use JSON validator:
```bash
# PowerShell
Get-Content .mcp.json | ConvertFrom-Json

# Or online: https://jsonlint.com/
```

---

## 🎭 Multiple Claude Instances

### Symptom

Running multiple Claude Code sessions and MCP servers conflict.

**Example:**
- Terminal 1: `claude` (port 5000)
- Terminal 2: `claude` (tries port 5000, already in use)

**Fix:**

MCP servers should handle multiple instances automatically, but if you see port conflicts:

1. **Exit all Claude instances**
2. **Kill any lingering processes:**
   ```powershell
   # PowerShell
   Get-Process node | Where-Object {$_.Path -like "*npx*"} | Stop-Process
   ```
3. **Start fresh**

---

## 🕵️ Advanced Debugging

### Enable Debug Logging

**Temporary:**
```bash
set ANTHROPIC_LOG=debug
claude
```

**Check logs:**
- Look for MCP-related errors
- Check server startup messages
- Look for tool call failures

### Check MCP Server Directly

Test if MCP server package works:

```bash
# Download and test
npx -y @modelcontextprotocol/server-filesystem D:/1337

# Should show server starting or help text
```

If this fails, the problem is with the MCP package itself, not Claude Code.

### Check Windows Event Logs

```
Win + X → Event Viewer → Windows Logs → Application
```

Look for:
- Node.js crashes
- npm errors
- Access denied errors

---

## 📋 Troubleshooting Checklist

Go through this list systematically:

- [ ] `.mcp.json` exists in project root
- [ ] JSON syntax is valid
- [ ] Using `"command": "cmd"` with `"/c"` arg
- [ ] Using forward slashes in paths
- [ ] Paths actually exist
- [ ] Node.js and npx are installed
- [ ] npx is in PATH (`npx --version` works)
- [ ] Started Claude from project directory
- [ ] No antivirus/firewall blocking
- [ ] `/doctor` shows no warnings
- [ ] Servers approved when prompted
- [ ] Restarted Claude after config changes

**Still not working?** Continue to next section.

---

## 🆘 When All Else Fails

### Try Global Install

```bash
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @modelcontextprotocol/server-sequential-thinking
npm install -g @modelcontextprotocol/server-puppeteer
```

Then test again.

### Try Minimal Config

Start with just one server:

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

Sequential Thinking doesn't need paths or API keys, so it's the simplest to test.

**If this works:** Problem is with other server configs.
**If this fails:** Problem is with Node.js, npx, or Claude Code itself.

### Reinstall Node.js

Last resort:

1. Uninstall Node.js completely
2. Delete folders:
   - `C:\Program Files\nodejs\`
   - `%APPDATA%\npm\`
   - `%LOCALAPPDATA%\npm-cache\`
3. Restart Windows
4. Install Node.js LTS from https://nodejs.org/
5. Restart terminal
6. Try MCP setup again

---

## 📞 Getting Help

If you've tried everything above and it still doesn't work:

### 1. Gather Info

```bash
# System info
node --version
npx --version
claude --version
where node
where npx

# Check config
cat .mcp.json

# Run diagnostics
# In Claude: /doctor
```

Copy all outputs.

### 2. Create Minimal Test Case

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

Does even this minimal config work?

### 3. Report Issue

**Claude Code GitHub:**
https://github.com/anthropics/claude-code/issues

**Include:**
- Windows version (Win 10/11)
- Node.js version
- Claude Code version
- `.mcp.json` contents (remove API keys!)
- `/doctor` output
- What you've tried already
- Whether minimal config works

---

## ✅ Success Indicators

You know it's working when:

1. **No warnings in `/doctor`:**
   ```
   [OK] Project config (shared via .mcp.json)
   ```

2. **Servers listed in `/mcp`:**
   ```
   filesystem - Running
   sequential-thinking - Running
   puppeteer - Running
   ```

3. **Tools work autonomously:**
   - Ask: "List JavaScript files"
   - Claude searches WITHOUT asking you to run commands

4. **Status line shows tools:**
   ```
   Loading MCP servers...
   ✓ filesystem (5 tools)
   ✓ sequential-thinking (3 tools)
   ✓ puppeteer (7 tools)
   ```

---

## 🎓 Learning From Errors

Common pattern when debugging:

1. **See warning in `/doctor`** → This tells you WHAT is wrong
2. **Look up error** → This doc or Windows-Specific guide
3. **Apply fix** → Edit config/environment
4. **Restart Claude** → Changes need restart
5. **Verify with `/mcp`** → Check servers are running
6. **Test tools** → Make sure they actually work

**Document your solution!** If you find a new issue/fix, please contribute to this guide.

---

**Back to:** [Setup Guide](SETUP-GUIDE.md) | [Windows-Specific](WINDOWS-SPECIFIC.md) | [Main README](../README.md)

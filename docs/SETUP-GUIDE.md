# Complete MCP Setup Guide for Windows

This guide walks you through setting up MCP servers on Windows with Claude Code, step by step.

---

## Prerequisites

Before you begin, ensure you have:

- ✅ **Claude Code v2.0.37+** installed
- ✅ **Node.js v18+** installed (`node --version` to check)
- ✅ **npx** available (`npx --version` to check)
- ✅ **Claude Max subscription** (required for Claude Code)
- ✅ **Windows 10/11** with PowerShell or CMD

---

## Step 1: Verify Your Environment

### 1.1 Check Node.js Installation

```bash
node --version
# Should show: v18.x.x or higher
```

```bash
npx --version
# Should show: 8.x.x or higher
```

**If not installed:**
- Download from: https://nodejs.org/
- Install LTS version
- **Restart your terminal** after installation

### 1.2 Check Claude Code Installation

```bash
claude --version
# Should show: Claude Code v2.0.37 or higher
```

### 1.3 Verify Project Directory

```bash
cd D:\your-project
pwd
# Should show your project path
```

---

## Step 2: Create `.mcp.json` Configuration

### 2.1 Navigate to Your Project Root

```bash
cd D:\your-project
```

### 2.2 Create `.mcp.json` File

Create a file named `.mcp.json` **in your project root** (not in `.claude/` subdirectory):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/your-project"]
    },
    "sequential-thinking": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-sequential-thinking"],
      "env": {
        "DISABLE_THOUGHT_LOGGING": "false"
      }
    },
    "puppeteer": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-puppeteer"]
    }
  }
}
```

**Important Notes:**
- Replace `"D:/your-project"` with your actual project path
- Use **forward slashes** (`/`) not backslashes (`\`)
- File must be named **exactly** `.mcp.json` (note the leading dot)
- Location: Project root, NOT `.claude/.mcp.json`

### 2.3 Verify File Creation

```bash
ls -la .mcp.json
# Should show the file exists
```

Or on Windows CMD:
```cmd
dir .mcp.json
```

---

## Step 3: Start Claude Code

### 3.1 Launch from Project Directory

**Important:** Start Claude Code **from your project directory**:

```bash
cd D:\your-project
claude
```

### 3.2 Look for MCP Server Detection

You should see a dialog like this:

```
╭────────────────────────────────────────────────╮
│ 3 new MCP servers found in .mcp.json           │
│                                                 │
│ Select any you wish to enable.                 │
│                                                 │
│ ❯ filesystem ✔                                 │
│   sequential-thinking ✔                        │
│   puppeteer ✔                                  │
╰────────────────────────────────────────────────╯
```

**All servers should be pre-checked (✔).**

### 3.3 Approve Servers

Press **Enter** to approve and enable all servers.

### 3.4 Verify Loading

After approval, you should see:

```
Loading MCP servers...
✓ filesystem
✓ sequential-thinking
✓ puppeteer

MCP tools available: 15
```

**If you see these checkmarks, SUCCESS!** 🎉

---

## Step 4: Verify MCP is Working

### 4.1 Check Server Status

In Claude Code, type:

```
/mcp
```

**Expected Output:**
```
MCP Servers (3):

filesystem
  - 5 tools available
  - Status: Running

sequential-thinking
  - 3 tools available
  - Status: Running

puppeteer
  - 7 tools available
  - Status: Running
```

### 4.2 Run Diagnostic

Type:

```
/doctor
```

Look for the **MCP Config Diagnostics** section:

```
MCP Config Diagnostics

[OK] Project config (shared via .mcp.json)
Location: D:\your-project\.mcp.json
  └ [OK] [filesystem] Configured correctly
  └ [OK] [sequential-thinking] Configured correctly
  └ [OK] [puppeteer] Configured correctly
```

**No warnings or errors = perfect!**

### 4.3 Test Filesystem MCP

Try this command:

```
"List all JavaScript files in this project"
```

**Expected Behavior:**
- Claude will autonomously search your project
- Lists all `.js` files it finds
- Shows file paths and possibly sizes

**If Claude asks you to run a command manually, MCP is NOT working yet.**

### 4.4 Test Sequential Thinking MCP

```
"Think through how to improve my project architecture"
```

**Expected Behavior:**
- Claude uses structured multi-step reasoning
- Shows thinking process steps
- Provides detailed analysis

### 4.5 Test Puppeteer MCP

```
"Take a screenshot of google.com"
```

**Expected Behavior:**
- Claude launches a browser
- Navigates to google.com
- Captures screenshot
- Saves file and shows path

---

## Step 5: Add More MCP Servers (Optional)

### 5.1 GitHub MCP

**Requires:** GitHub Personal Access Token

1. **Get a GitHub Token:**
   - Go to: https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Select scopes: `repo`, `workflow`, `read:org`
   - Copy the token

2. **Add to `.mcp.json`:**

```json
{
  "mcpServers": {
    "filesystem": { ... },
    "github": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

3. **Restart Claude Code**

**Test:**
```
"List open issues in this repository"
"Create a PR for my changes"
```

### 5.2 Brave Search MCP

**Requires:** Brave Search API Key (2,000 free queries/month)

1. **Get API Key:**
   - Go to: https://brave.com/search/api/
   - Sign up for free account
   - Copy API key

2. **Add to `.mcp.json`:**

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

3. **Restart Claude Code**

**Test:**
```
"What's the latest Electron security update?"
"Search for best practices for React hooks"
```

---

## Common Post-Setup Issues

### Issue: "No MCP servers configured" after setup

**Solutions:**

1. **Verify file location:**
   ```bash
   ls -la .mcp.json
   # Must be in project root, NOT .claude/.mcp.json
   ```

2. **Check you're in the right directory:**
   ```bash
   pwd
   # Should show your project path
   ```

3. **Restart from project directory:**
   ```bash
   cd D:\your-project
   claude
   ```

### Issue: MCP servers show warnings in `/doctor`

**Common warnings:**

#### "Windows requires 'cmd /c' wrapper"
**Fix:** Use `"command": "cmd"` and `"/c"` as first arg (see Step 2.2)

#### "Permission denied" or "ENOENT"
**Fix:**
- Verify npx is in PATH: `npx --version`
- Try global install: `npm install -g @modelcontextprotocol/server-filesystem`

#### "Invalid path"
**Fix:**
- Use forward slashes: `"D:/project"` not `"D:\\project"`
- Verify path exists: `ls D:/project`

### Issue: Servers load but tools don't work

**Debugging steps:**

1. **Check tool availability:**
   ```
   /mcp
   ```
   Should show "X tools available" for each server

2. **Try a simple test:**
   ```
   "List files in current directory"
   ```

3. **Check permissions:**
   - Windows Firewall might block npx
   - Antivirus might interfere
   - Try running PowerShell as Administrator

4. **Check logs:**
   - Look for errors in Claude Code output
   - Check Windows Event Viewer for crashes

---

## Next Steps

- ✅ **Working?** Proceed to [Examples](EXAMPLES.md) for more configurations
- ❌ **Issues?** See [Troubleshooting Guide](TROUBLESHOOTING.md)
- 🪟 **Windows-specific problems?** Check [Windows-Specific Guide](WINDOWS-SPECIFIC.md)

---

## Quick Reference

### Directory Structure
```
D:\your-project\
├── .mcp.json          ← MCP config HERE
├── .claude/
│   └── settings.local.json
├── src/
└── ...
```

### Essential Commands
```bash
# Start Claude Code
cd D:\your-project
claude

# Check MCP status
/mcp

# Run diagnostics
/doctor

# Test filesystem
"List all files"
```

### File Template
```json
{
  "mcpServers": {
    "server-name": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-name", "args..."],
      "env": {
        "ENV_VAR": "value"
      }
    }
  }
}
```

---

**Next:** [Examples →](EXAMPLES.md)

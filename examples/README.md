# MCP Configuration Examples

This directory contains working `.mcp.json` examples you can copy to your project.

---

## 📁 Available Examples

### `basic-three-servers.json`
**No API keys required!**

Includes:
- Filesystem (project exploration)
- Sequential Thinking (complex reasoning)
- Puppeteer (browser automation)

**Quick start:**
```bash
# Copy to your project root and rename
cp basic-three-servers.json D:/your-project/.mcp.json

# Edit path to your project
# Change: "D:/your-project" to actual path

# Start Claude Code
cd D:/your-project
claude
```

---

### `with-github-brave.json`
**Requires API keys**

Includes all basic servers plus:
- GitHub (requires Personal Access Token)
- Brave Search (requires API key)

**Setup:**
1. Copy file
2. Replace `YOUR_TOKEN_HERE` with actual tokens
3. **DO NOT commit this file with real tokens!**

---

## 🔒 Security Note

**Never commit files with real API keys/tokens!**

Add to your project's `.gitignore`:
```gitignore
.mcp.json
.mcp.secrets.json
```

---

## 📋 Using These Examples

### Method 1: Direct Copy
```bash
cp examples/basic-three-servers.json .mcp.json
```

### Method 2: Merge with Existing
If you already have `.mcp.json`, copy specific servers from examples.

### Method 3: Reference
Use as a template and customize for your needs.

---

## ✏️ Customization

**All examples require:**
1. Replace `"D:/your-project"` with your actual path
2. Use forward slashes: `D:/path` not `D:\path`
3. Windows requires `"command": "cmd"` with `"/c"` arg

**For API-key examples:**
1. Get required API keys (see [Setup Guide](../docs/SETUP-GUIDE.md))
2. Replace placeholder values
3. Keep tokens secure!

---

## 🧪 Testing

After copying:

1. **Restart Claude Code**
   ```bash
   cd D:/your-project
   claude
   ```

2. **Approve servers** when prompted

3. **Verify with:**
   ```
   /mcp
   /doctor
   ```

4. **Test functionality:**
   ```
   "List all files in this project"
   ```

---

## 🆘 Issues?

See the [Troubleshooting Guide](../docs/TROUBLESHOOTING.md) for solutions to common problems.

---

**Back to:** [Main README](../README.md) | [Setup Guide](../docs/SETUP-GUIDE.md)

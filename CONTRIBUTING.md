# Contributing to Claude MCP Windows Guide

Thank you for considering contributing to this guide! This document was created through real troubleshooting, and contributions from the community help make it better.

---

## 🎯 Types of Contributions Welcome

### 1. Bug Reports / Issue Documentation
- Found a new issue not covered in the guide?
- Discovered a different error message?
- Hit a roadblock we didn't document?

**Please share!** Your experience helps others.

### 2. Solutions & Workarounds
- Found an alternative solution?
- Discovered a better approach?
- Have a Windows-version-specific fix?

**Document it!** Add to troubleshooting or create new section.

### 3. New MCP Server Examples
- Set up a server not in our examples?
- Have a working config for an obscure setup?
- Created a useful combination?

**Share the config!** Add to `docs/EXAMPLES.md`.

### 4. Documentation Improvements
- Typos, grammar, clarity
- Better explanations
- Additional context

**All improvements welcome!**

---

## 📝 How to Contribute

### For Documentation Changes

1. **Fork this repository**

2. **Create a feature branch:**
   ```bash
   git checkout -b feature/add-slack-mcp-example
   ```

3. **Make your changes:**
   - Edit existing files in `docs/`
   - Or create new files
   - Follow existing formatting style

4. **Test your changes:**
   - Re-read for clarity
   - Check all links work
   - Verify code examples are correct

5. **Commit with clear message:**
   ```bash
   git commit -m "Add Slack MCP configuration example"
   ```

6. **Push and create PR:**
   ```bash
   git push origin feature/add-slack-mcp-example
   ```
   Then create Pull Request on GitHub.

---

### For New Issues/Solutions

**Format for new issues:**

```markdown
## Issue: [Short Description]

### Symptom
What you see/experience

### Cause
Why it happens (if known)

### Solution
Step-by-step fix

### Tested On
- Windows version: Win 11
- Claude Code version: 2.0.37
- Node.js version: v22.18.0
```

**Add to appropriate doc:**
- General issues → `docs/TROUBLESHOOTING.md`
- Windows-specific → `docs/WINDOWS-SPECIFIC.md`
- Config examples → `docs/EXAMPLES.md`

---

### For New MCP Server Examples

**Include:**

```json
{
  "mcpServers": {
    "server-name": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-name"],
      "env": {
        "API_KEY": "placeholder"
      }
    }
  }
}
```

**Plus:**
- Purpose/description
- Setup instructions (how to get API keys)
- Test commands
- Any gotchas or special notes

---

## 🎨 Style Guide

### Markdown Formatting

**Headers:**
```markdown
# Top Level (Only in main files)
## Major Sections
### Subsections
#### Details
```

**Code Blocks:**
````markdown
```json
{ "example": "json" }
```

```bash
# Shell commands
echo "example"
```
````

**Callouts:**
```markdown
**⚠️ Warning:** Important caution
**✅ Tip:** Helpful hint
**❌ Don't:** What not to do
**✅ Do:** What to do instead
```

### File Naming

- Use kebab-case: `windows-specific.md`
- Clear, descriptive names
- Group related examples in `examples/`

### Commit Messages

**Format:**
```
[type]: Short description

Longer explanation if needed.

- List of changes
- Another change
```

**Types:**
- `docs:` Documentation changes
- `fix:` Bug fix in examples/instructions
- `feat:` New section or major addition
- `style:` Formatting, typos
- `refactor:` Reorganization

**Examples:**
```
docs: Add PostgreSQL MCP example

Added complete example with connection string format,
security notes, and test commands.

feat: Create Windows 10 specific troubleshooting section

Windows 10 has different permission model than Win 11.
Added section documenting the differences.

fix: Correct GitHub token scope requirements

Previously listed wrong scopes. Updated to correct
minimal set: repo, workflow, read:org
```

---

## ✅ Review Criteria

Before submitting, ensure:

- [ ] Changes are accurate (tested if possible)
- [ ] Formatting matches existing docs
- [ ] All code examples use Windows `cmd /c` syntax
- [ ] Links work
- [ ] No API keys or secrets in examples (use placeholders)
- [ ] Spelling & grammar checked
- [ ] Clear and helpful for readers

---

## 🤝 Community Guidelines

### Be Helpful
- Assume good intent
- Explain clearly
- Include context

### Be Specific
- ❌ "It didn't work"
- ✅ "Got error: [exact error message] when running [exact command]"

### Document Failures Too
- What you tried that *didn't* work is valuable!
- Helps others avoid dead-ends
- Shows troubleshooting process

### Stay On Topic
- This guide is for MCP + Windows + Claude Code
- Other platforms: Create separate guides or link to external resources

---

## 📞 Questions?

- **Have a question before contributing?** Open an issue first!
- **Not sure where something belongs?** Ask in the issue/PR!
- **Found a security issue?** Email instead of public issue

---

## 🙏 Recognition

All contributors will be:
- Listed in release notes
- Credited in commit history
- Appreciated by the community!

**Quality over quantity** - One well-documented solution is more valuable than many incomplete ones.

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License (same as this project).

---

## 🎓 Learning From Each Other

This guide was created by:
- **A human user** encountering real Windows MCP setup issues
- **An AI (Claude)** helping troubleshoot and document solutions
- **Future contributors** (that's you!) adding their experiences

Each contribution makes this guide better for everyone!

---

**Thank you for contributing!** 🎉

# MCP Server Configuration Examples

Working configuration examples for popular MCP servers on Windows.

---

## 🎯 Basic Servers (No API Keys Required)

### Filesystem MCP

**Purpose:** Gives Claude autonomous access to explore your entire project.

**Configuration:**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/your-project"]
    }
  }
}
```

**Replace:** `"D:/your-project"` with your actual project path.

**Test Commands:**
```
"List all JavaScript files in this project"
"Find all TODO comments"
"Show me the directory structure"
"Which files were modified in the last week?"
```

---

### Sequential Thinking MCP

**Purpose:** Enables structured multi-step reasoning for complex problems.

**Configuration:**
```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-sequential-thinking"],
      "env": {
        "DISABLE_THOUGHT_LOGGING": "false"
      }
    }
  }
}
```

**Test Commands:**
```
"Think through the best architecture for my app"
"Think harder about optimizing this algorithm"
"Plan a refactoring strategy for this codebase"
```

---

### Puppeteer MCP

**Purpose:** Browser automation for testing, screenshots, and web scraping.

**Configuration:**
```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-puppeteer"]
    }
  }
}
```

**Test Commands:**
```
"Take a screenshot of google.com"
"Test my local website at localhost:3000"
"Scrape the latest news from example.com"
"Fill out the form on my webpage and submit it"
```

---

## 🔑 API-Key Servers

### GitHub MCP

**Purpose:** Repository management, PR creation, issue tracking.

**Setup:**
1. Get GitHub Personal Access Token: https://github.com/settings/tokens
2. Select scopes: `repo`, `workflow`, `read:org`
3. Copy token (starts with `ghp_`)

**Configuration:**
```json
{
  "mcpServers": {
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

**⚠️ Security:** Don't commit this file with your token! Add `.mcp.json` to `.gitignore`.

**Test Commands:**
```
"List open issues in this repository"
"Create a PR for my changes"
"Show me recent commits"
"Create an issue for this bug"
```

---

### Brave Search MCP

**Purpose:** Real-time web search (2,000 free queries/month).

**Setup:**
1. Sign up: https://brave.com/search/api/
2. Get API key from dashboard
3. Copy key

**Configuration:**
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

**Test Commands:**
```
"What's the latest Node.js security update?"
"Search for best practices for React hooks 2024"
"Find recent articles about Windows MCP setup"
```

---

### Google Drive MCP

**Purpose:** Access files in Google Drive, read Docs/Sheets.

**Setup:**
1. Create Google Cloud project
2. Enable Google Drive API
3. Create OAuth credentials
4. Run auth flow (see docs)

**Configuration:**
```json
{
  "mcpServers": {
    "gdrive": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-gdrive"],
      "env": {
        "GDRIVE_CREDENTIALS_PATH": "D:/your-project/.gdrive-credentials.json"
      }
    }
  }
}
```

**Test Commands:**
```
"List files in my Google Drive"
"Read the contents of 'Project Plan.docx'"
"Search for spreadsheets with 'budget' in the name"
```

---

## 🗄️ Database Servers

### PostgreSQL MCP (Read-Only)

**Purpose:** Query PostgreSQL databases safely (read-only mode).

**Setup:**
- Have PostgreSQL database running
- Get connection string

**Configuration:**
```json
{
  "mcpServers": {
    "postgresql": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://username:password@localhost:5432/database_name"
      ]
    }
  }
}
```

**Connection String Format:**
```
postgresql://[user]:[password]@[host]:[port]/[database]
```

**Example:**
```
postgresql://admin:secretpass@localhost:5432/myapp_db
```

**Test Commands:**
```
"Show me all tables in the database"
"Query users created in the last 7 days"
"What's the schema for the 'orders' table?"
```

---

### MongoDB MCP

**Purpose:** Query MongoDB databases.

**Setup:**
- Have MongoDB running
- Get connection string

**Configuration:**
```json
{
  "mcpServers": {
    "mongodb": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "mcp-mongo-server",
        "mongodb://username:password@localhost:27017/database_name"
      ],
      "env": {
        "MCP_MONGODB_READONLY": "true"
      }
    }
  }
}
```

**Connection String Format:**
```
mongodb://[user]:[password]@[host]:[port]/[database]
```

**Example:**
```
mongodb://admin:password123@localhost:27017/myapp
```

**Test Commands:**
```
"Show me all collections"
"Query the 'users' collection"
"Find documents with status 'active'"
```

---

### Slack MCP

**Purpose:** Read Slack messages, send messages, manage channels.

**Setup:**
1. Create Slack app: https://api.slack.com/apps
2. Add bot scopes: `channels:read`, `channels:history`, `chat:write`, `users:read`
3. Install to workspace
4. Copy Bot User OAuth Token (starts with `xoxb-`)
5. Get Team ID from workspace settings URL

**Configuration:**
```json
{
  "mcpServers": {
    "slack": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-bot-token-here",
        "SLACK_TEAM_ID": "T01234567"
      }
    }
  }
}
```

**Test Commands:**
```
"List channels in Slack"
"Read recent messages from #general"
"Send a message to #dev-team"
```

---

## 🔗 Combined Configuration

**Full example with multiple servers:**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/projects/myapp"]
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
    },
    "github": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxx"
      }
    },
    "brave-search": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "BSA_xxxxxxxxxxxx"
      }
    }
  }
}
```

---

## 🎨 Project-Specific Examples

### Web Development Project

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/projects/website"]
    },
    "puppeteer": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-puppeteer"]
    },
    "github": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxx"
      }
    },
    "brave-search": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "BSA_xxxx"
      }
    }
  }
}
```

**Use Cases:**
- "Test my website UI in browser"
- "Find best practices for responsive design"
- "Create a PR for the new feature"
- "Analyze all CSS files for unused styles"

---

### Data Science Project

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/projects/ml-model"]
    },
    "sequential-thinking": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-sequential-thinking"]
    },
    "postgresql": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://analyst:password@localhost:5432/analytics_db"
      ]
    },
    "brave-search": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "BSA_xxxx"
      }
    }
  }
}
```

**Use Cases:**
- "Query training data from database"
- "Think through model architecture improvements"
- "Find recent papers on neural network optimization"
- "Analyze all Jupyter notebooks for common patterns"

---

### Full-Stack App

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "D:/projects/fullstack-app"]
    },
    "github": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxx"
      }
    },
    "postgresql": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://dev:devpass@localhost:5432/app_db"
      ]
    },
    "mongodb": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "mcp-mongo-server",
        "mongodb://dev:devpass@localhost:27017/app_cache"
      ],
      "env": {
        "MCP_MONGODB_READONLY": "true"
      }
    },
    "puppeteer": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-puppeteer"]
    }
  }
}
```

**Use Cases:**
- "Test the login flow in browser"
- "Query database for active users"
- "Create a PR with bug fix"
- "Check MongoDB cache for stale entries"

---

## 🔒 Security Best Practices

### 1. Never Commit API Keys

**Add to `.gitignore`:**
```gitignore
# MCP config with secrets
.mcp.json

# Or use separate file for secrets
.mcp.secrets.json
```

### 2. Use Environment Variables (Advanced)

Instead of hardcoding, use env vars:

**Windows:**
```powershell
# Set environment variable
$env:GITHUB_TOKEN = "ghp_xxxx"
$env:BRAVE_API_KEY = "BSA_xxxx"
```

**In `.mcp.json`:**
```json
{
  "mcpServers": {
    "github": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

### 3. Use Read-Only Database Access

Always use read-only credentials for databases:

```json
"postgresql://readonly_user:pass@host:5432/db"
```

```json
"env": {
  "MCP_MONGODB_READONLY": "true"
}
```

### 4. Limit API Key Scopes

- **GitHub:** Only grant necessary scopes (`repo` for private, `public_repo` for public only)
- **Slack:** Only required permissions
- **Database:** Read-only users

---

## 📋 Template

Copy and customize:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "cmd",
      "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-package-name", "optional-args"],
      "env": {
        "ENV_VAR_NAME": "value"
      }
    }
  }
}
```

**Key points:**
- Always use `"command": "cmd"` on Windows
- First arg must be `"/c"`
- Use forward slashes in paths
- Env vars optional but useful for API keys

---

## 🧪 Testing New Servers

When adding a new MCP server:

1. **Test npx command directly:**
   ```bash
   npx -y @modelcontextprotocol/server-name --help
   ```

2. **Add to `.mcp.json` with `cmd /c`**

3. **Restart Claude Code**

4. **Check with `/doctor`** for warnings

5. **Verify with `/mcp`** that server is running

6. **Test with simple command** specific to that server

---

**Back to:** [Setup Guide](SETUP-GUIDE.md) | [Main README](../README.md)

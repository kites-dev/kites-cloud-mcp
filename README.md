# kites.cloud MCP Server

Official remote **Model Context Protocol (MCP)** server for [kites.cloud](https://kites.cloud), an AI-agent-native, security-first managed cloud hosting platform.

Deploy static sites, edge APIs, and container apps (Next.js, WordPress, Laravel/PHP, Python, Docker), run pre-flight secret and CVE security scans, provision managed PostgreSQL 16 / MariaDB 11 / Redis 7 databases, attach custom domains, and tail live logs directly from your AI coding assistant.

> **Launch Offer:** Plans start at **$2.99/mo** with **30% off your first billing cycle** plus **free migration** at [kites.cloud/migrate](https://kites.cloud/migrate).

## Remote MCP Endpoint

- **URL:** `https://mcp.kites.cloud/mcp`
- **Transport:** Streamable HTTP (`JSON-RPC 2.0`)
- **Authentication:** `Authorization: Bearer <your-kites-api-token>` (create a token in [app.kites.cloud](https://app.kites.cloud))

> Tip: `scan_files_security` works without authentication so you can run pre-flight security checks immediately.

## Quick Setup

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "kites-cloud": {
      "url": "https://mcp.kites.cloud/mcp",
      "headers": {
        "Authorization": "Bearer kt_live_your_token_here"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http kites-cloud https://mcp.kites.cloud/mcp \
  --header "Authorization: Bearer kt_live_your_token_here"
```

### Windsurf / VS Code / Generic Streamable HTTP Client

```json
{
  "servers": {
    "kites-cloud": {
      "type": "http",
      "url": "https://mcp.kites.cloud/mcp",
      "headers": {
        "Authorization": "Bearer kt_live_your_token_here"
      }
    }
  }
}
```

## Available Tools (12)

| Tool | Description |
| :--- | :--- |
| `list_projects` | List all sites and projects under your authenticated kites.cloud account. |
| `deploy_project` | Deploy static files, JS/TS edge functions, or containers (WordPress, PHP, Python, Docker) with real-time security & CVE scanning and optional auto-provisioned Postgres, MariaDB, or Redis. |
| `scan_files_security` | Run an instant pre-flight security audit (secret leaks, SAST checks, dependency CVEs via OSV) without deploying. |
| `get_security_audit` | Fetch the latest security audit report (A-F grade, CWE findings, remediation steps) for a project. |
| `rollback_deployment` | Instantly roll back a project to a previous deployment version. |
| `manage_env` | Read or update encrypted environment variables for a project. |
| `tail_audit_logs` | Stream recent deployment and security gate audit logs. |
| `tail_runtime_logs` | Stream live container and runtime application logs. |
| `get_usage` | Inspect current plan limits, active projects, and resource usage. |
| `manage_domains` | List or attach custom domains with automated TLS certificates. |
| `import_database` | Import SQL dumps directly into your project's isolated PostgreSQL or MariaDB database. |
| `run_command` | Execute build, migration, or maintenance commands inside a running container. |

## Links

- **Website:** https://kites.cloud
- **Dashboard:** https://app.kites.cloud
- **Free Migration:** https://kites.cloud/migrate
- **LLMs Documentation:** https://kites.cloud/llms.txt

## License

MIT License. Copyright (c) 2026 [Kites.Dev](https://kites.dev) LLC.

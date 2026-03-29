# MCP OAuth Gateway - Directory Structure

Source of truth: `DIRECTORY_STRUCTURE.md` at repo root.

## Repository Type: Monorepo with Git Submodules

## Top-Level Layout

```
mcp-oauth-gateway/
├── .github/              # GitHub Actions workflows
├── auth/                 # OAuth authorization service (uses mcp-oauth-dynamicclient)
├── coverage-spy/         # Code coverage monitoring
├── docs/                 # Jupyter Book documentation
├── scripts/              # Utility/automation scripts (~169 files)
├── tests/                # Test suite (~93 test files)
├── traefik/              # Reverse proxy config (dynamic/, docker-compose.yml)
│
├── mcp-oauth-dynamicclient/          # [SUBMODULE] RFC 7591/7592 OAuth server
├── mcp-streamablehttp-proxy/         # [SUBMODULE] Stdio → HTTP/SSE wrapper
├── mcp-streamablehttp-client/        # [SUBMODULE] HTTP/SSE → stdio client
├── mcp-fetch-streamablehttp-server/  # [SUBMODULE] Native fetch server
├── mcp-echo-streamablehttp-server-stateful/   # [SUBMODULE] Echo diagnostic (stateful)
├── mcp-echo-streamablehttp-server-stateless/  # [SUBMODULE] Echo diagnostic (stateless)
│
├── mcp-echo-base/        # Shared base class (Template Method pattern, not a submodule)
├── mcp-echo-stateful/    # Docker config only
├── mcp-echo-stateless/   # Docker config only
├── mcp-everything/       # Docker config only
├── mcp-fetch/            # Docker config only (stdio wrapper)
├── mcp-fetchs/           # Docker config only (fetch variant)
├── mcp-filesystem/       # Docker config only (sandboxed FS)
├── mcp-memory/           # Docker config only (knowledge graph)
├── mcp-playwright/       # Docker config only (browser automation)
├── mcp-sequentialthinking/ # Docker config only
├── mcp-time/             # Docker config only
├── mcp-tmux/             # Docker config only
│
├── .env.example          # Environment config template
├── .gitmodules           # 6 submodules registered
├── CLAUDE.md             # Claude Code AI guidance
├── DIRECTORY_STRUCTURE.md # This document
├── docker-compose.yml    # Main compose file
├── justfile              # Command runner (44KB)
├── pixi.toml / pixi.lock # Pixi dependency management
├── pytest.ini            # Pytest config
├── ruff.toml             # Linter config
└── utils.py              # Shared utilities
```

## Submodule Source Layout (each submodule)

```
<submodule>/
├── src/<pkg_name>/       # Python source
│   ├── server.py / proxy.py / cli.py / etc.
│   └── __init__.py
├── pyproject.toml
├── README.md
├── CLAUDE.md
└── .git                  # Own repo
```

## Key Source Files by Submodule

| Submodule | Main source |
|-----------|-------------|
| mcp-oauth-dynamicclient | src/mcp_oauth_dynamicclient/{server,routes,auth_authlib,rfc7592,models,config,redis_client,keys}.py |
| mcp-streamablehttp-proxy | src/mcp_streamablehttp_proxy/{server,proxy,cli}.py |
| mcp-streamablehttp-client | src/mcp_streamablehttp_client/{proxy,cli,config,oauth}.py |
| mcp-fetch-streamablehttp-server | src/mcp_fetch_streamablehttp_server/{server,transport,fetch_handler}.py |
| mcp-echo-streamablehttp-server-stateless | src/mcp_echo_streamablehttp_server_stateless/server.py |
| mcp-echo-streamablehttp-server-stateful | src/mcp_echo_streamablehttp_server_stateful/server.py |
| mcp-echo-base (not submodule) | src/mcp_echo_base/server_base.py |

## Package Manager: pixi (not pip/poetry/uv)

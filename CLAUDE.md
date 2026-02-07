# CLAUDE.md — Alpaca MCP Server

## Project Overview

Alpaca MCP Server is a Python-based Model Context Protocol (MCP) server that integrates with the Alpaca Trading API. It exposes 43 tools for stock, ETF, options, and crypto trading through AI assistants (Claude Desktop, Cursor, VS Code, etc.). Licensed under MIT.

- **Version**: 1.0.9 (synchronized across `pyproject.toml`, `__init__.py`, `server.json`, `manifest.json`, `server.yaml`)
- **Python**: >=3.10
- **Build system**: hatchling
- **MCP framework**: FastMCP (`mcp>=1.21.0,<2.0.0`)

## Repository Structure

```
├── src/alpaca_mcp_server/       # Main package
│   ├── __init__.py              # Version and metadata
│   ├── cli.py                   # Click CLI: init, serve, status commands
│   ├── config.py                # ConfigManager: .env loading, validation, credential masking
│   ├── server.py                # Core MCP server: 43 tools, lazy client init (~3,170 lines)
│   └── helpers.py               # Utility functions: parsing, formatting, options logic (~536 lines)
├── .github/
│   ├── core/user_agent_mixin.py # Custom User-Agent for API calls
│   └── workflows/stale.yaml     # GitHub Actions: stale issue/PR cleanup
├── .well-known/mcp/manifest.json # MCP registry manifest (43 tool definitions)
├── charts/alpaca-mcp-server/    # Kubernetes Helm charts
├── assets/                      # Logo images
├── pyproject.toml               # Package config, dependencies, tool settings
├── requirements.txt             # Simplified dependency list
├── server.json                  # MCP PyPI registry metadata
├── server.yaml                  # MCP Docker registry metadata
├── Dockerfile                   # Python 3.11-slim container
├── install.py                   # Cross-platform install helper
├── .env.example                 # Example environment configuration
└── README.md                    # Comprehensive user documentation
```

## Development Setup

### Install dependencies

```bash
pip install -e ".[dev]"
```

### Required environment variables

Create a `.env` file (or use `alpaca-mcp-server init`):

```
ALPACA_API_KEY=<your_key>
ALPACA_SECRET_KEY=<your_secret>
ALPACA_PAPER_TRADE=True
```

Optional: `TRADE_API_URL`, `TRADE_API_WSS`, `DATA_API_URL`, `STREAM_DATA_WSS`

### Run the server

```bash
alpaca-mcp-server serve                              # stdio transport (default)
alpaca-mcp-server serve --transport streamable-http   # HTTP transport
alpaca-mcp-server serve --transport streamable-http --port 9000
```

### CLI commands

| Command   | Purpose                                  |
|-----------|------------------------------------------|
| `init`    | Interactive credential setup, writes `.env` |
| `serve`   | Start the MCP server                     |
| `status`  | Show config summary without exposing secrets |

## Build and Quality Tools

### Linting and formatting (Ruff)

```bash
ruff check src/                  # Lint
ruff format src/                 # Format
```

Configuration in `pyproject.toml`: line-length=100, target-version=py310.

### Type checking (mypy)

```bash
mypy src/
```

Configuration in `pyproject.toml`: strict mode, ignore_missing_imports=true.

### Testing (pytest)

```bash
pytest
```

Test directory: `tests/`, file pattern: `test_*.py`. Note: no test files exist yet.

### Docker

```bash
docker build -t alpaca/mcp-server .
```

## Architecture & Key Patterns

### Server initialization

`server.py` uses **lazy client initialization** — Alpaca API clients (`TradingClient`, `StockHistoricalDataClient`, etc.) are only created on first tool call via `_ensure_clients()`. This allows the MCP server to start even without credentials configured.

### Authentication modes

1. **HTTP Authorization header** (OAuth Bearer Token) — checked first via `contextvars.ContextVar`
2. **API key/secret from environment** — fallback

### Tool organization (43 tools in `server.py`)

Each tool is an `async` function decorated with `@mcp.tool()`:

- **Account & Positions** (3): `get_account_info`, `get_all_positions`, `get_open_position`
- **Assets** (2): `get_asset`, `get_all_assets`
- **Corporate Actions** (1): `get_corporate_actions`
- **Portfolio** (1): `get_portfolio_history`
- **Watchlists** (7): CRUD operations on watchlists
- **Market Calendar/Clock** (2): `get_calendar`, `get_clock`
- **Stock Data** (7): bars, quotes, trades, latest, snapshot
- **Crypto Data** (8): bars, quotes, trades, latest, snapshot, orderbook
- **Options Data** (3): contracts, quotes, snapshots
- **Orders** (4): `get_orders`, `place_stock_order`, `place_crypto_order`, `cancel_order_by_id`/`cancel_all_orders`
- **Position Management** (5): close, close all, exercise options, option orders

### Helper utilities (`helpers.py`)

- **Timeframe parsing**: flexible string→`TimeFrame` enum conversion ("5Min", "1Hour", "30minutes")
- **Date/time parsing**: ISO datetime with timezone support (UTC, ET, EST, EDT)
- **Data formatting**: OHLCV bars, quotes, trades → human-readable strings
- **Options helpers**: expiration expression parsing, strategy detection, order validation, error messages

### UserAgentMixin (``.github/core/user_agent_mixin.py`)

Adds a custom User-Agent header to all Alpaca API requests. Imported dynamically; falls back to unsigned clients if unavailable.

### AlpacaMCPServer class (`cli.py` → `server.py`)

The `AlpacaMCPServer` class wraps server startup. It loads the `.env` from the given path and calls `mcp.run()` with the configured transport.

## Code Conventions

- **Async tools**: All MCP tools are `async def` and call `_ensure_clients()` at entry
- **Error handling**: try/except with user-friendly messages; options errors include specific permission-level guidance
- **Type hints**: Full type annotations on all functions (Optional, Union, List, Dict, etc.)
- **String formatting**: f-strings throughout; multi-line formatted output for market data
- **Line length**: 100 characters max
- **Imports**: Standard library → third-party → local; relative imports preferred (with absolute fallback)
- **Security**: Never log/expose API keys; mask sensitive values in summaries; `.env` files get 0o600 permissions on Unix
- **Docstrings**: Present on all tool functions with parameter descriptions

## Version Bumping

When updating the version, it must be changed in all of these files:

1. `pyproject.toml` — `version` field
2. `src/alpaca_mcp_server/__init__.py` — `__version__`
3. `server.json` — `version` field
4. `.well-known/mcp/manifest.json` — `version` field
5. `server.yaml` — check for version references

## Key Dependencies

| Package        | Purpose                          |
|----------------|----------------------------------|
| `mcp`          | MCP framework (FastMCP server)   |
| `alpaca-py`    | Alpaca Trading API client SDK    |
| `python-dotenv`| .env file loading                |
| `click`        | CLI framework                    |

Dev: `ruff` (lint/format), `mypy` (type checking), `pytest` + `pytest-asyncio` (testing)

## Deployment Options

- **Local**: `pip install alpaca-mcp-server` or `uvx alpaca-mcp-server`
- **Docker**: `Dockerfile` in repo root (Python 3.11-slim)
- **Kubernetes**: Helm charts in `charts/alpaca-mcp-server/` (ClusterIP service, nginx ingress, HPA)

## Important Notes

- Paper trading is the default (`ALPACA_PAPER_TRADE=True`). Live trading requires explicit opt-in.
- The server supports both `stdio` (for local MCP clients) and `streamable-http` (for remote/OAuth deployments) transports.
- No test files exist yet — `tests/` directory is configured but empty.
- The only CI/CD pipeline is a stale-issue bot (`.github/workflows/stale.yaml`). No automated tests or build checks run in CI.

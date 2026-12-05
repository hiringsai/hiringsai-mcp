# Hiringsai MCP Server

<img src="assets/logo.png" alt="hiringsai.com" width="420">

**Free AI tools across build, automate and computer suites — for agents and developers.**

- **Live MCP endpoint:** `https://hiringsai.com/mcp` (Streamable HTTP, POST-only; GET returns 405 — no API key)
- **Website:** https://hiringsai.com/ · **Support:** support@hiringsai.com
- **Privacy:** https://hiringsai.com/privacy/ · **Terms:** https://hiringsai.com/terms/

Hiringsai is the always-on agent platform: Agent (build + deploy), Automate (AI + connectors) and AIComputer (a real computer with AI). This MCP server exposes its free-tools catalog: list and inspect tools, generate text with the platform model, and run tools that have an API core.

**Not read-only:** `ai_complete` generates text with the Hiringsai platform model (Llama 3.1 8B, rate-limited) and `run_tool` executes a tool's API core. The other tools are read-only lookups and in-browser utilities.

## Tools (28)

| Tool | What it does |
|---|---|
| `list_tools` | List the HiringsAI free tools with suite, availability and page URL. |
| `get_tool` | Get one HiringsAI tool by slug. |
| `ai_complete` | Generate text with the HiringsAI platform model (Llama 3.1 8B). |
| `run_tool` | Run a HiringsAI tool that has an API core. |
| `tool_database_schema_designer` | Free database schema designer: describe tables in plain text, get PostgreSQL, MySQL or SQLite CREATE TABLE SQL, foreign keys, indexes, an ER diagram and a data dictionary. |
| `tool_regex_workshop` | Test regular expressions with live highlighting, capture groups and replace previews. |
| `tool_json_data_studio` | Free JSON formatter, validator and repair tool: line and column errors, visible auto-repair, JSONPath-style query, tree and table views, sort and filter, schema and TypeScript inference, flatten and unflatten, CSV export. |
| `tool_csv_to_chart` | Free CSV to chart maker: bar, stacked, line, area, scatter, pie and donut charts with several series, number and date detection, skipped-cell report, PNG and SVG export and a text description. |
| `tool_git_commit_doctor` | Diagnose commit messages against Conventional Commits and good-message practice, with rewrites. |
| `tool_env_config_checker` | Free .env file checker in your browser: parse and quoting problems, duplicate keys, live secret patterns, production risks, undefined ${VAR} references and a comparison with .env.example. |
| `tool_dockerfile_builder` | Generate a production-grade Dockerfile for your stack: multi-stage, non-root, cached layers. |
| `tool_sql_query_builder` | Build SELECT queries visually - tables, columns, joins, filters, ordering, limits - and copy clean SQL. |
| `tool_slug_seo_checker` | Free URL slug maker and checker in your browser: slugs from titles in any language, findings from Google's URL structure guidance (hyphens, case, fragments, parameters, percent encoding) and a percent-encoded link. |
| `tool_color_system_builder` | Build an accessible color system from one brand color: shades, contrast-checked pairs, and CSS variables to paste. |
| `tool_email_template_builder` | Build professional email templates - outreach, follow-up, announcement, newsletter - with subject lines and preview text. |
| `tool_changelog_page_maker` | Turn release notes into a clean, grouped changelog page you can preview and copy as a single HTML page. |
| `tool_cron_schedule_builder` | Free cron expression builder and checker: plain-English explanation, field-by-field breakdown, next runs in any timezone with daylight saving, warnings for the day-of-month and day-of-week union rule, Quartz conversion, crontab line. |
| `tool_file_renamer_batch` | Free batch file rename script maker in your browser: find and replace with regex, prefix, suffix, numbering, case, collision checks, a bash script with an undo script and a PowerShell script. |
| `tool_data_dedupe_cleaner` | Free CSV and list deduplicator: choose match columns, ignore case, spaces, punctuation, accents or phone formatting, keep first, last or most complete row, merge empty cells, review near duplicates, see every removed line. |
| `tool_currency_unit_converter` | Convert units instantly and currencies at rates you control. |
| `tool_invoice_generator` | Free invoice generator in your browser: line items, discount, tax, exact whole-cent totals, print or save as PDF, copy as text and a CSV download. |
| `tool_utm_link_builder` | Free UTM link builder in your browser: nine campaign parameters, bulk links, existing query parameters kept, exact encoding, required-field checks and a CSV download. |
| `tool_http_request_builder` | Free HTTP request builder in your browser: methods, query parameters, headers, Bearer and Basic auth, JSON, form and raw bodies, with request checks and code for curl, fetch, Python requests and Node. |
| `tool_json_diff_checker` | Free JSON diff checker: semantic compare with exact paths, type changes, array matching by id or ignoring order, ignore paths, number tolerance, JSON5-style comments, RFC 6902 JSON Patch export and a Markdown report. |
| `tool_timezone_scheduler` | Free timezone meeting planner: add cities, set working hours per person, see start times that fit everyone, daylight-saving warnings for the exact date, copy the schedule or download an .ics file. |
| `tool_survey_results_analyzer` | Paste survey responses (CSV) and get instant distributions: answer counts, percentages, numeric stats and free-text summaries. |
| `tool_inventory_reorder_calc` | Paste stock levels and reorder points; get the exact reorder list with suggested quantities and days-of-stock-left. |
| `tool_subscription_cost_auditor` | List your subscriptions and see the real monthly and annual burn, per-category totals, and the costliest items. |

## Connect

### Claude Code
```bash
claude mcp add --transport http hiringsai https://hiringsai.com/mcp
```

### Claude Desktop / Cursor / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "hiringsai": {
      "url": "https://hiringsai.com/mcp"
    }
  }
}
```

### VS Code (`mcp.json`)
```json
{
  "servers": {
    "hiringsai": {
      "type": "http",
      "url": "https://hiringsai.com/mcp"
    }
  }
}
```

### Continue (`config.yaml`)
```yaml
mcpServers:
  - name: hiringsai
    type: streamable-http
    url: https://hiringsai.com/mcp
```

### LibreChat (`librechat.yaml`)
```yaml
mcpServers:
  hiringsai:
    type: streamable-http
    url: https://hiringsai.com/mcp
```

No environment variables, API keys, or accounts are required.

## Registry metadata
Published to the Official MCP Registry twice: as `io.github.hiringsai/hiringsai` v0.1.0 (GitHub-authenticated) and as `com.hiringsai.company/hiringsai` v0.1.0 (domain-authenticated via DNS proof at hiringsai.com). `server.json` in this repo is the domain-namespaced file.

## License
MIT — see [LICENSE](LICENSE). This repository contains listing, documentation and install configuration for the hosted Hiringsai MCP server; the server itself is operated at hiringsai.com.

# Hirings AI MCP server

<img src="assets/logo.png" alt="Hirings AI" width="420">

- **Registry name:** [`com.hiringsai/hiringsai`](https://registry.modelcontextprotocol.io/v0.1/servers/com.hiringsai%2Fhiringsai/versions/latest)
- **MCP endpoint:** `https://hiringsai.com/mcp` (Streamable HTTP; no Hirings AI account or API key required)
- **Website:** https://hiringsai.com/ · **Support:** support@hiringsai.com
- **Privacy:** https://hiringsai.com/privacy/ · **Terms:** https://hiringsai.com/terms/

Hirings AI makes website tools available to MCP clients. The server does not open a browser or operate the website's interface. The `runs` label in `list_tools` and `get_tool` describes the website page. The `runnable` and `input_schema` fields describe whether and how an MCP client can run the tool on the server. The page link is provided as a reference, not as a substitute for a supported MCP result.

## Full tool catalog

Hirings AI exposes **139 website tools** through MCP. Use the [live website tool catalog](https://hiringsai.com/api/v1/tools) for all tool names and page links. Both public MCP URLs (`https://hiringsai.com/mcp` and `https://mcp.hiringsai.com`) return **177 entries** in `tools/list`: those same 139 website tools, four helpers (`list_tools`, `get_tool`, `run_tool`, and `ai_complete`), 10 list/get tools for site content, and 24 `account_*` tools that need a free app key (start with `account_create_app`). The result examples below cover a subset of the catalog; they do not limit what an MCP client can call. For the current inventory and input schemas, call `tools/list`.

## What an MCP client gets back

Use the MCP method `tools/list` for the current list of callable tools and their input schemas. Call a named tool with `tools/call` to get its result. The examples below cover the utilities previously described here as website tools. Depending on the tool, the server returns text, structured data, or content such as SVG, CSV, HTML, or calendar text inside the response, not a browser download. A result can contain warnings or validation details; check those before using generated files or commands. Do not assume every tool in the full catalog only reads data: some tools make external requests or store data.

| Tool | What the client receives |
|---|---|
| `list_tools` | A JSON list of tools with each tool's identifier, category, page link, availability, and input schema when it can run on the server. |
| `get_tool` | A JSON record for one tool with the same details, or an error if the identifier is unknown. |
| `ai_complete` | Generated text from the platform model. The tool is rate-limited. |
| `run_tool` | The selected tool's own result, or an error. Pass the tool's identifier and its inputs. |
| `tool_database_schema_designer` | SQL table definitions, warnings or problems, a data dictionary, and an SVG relationship diagram. It does not create a database. |
| `tool_regex_workshop` | Match count, positions and capture groups, replacement and split previews, and an explanation or warnings. |
| `tool_json_data_studio` | JSON text and diagnostics, plus results as available for the input and operation, such as query results, CSV text, a JSON schema, and TypeScript definitions. |
| `tool_csv_to_chart` | SVG markup for the chart, a plain-text description, the plotted data as CSV text, and column summaries and notes. This call does not return a PNG. |
| `tool_git_commit_doctor` | A list of findings and suggested rewrites for the supplied commit messages. It does not create or change commits. |
| `tool_env_config_checker` | A summary, findings, a text report, and example environment-file content. Use sample values, not real credentials. |
| `tool_dockerfile_builder` | Dockerfile and `.dockerignore` text, with a summary and warnings. It does not build or run a container. |
| `tool_sql_query_builder` | SQL text, an explanation, checks, and the tables recognized from the input. It does not run the query. |
| `tool_slug_seo_checker` | A URL-friendly slug, checks for the supplied page details, and an encoded URL where applicable. |
| `tool_color_system_builder` | A shade scale, contrast results, and code for the generated colors. |
| `tool_email_template_builder` | Subject suggestions, preview text, the draft body, checks, and plain-text, HTML, and `.eml` content. It does not send email. |
| `tool_changelog_page_maker` | Preview text, a summary of the entries, and HTML for the changelog page. It does not publish the page. |
| `tool_cron_schedule_builder` | A plain-English schedule, a field breakdown, upcoming run times, timing notes, and a crontab line. It does not schedule a job. |
| `tool_file_renamer_batch` | A rename preview, checks, Bash and PowerShell scripts, a Bash undo script, and a CSV mapping. It does not rename files. |
| `tool_data_dedupe_cleaner` | The cleaned table or list, counts of kept and removed rows, warnings, a report, and removed rows. |
| `tool_currency_unit_converter` | The conversion result, formula, and equivalent units. Bulk results or a currency result are included when applicable. Currency conversion uses a rate you supply. |
| `tool_invoice_generator` | Invoice text, CSV text, totals, and any validation problems. It does not send an invoice or return a PDF. |
| `tool_utm_link_builder` | A list of generated campaign links and any warnings or errors for each link. |
| `tool_http_request_builder` | Example commands or code for curl, JavaScript, Node, and Python, plus warnings or errors. It does not send the request. |
| `tool_json_diff_checker` | A change summary, exact changed paths, a line comparison, a Markdown report, and a JSON Patch where supported. |
| `tool_timezone_scheduler` | Suggested meeting times, local times for each zone, clock-change notes, a summary, and iCalendar text for the selected time. It does not book a meeting. |
| `tool_survey_results_analyzer` | A text and Markdown report, a CSV summary, and a Net Promoter Score result where applicable. |
| `tool_inventory_reorder_calc` | Stock and reorder calculations, issues with input rows, and the order and stock-analysis tables as CSV text. It does not place orders. |
| `tool_subscription_cost_auditor` | Costs by subscription and category, totals, flags and upcoming charges from the inputs, plus CSV and renewal-calendar text. It does not change subscriptions. |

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
`server.json` describes the canonical Official MCP Registry entry, `com.hiringsai/hiringsai`. The earlier `io.github.hiringsai/hiringsai` Registry record is deprecated as a duplicate and is not a second listing request.

## License
MIT — see [LICENSE](LICENSE). This repository contains listing, documentation and install configuration for the hosted Hiringsai MCP server; the server itself is operated at hiringsai.com.

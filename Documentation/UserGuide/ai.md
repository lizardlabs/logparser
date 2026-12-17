# AI, Agents and MCP

> **Use your AI assistant through ULP's CLI, MCP and packaged skills.** Built-in AI chat is an unpublished experimental prototype under development and internal testing.

## Contents

- [Overview](#overview)
- [From a question to a reusable analysis](#from-a-question-to-a-reusable-analysis)
- [Choose an AI or Agent Integration](#choose-an-ai-or-agent-integration)
- [Packaged Agent Skills](#packaged-agent-skills)
- [Connect an Agent Through MCP](#connect-an-agent-through-mcp)
- [Independent agent sessions](#independent-agent-sessions)
- [JSON or TOON for agent results](#json-or-toon-for-agent-results)
- [Use ULP Directly From an Agent](#use-ulp-directly-from-an-agent)
- [Generating SQL Queries](#generating-sql-queries)
- [Example Prompts](#example-prompts)
- [Configuration](#configuration)
- [What Data May Leave Your Computer](#what-data-may-leave-your-computer)
- [AI Disclaimer](#ai-disclaimer)
- [Troubleshooting](#troubleshooting)
- [Experimental AI chat status](#experimental-ai-chat-status)

## Overview

An external assistant can use ULP to inspect source code, query structured files, analyze logs and export bounded results. ULP supplies the parser, SQLite engine, schemas and deterministic commands. The assistant's host supplies the model and controls its credentials, approvals and network requests.

Begin with discovery, inspect the actual schema, preview a few rows and bind query values. Materialize expensive inputs once when several questions reuse the same data. Follow the packaged skill for the task.

## From a question to a reusable analysis

You can start with a question about files and let an external assistant draft the SQL. Give it the source scope and goal, let it inspect the schema and a small preview, then ask it to show the query and explain the result. The same dataset can support several follow-up questions through the CLI or a shared MCP session.

An assistant can propose combinations that would take time to assemble manually. A join can correlate a deployment list with errors, a window function can compare adjacent events, and JSON functions can select relevant metadata. A materialized SQLite snapshot lets many follow-up queries reuse one parse. Bounded summaries give the assistant relevant evidence to work with.

### A worked error-categorization example

The included JSON fixture has `timestamp`, `level` and `message` fields. After inspecting that schema, you could ask the assistant for this analysis.

```text
Use the events table in ULP. Categorize error messages as Timeout, Retry or Other.
Count each category and include one original message as an example. Show the SQL
and the classification rules, order by count then category, and return at most
10 categories. Keep the query so I can refine it for the next investigation.
```

A query for that request is shown below.

<!-- ai-example: error-categories -->
```sql
WITH classified AS (
    SELECT CASE
               WHEN lower(message) LIKE '%timeout%' THEN 'Timeout'
               WHEN lower(message) LIKE '%retry%' THEN 'Retry'
               ELSE 'Other'
           END AS category,
           message
    FROM events
    WHERE upper(level) = 'ERROR'
)
SELECT category, COUNT(*) AS errors, MIN(message) AS example
FROM classified
GROUP BY category
ORDER BY errors DESC, category
LIMIT 10;
```

This SQL is included as `samples/sql/Investigation/error-categories.sql`. Run it from the extracted ULP directory.

```powershell
ulp --input JSON --from .\samples\data\monitoring-events.json --table events `
    --query-file .\samples\sql\Investigation\error-categories.sql --format Markdown
```

| category | errors | example |
| --- | ---: | --- |
| Other | 1 | Earlier failure |
| Retry | 1 | Retry exhausted |
| Timeout | 1 | Upstream timeout |

Each error receives the first matching category. The rules are visible in the `CASE` expression. Ask the assistant to inspect Other messages, refine the phrases, compare a different time window or join another source on an observed identifier. Keep the query and its source scope with the result so the analysis can be rerun.

Choose `--format Excel --output-file reports/error-categories.xlsx` for a workbook. Add `--also-pipeline JSON=reports/error-categories.json` to export the same result for another tool. Save useful parameterized SQL in the Query library and turn a recurring finding into a scheduled check when appropriate.

### Questions for different roles

| Role | Ask an assistant to explore | Useful SQL techniques |
| --- | --- | --- |
| Administrators | Which errors repeat, which services differ from a baseline and where storage is growing | Grouping, joins between snapshots and numeric size comparisons |
| DevOps and SRE | How failure rate and latency changed around a deployment | Time-window joins, conditional aggregation, percentiles and comparisons |
| Developers | Which declarations, imports or dependency references relate to a proposed change | Filtered code snapshots, joins and selected source spans |
| Investigators | Which identifiers, message patterns or time windows connect the supplied records | Timelines, rare-value counts, reviewed categories and explicit joins |
| Data analysts | Which records are missing, duplicated or inconsistent between exports | Anti-joins, duplicate-key checks, casts and window functions |
| AI-assisted and vibe coders | What code exists, where a feature lives and what build/test evidence says after an edit | Structural searches, text context, indexed snapshots and before/after queries |
| IT support and consultants | Which files or machine-state records explain a reported difference | File inventories, snapshot comparisons and reproducible exports |

The input schema determines the available fields and join keys. Ask for a bounded preview first, then broaden a query once its rows and counts make sense. The [audience stories](README.md) show runnable starting points for these jobs.

## Choose an AI or Agent Integration

| Integration | Useful for | Configuration |
| --- | --- | --- |
| CLI plus packaged skills | Repository investigation and repeatable local automation | Give the agent the executable and relevant skill folder |
| MCP over STDIO | Discoverable tools, saved queries and shared SQLite sessions | Configure the client's MCP server to run `ulp --mcp` |
| Built-in ULP AI chat | Experimental development and internal testing | Unpublished; excluded from the release |

An external agent can use CLI and MCP together. Use the discovered executable path for CLI calls. In-memory tables belong to the process/session that created them, so use the same MCP session or persist an ordinary SQLite database when sharing results across processes.

## Packaged Agent Skills

The portable package includes four optional Markdown skill folders under `skills`:

| Skill | Typical requests |
| --- | --- |
| `ulp-repository-search` | Find literal or regular-expression matches, return exact line ranges, search globs, and exclude build/vendor folders |
| `ulp-code-intelligence` | Run bounded structural searches or materialize a reusable SQLite code index for symbols, calls, imports, inheritance, APIs, documentation, diagnostics, duplicates, metrics, and exact source spans |
| `ulp-data-investigation` | Inspect CSV, JSON, YAML, logs, events, files, SQLite, and other supported sources before building bounded queries |
| `ulp-query-automation` | Reuse saved recipes, bind parameters, apply lifecycle SQL, enforce conditions, and fan one result out to several writers |

Each folder contains a `SKILL.md` plus any supporting references. A skill is guidance for the agent; it is not executable code, a ULP input provider, or permission to access data. The agent still invokes the public `ulp` CLI, and normal client approvals still apply. The data-investigation skill includes a schema-grounded planning reference that requires provider discovery, table description, a bounded preview, reviewed parameters, and materialization before repeated scans.

### Install the skills in Codex

For repository-only use, copy the complete desired folders to `.agents/skills` at the repository root. For personal use across repositories, copy them to `$HOME/.agents/skills`. Keep every folder name and its references intact. Codex normally detects skill additions automatically; restart Codex if they do not appear.

```powershell
$ulpSkills = 'C:\Tools\ULP\skills'
$repoSkills = Join-Path (Get-Location) '.agents\skills'
New-Item -ItemType Directory -Path $repoSkills -Force | Out-Null
Copy-Item (Join-Path $ulpSkills 'ulp-repository-search') $repoSkills -Recurse
Copy-Item (Join-Path $ulpSkills 'ulp-code-intelligence') $repoSkills -Recurse
Copy-Item (Join-Path $ulpSkills 'ulp-data-investigation') $repoSkills -Recurse
Copy-Item (Join-Path $ulpSkills 'ulp-query-automation') $repoSkills -Recurse
```

Ensure the packaged `ulp.exe` is on `PATH`, or adapt the skill's example commands to use its absolute path. Invoke a skill explicitly when you want to force that workflow:

```text
$ulp-repository-search find every use of "retry policy" in C# and VB files,
exclude bin and obj, keep two context lines, and return at most 50 matches.
```

```text
$ulp-code-intelligence map the public API and call hints around QueryRunner.
Use bounded ULP code queries first, then inspect exact source spans before making
conclusions. Do not modify the repository.
```

For a small question, the skill uses the bundled `code-symbol`, `code-calls`, `code-context`, and related recipes directly against the files. For a larger investigation, ask it to create a task-local code index so that many follow-up SQL queries reuse one scan:

```text
$ulp-code-intelligence materialize src and tests into a temporary ULP code index.
Map public APIs, inheritance, candidate callers, duplicate declaration bodies,
complexity hotspots, and parser diagnostics. Return exact source spans for every
important finding, report the database path, and remove it when the task is done.
```

The agent can build that index with `ulp ingest ... --parser SourceCode`, add indexes for paths and symbols, query it with ordinary SQLite, and refresh it transactionally with `--replace`. Materialization is useful for repeated investigation and before/after comparisons; it does not turn ULP's extracted call and behavior hints into compiler-resolved facts. The packaged skill contains copy-ready workflows in `ulp-code-intelligence/references/materialized-codebase.md` and a broader recipe catalog in `references/query-recipes.md`.

Codex skill locations and invocation behavior are documented in [OpenAI's skill guide](https://developers.openai.com/codex/build-skills). Other compatible agents may use different skill locations; follow the client documentation and review `SKILL.md` before installation.

### What a good agent response should preserve

Ask the agent to keep evidence that another person can verify:

- source path, table name, query, and named parameter values;
- file paths and 1-based line numbers for repository evidence;
- row limits, exclusions, and whether results were truncated;
- parser diagnostics and the difference between syntax hints and compiler/runtime facts;
- the exact output path for generated artifacts;
- an explicit statement when zero rows were returned rather than treating it as a failure.

## Connect an Agent Through MCP

The [worked agent cases](tutorials.md) show complete coding and incident-analysis workflows with fictional fixtures and checked output. The coding case joins source and test evidence before an edit/check/refresh cycle. The incident case joins four formats with explicit time windows, builds an evidence timeline and exports multiple result sets. Both include [named MCP session instructions](tutorials.md).

Start ULP as a local STDIO MCP server:

```powershell
ulp --mcp
ulp --mcp --database C:\Data\agent-session.sqlite --queries-dir C:\Data\ulp-queries
```

Use an absolute executable path in client configuration. Do not wrap the command in a script that prints banners to standard output because stdout carries the MCP protocol.

After the client starts the server, ULP's initialization guidance includes the exact installed CLI and skills paths. Resource-capable clients can read `ulp://runtime` and then `ulp://skills/{name}`. The runtime resource lists every packaged skill with its exact `SKILL.md` path and resource URI. If a client does not show MCP resources, call `GetRuntimeInfo`, `ListAgentSkills`, and `GetAgentSkill` instead. You should not need to manually point the agent at the executable or skills folder after MCP initialization.

The complete generated setup includes copy-ready configuration for Codex/ChatGPT desktop, VS Code and GitHub Copilot, GitHub Copilot CLI, Claude Desktop, Cursor, and other STDIO clients: [MCP client configuration](reference/generated/mcp-reference.md#client-configuration).

A reliable first conversation separates inspection from execution:

```text
Use the ULP MCP server. List saved file queries, inspect the `dir` recipe, and
load it with extension=.log and source=C:\Logs\*. Show the prepared SQL and
bindings, but do not execute it yet.
```

After reviewing the prepared SQL:

```text
Execute that prepared recipe with the same arguments. Return the ten largest
files with their original paths and sizes. Do not export or modify anything.
```

For an ad-hoc data source, the preferred tool order is:

1. `ListDataProviders` (or `DiscoverDataProviders` for filtered JSON metadata, support evidence and availability);
2. `GetRecordProviderHelp` for the selected provider;
3. `CreateVirtualTable` for each source;
4. `ListTables` and `DescribeTable`;
5. `MaterializeTable` if a join/window plan rescans a streaming table;
6. `ExecuteQuery` with a bounded exploratory query;
7. `ListResultWriters` and `ExportQuery` only when an output artifact is requested.

For a saved recipe, use `ListSavedQueries`, `GetSavedQuery`, `LoadSavedQuery`, review `preparedSql` and `bindings`, then call `ExecuteSavedQuery`. Loading does not execute; execution may read source data. ULP returns JSON from query tools for interoperability and exposes other formats through explicit export.

### Configure common MCP clients

| Client | Recommended entry point | ULP server type |
| --- | --- | --- |
| Codex / ChatGPT desktop / Codex IDE extension | Settings > MCP servers, `codex mcp add`, or `.codex/config.toml` | STDIO |
| VS Code / GitHub Copilot | **MCP: Add Server** or `.vscode/mcp.json` | STDIO |
| GitHub Copilot CLI | `/mcp add`, `copilot mcp add`, or `~/.copilot/mcp-config.json` | Local/STDIO |
| Claude Desktop | Local server configuration; ULP is not packaged as a `.mcpb` extension | STDIO |
| Cursor | `.cursor/mcp.json` or Cursor MCP settings | STDIO |

Client schemas and configuration locations evolve independently of ULP. The generated reference records the values ULP needs, while the linked client documentation is authoritative for the surrounding file shape.

## Independent agent sessions

Call `GetRuntimeInfo` to discover the installed CLI path instead of searching the disk or guessing a release folder. The response also identifies the working directory, Query library, skills directory, skill entry points, and resource URIs. It does not expose API keys or connection strings. Skill reads accept only discovered packaged names; arbitrary paths and traversal are rejected.

For parallel tasks, call `CreateSession` once per task and pass the returned `sessionId` on every data tool call. This includes virtual-table creation, table inspection, query and saved-query execution, exports, materialization, dropping tables, and history. Help and recipe discovery remain shared. Calls that omit the ID use the existing default database.

Named sessions each have their own in-memory tables and history. One busy session does not hold the database lock for another. There are at most 32 named sessions; close unused ones with `CloseSession`. A busy-session error means an operation already owns that session; wait or use another task session, not repeated identical submissions. The five-second contention limit is not a query runtime limit.

Before closing, export anything worth keeping. A separate CLI process cannot see in-memory or TEMP tables from an MCP session. For cross-process reuse, explicitly materialize to a file-backed SQLite database and report its path. A snapshot also needs a refresh policy: changed source files do not update previously materialized rows automatically.

Session IDs are not credentials or authorization boundaries. All tasks share the process's operating-system account and file permissions. See the [MCP reference](reference/generated/mcp-reference.md) for examples and client setup.

## JSON or TOON for agent results

Keep JSON as the default for MCP interoperability. `ExecuteQuery` returns JSON; use `ExportQuery` with `writer: "TOON"` when a consuming agent explicitly supports TOON. This changes result representation, not the MCP protocol envelope or tool arguments.

TOON can avoid repeating column names for uniform rows. It is not automatically smaller for nested, irregular, or very small results, and a smaller byte count does not prove fewer model tokens or more accurate answers. Do not promise a fixed saving or assume a model understands unfamiliar syntax correctly.

For your actual workload, compare the **same selected columns and rows** in both formats, include metadata and tool-envelope overhead, count tokens with the target model's tokenizer, and check that the agent recovers every value, NULL, type, newline, and delimiter correctly. Keep JSON when the consumer expects structured JSON. Use TOON only when the measured saving is worthwhile and round-trip interpretation remains reliable.

The most dependable reduction comes before formatting: filter rows, project only needed fields, aggregate, return source spans instead of entire files, and materialize once for repeated analysis. A 30-row evidence table in JSON usually serves an investigation better than an entire repository dumped in any compact format.

## Use ULP Directly From an Agent

### Make ULP the first choice for code investigation

Place a short policy in your repository's agent-instruction file so you do not need to repeat it in every prompt. Adapt the scope and installation path to your workspace:

```text
For code inventory and repeated code analysis, prefer ULP over repeated shell
file scans. Discover ULP's executable via MCP GetRuntimeInfo when available.
Inspect SourceCode help, schema, and Code library recipes before writing SQL.
Start with a bounded subtree and exclude dependencies and generated output.
Use a separate MCP session for this task and pass its sessionId consistently.
For many questions, materialize once into a task-local SQLite snapshot and reuse it.
Select only fields needed for the question; return paths and exact source spans.
Use TextLine for literal phrases or bounded context that structural parsing misses.
Verify important findings against source. Text matches and parser hints do not
prove runtime dispatch or semantic call relationships. Report parser diagnostics.
Do not modify source code or remove a persistent snapshot without task authority.
Report the snapshot path and refresh it deliberately after source changes.
```

Useful investigation recipes:

| Question | ULP approach | Evidence to return |
| --- | --- | --- |
| Which declarations implement parsing? | Filter `SourceCode` by kind/name; inspect signatures and bodies only for candidates. | Full name, language, file, start/end line |
| What is the public surface of this component? | Query declaration/accessibility fields from the actual schema. | Types, public members, signatures, spans |
| Where might a changed method be called? | Use the Code call recipes, then verify candidates in source. | Caller/callee hints, source text, uncertainty |
| Which methods deserve review first? | Rank available complexity/size metrics and inspect parser diagnostics. | Metric, declaration, span; no unsupported quality verdict |
| Which files contain a phrase? | Use `TextLine` or the saved text-search recipe before structural parsing. | Matching path, line number, bounded context |
| What is between these two lines? | Inspect `TextLine` fields and filter the recorded line-number column to the requested range. | Exact text with line numbers |
| Are comments misleading a structural search? | Disable comments in `SourceCode`; use text search separately when comments are relevant. | Search scope and parser options |
| Do many questions need the same repository? | Materialize rows once, index repeatedly filtered columns, then reuse ordinary SQLite tables. | Snapshot path, source scope, creation/refresh state |
| Did the source change? | Rebuild a deliberate snapshot; compare stable paths, names, spans, and available hashes. | Added/removed/changed candidates, verified examples |

Start with the [code-snapshot tutorial](tutorials.md#build-a-searchable-code-snapshot). The Code library also includes language-specific queries for C#, VB.NET, Razor, HTML, JavaScript, TypeScript, Python, Java, and Markdown. Read the recipe's description and parameters before using it; do not assume every language provides identical fields or compiler-level semantic resolution.

MCP is optional. Any agent allowed to run commands can use ULP as a deterministic local tool. Prefer machine-readable, bounded output:

```powershell
ulp search "TODO|FIXME" . --regex --recursive `
  --include "*.cs" --include "*.vb" `
  --exclude "bin/**" --exclude "obj/**" `
  --limit 100 --format jsonl
```

```powershell
ulp -i SourceCode --from '.\src\*' --table code `
  --query "SELECT FileName, Kind, Name, StartLine, EndLine FROM code WHERE Name=@name LIMIT 50" `
  --param name=QueryRunner --format JSON --no-pager
```

```powershell
ulp -c.dir --from 'C:\Logs\*' --param extension=.log `
  --format JSON --no-pager --no-env
```

Useful practices for agent calls:

- use `--no-env` when inherited user settings would make a run non-reproducible;
- use `--format JSON` or `jsonl` search output when the agent must parse rows;
- use a small `LIMIT` during discovery and widen only after inspecting the schema;
- pass values with `--param` instead of substituting text into SQL;
- choose `--output none` with `--expect-scalar`, `--require-rows`, or `--require-condition` for automation gates;
- require explicit approval before remote access, destructive SQL, Query library mutations, output overwrite, or post-actions.

## Generating SQL Queries

Give the agent the source path, intended result and limits. Ask it to discover the provider's fields before proposing SQL. Useful instructions include the following.

1. Read `GetRuntimeInfo` and the relevant packaged skill.
2. Discover providers or saved queries and inspect their documented options.
3. Create a named input table and call `DescribeTable`.
4. Preview a bounded result, then build the query from those field names.
5. Use bound values for filters and review any writes or exports.
6. Return the query, a concise result and reproducible invocation.

For repeated source-code searches, materialize a persistent code index and index the actual search keys. Include paths and source spans in results so another tool can read the selected code precisely. See the [development tutorial](tutorials.md).

## Example Prompts

```text
Use ULP to inspect src recursively, excluding bin, obj and vendor folders.
Discover the SourceCode schema first. Materialize a temporary code index,
find declarations and callers of LoadSettings, and return paths and exact
line spans. Distinguish semantic references from name-only matches.
```

```text
Read the supplied syslog files with ULP's Syslog provider. Inspect the schema,
preview five records, then count Warning-or-more-urgent messages by host.
Report records with unknown priority separately. Do not guess the year of
legacy timestamps. Show the SQL and a bounded result.
```

```text
Inspect this CSV, discover its headers, then group sales by region using bound
date filters. Export the reviewed result as CSV and show the output path.
```

## Configuration

Configure the model, API keys and provider URL in the external agent or MCP client. ULP's released CLI and MCP server require no AI API key. Follow the [MCP client examples](#connect-an-agent-through-mcp) and [packaged skill instructions](#packaged-agent-skills).

The retained `--help-ai` topic reports the unpublished status of built-in chat. Its old enablement switches and SQL-shell commands return a clear unavailable message.

## What Data May Leave Your Computer

CLI/MCP execute with the account's file and database permissions. Results returned to an external assistant can include source text, paths, event messages and query data. That assistant may send them to its model provider according to its configuration. Schema names and error details can also disclose sensitive information.

Choose bounded projections, omit secrets and inspect the client's retention/network settings. Review queries that write files, alter databases or contact remote sources. See [security guidance](security.md).

## AI Disclaimer

Generated SQL and interpretations can be incorrect. Verify field names, units, timestamp assumptions, joins and filters against the source. Review destructive statements and output destinations before execution. The configured assistant's provider terms and data handling apply to its model requests.

## Troubleshooting

### The assistant invents tables or functions

Ask it to discover the provider, describe the created table and inspect available functions before generating SQL. A skill supplies operating instructions, while schema discovery supplies the actual field names.

### A table exists in MCP but a CLI call cannot see it

An in-memory SQLite table is process/session-local. Continue in the same MCP session or materialize ordinary tables in a SQLite file that the CLI opens.

### The assistant cannot find the executable or skills

Call `GetRuntimeInfo` or read `ulp://runtime`. Confirm the installed paths exist and the client can execute the command. Recheck the client's MCP startup configuration after moving an installation.

### Built-in chat commands are unavailable

This release reports that experimental AI chat is not published. Use the supported CLI/MCP integration with your assistant.

## Experimental AI chat status

The parked prototype explores schema-aware natural-language SQL proposals, query explanation and a review-before-execution conversation. It requires further development and internal testing. Its configuration and availability may change.

Publication of the built-in chat prototype is undecided. Release binaries support external assistants through the CLI/MCP and agent-skill integrations described above.

## Related Documentation

- [CLI and configuration reference](reference.md)
- [Input and output formats](inputs-and-outputs.md)
- [Tutorials](tutorials.md)
- [Samples](samples.md)

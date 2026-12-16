# ClickHouse Cloud: New-User Onboarding Teardown

> 🚧 **Draft, work in progress.** This is a raw friction log from my first hands-on session with ClickHouse Cloud. I'm turning it into a full teardown with an activation funnel definition, prioritized recommendations, success metrics, and an agent-onboarding (MCP/CLI) walkthrough. Expect updates.

## About this project
I'm Harleen Kaur, a Senior Product Manager on Microsoft Power BI Core AI, where I work on self-serve analytics and agentic AI experiences. To understand the ClickHouse Cloud first-run experience, I signed up as a new trial user and recorded every point of friction between signup and my first query results.

**Goal:** Find what slows a new user's path to first value, and suggest specific, measurable fixes.

**Approach**
- **Persona:** A new trial user who's an experienced BI practitioner using ClickHouse Cloud for the first time
- **Journey:** Sign up, create a service, review scaling settings, load sample data, explore it in the SQL console, and filter it in the table view
- **Tested:** December 2026. The product changes quickly, so some issues may already be fixed.
- **Severity:** High means it blocks or misleads the user. Medium means the user needs a workaround. Low means it's minor confusion.

## Friction log
| # | Area | What happened | Why it matters | Suggested improvement | Severity |
|---|---|---|---|---|---|
| 1 | Settings → Scaling | The settings didn't explain what "3 replicas · 16 GiB ↔ 120 GiB" and "Idling: 15 minutes" mean or how they affect cost. | New users can't tell how much they'll spend, which can lead to unexpected bills or overprovisioning during a trial. | Explain each setting in plain language, show estimated cost as settings change, and offer a "Trial / Dev" preset. | High |
| 2 | Settings → Scaling (default) | A new trial service starts with 3 replicas and up to 120 GiB, which is more than needed for exploring sample data. | Trial credits may run out faster than expected. | Use a smaller default for trial services, or ask users about their workload during setup. | Medium |
| 3 | Data sources → Load sample data | After I clicked **Get started**, the step showed as complete, but none of the dataset cards were clearly marked as selected. | Users can't confirm what they're about to import. | Highlight the selected card and show a summary, such as "Selected: NYC Taxi (930 MB)," next to **Import dataset**. | Medium |
| 4 | Data sources → Destination database | I couldn't create a destination database from the dropdown. I had to open SQL Console and run `CREATE DATABASE`. | Users have to leave the flow and know SQL DDL to organize their data. | Add **+ New database** to the dropdown, or suggest a database name based on the dataset. | Medium |
| 5 | Data sources → Load sample data | There wasn't a clear way to see which sample datasets were already loaded. I had to query `system.tables`. | Users may import the same data twice or lose track of what's available. | Show **Loaded ✓** on loaded datasets, with row counts and a link to query them. | Low |
| 6 | SQL console → Idle service | When the service was idle, the SQL console showed a "Wake service" banner, and table schemas weren't available until I woke it. | Idle behavior affects whether users can even browse metadata, which isn't obvious from the scaling settings. | Keep schema metadata available while the service is idle, or wake the service automatically when the user opens the console. | Low |
| 7 | Sample data (inconsistent options) | The SQL home page lists "15 example datasets," but the Load sample data page offers only 3. | Users may not know how to get the other datasets. | Make every example dataset available from one catalog, with one-click import for each. | Low |
| 8 | SQL console → Error message | A query on `uk_price_paid` returned "Unknown table expression identifier." The actual problem was that the `UK_property` database was empty because the sample data hadn't been imported. | The error doesn't explain the cause or tell the user how to fix it. | Show a plain-language error, such as "Table not found in UK_property (0 tables)," and link to **Load sample data**. | Medium |
| 9 | Data sources → Upload history | The import showed **success**, but the history didn't show which database or table it loaded into. My query still failed with "Unknown table." | Users can't easily connect a successful import to the table they need to query. | Add **Destination** (`database.table`) and row-count columns, and make **View data** open a ready-to-run query. | Medium |
| 10 | Wake service / View data | After I clicked **Wake service**, the banner still said the service was idle, with no progress indicator. **View data** opened a blank page with no message. | Users can't tell whether the service is starting, failed to start, or whether they need to do something. | Show the wake-up status, such as "Starting… ~30s," then open the data automatically when it's ready. Replace the blank page with a clear message. | High |
| 11 | Sample data → Table naming | The UK Property sample loaded as `pp_complete`, but the documentation and examples use `uk_price_paid`. | Example queries fail, and users have to search for the table. | Use the same table name in the sample data and documentation, or show the table name after import. | Medium |
| 12 | SQL console → Tables panel | The sidebar showed `UK_Taxi` with **0** and "No tables," but `system.tables` showed `UK_Taxi.pp_complete` with 27.45M rows. The UK data was also in the Taxi database. Clicking the **refresh icon** manually showed the table, but the sidebar should have updated automatically when the service woke up. | The table list can't be trusted. Users may also import data into the wrong database without noticing. | Refresh the table list automatically when the service wakes and after imports, and confirm the destination when import finishes. | High |
| 13 | Table view → Filter | I applied `postcode2` **is not null**, but blank cells still appeared. `postcode1` and `postcode2` both looked blank in every visible row. The values are likely empty strings (`''`), not NULLs, so the filter doesn't remove them. The available criteria are equals, does not equal, contains, in, not in, starts with, ends with, is null, and is not null. **None of them filters out empty text.** I tried **does not equal** with a blank value, but **Apply** was disabled. Without SQL, I couldn't filter out empty text. | Blank and NULL values look the same in the grid, so the filter seems broken. Non-SQL users won't know the difference. | Add an "is empty / is not empty" filter that handles both, show empty strings differently from NULL, and show a row count after filtering. | High |

## Agent onboarding (MCP / CLI), in progress
**Setup:** Gemini CLI v0.74.0 in a GitHub Codespace (Linux), with no ClickHouse configuration. **Started:** Dec 16, 2026
**Prompt:** "I have a ClickHouse Cloud account. Connect to it and show me what databases and tables I have, then run a sample query on one of them."

| # | Area | What happened | Why it matters | Suggested improvement | Severity |
|---|---|---|---|---|---|
| A1 | Agent discoverability | With no ClickHouse setup, the agent never mentioned ClickHouse's remote MCP server (`mcp.clickhouse.cloud/mcp`) or the `clickhousectl` CLI. Instead, it searched the machine for ClickHouse environment variables, a local `clickhouse-client` binary, and config files. *(Gemini then hit its free usage limit after 3 commands, so this covers only the agent's first approach.)* | Agents are now a signup and activation channel. If a general-purpose agent doesn't know about the official agent paths, a user who asks their agent to "connect to ClickHouse" stalls before running a single query. | Put the remote MCP server and `clickhousectl` front and center in places agents read first, such as the docs home page, `llms.txt`, and package READMEs. Publish a one-line setup command for popular agents (for example, `gemini mcp add` or a VS Code `mcp.json` snippet), and test regularly whether common agents suggest the right path from a plain prompt. | High |

## What worked well
| # | Area | Observation | Why it matters |
|---|---|---|---|
| 1 | Query performance | Queries returned results almost instantly. For example, one query read 27,450,499 rows (137.40 MB) in **542 ms**. | Speed is ClickHouse's main strength. Fast results make exploring data feel interactive. |

## Themes so far
- **Cost transparency:** Infrastructure settings aren't explained in terms of what they cost.
- **Unclear selection and progress:** The import flow doesn't clearly show what's selected or loaded.
- **SQL required in no-code flows:** Users need SQL for basic setup tasks.
- **Outdated status after idle:** After the service wakes, the console doesn't update service status, the table list, or "View data" automatically.
- **Agent discoverability:** A general-purpose agent doesn't find ClickHouse's official agent paths (MCP or CLI) from a plain prompt.

## Coming next
- [ ] Define activation for ClickHouse Cloud (for example, the first successful query on the user's own data)
- [ ] Map the activation funnel, list the events to instrument, and estimate the impact of the top blockers
- [ ] Prioritize recommendations by user impact, effort, and expected activation lift
- [ ] Repeat the journey as an AI agent using the ClickHouse MCP server and CLI, and compare agent and human onboarding friction *(started: see Agent onboarding above)*
- [ ] Add annotated screenshots

---
*This is an independent analysis based on my own trial account. I'm not affiliated with ClickHouse, Inc.*

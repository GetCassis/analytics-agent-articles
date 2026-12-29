# Reading notes

[Back to the directory](README.md)

Original titles, authors, dates, stack tags, and a short note on each article. For companies with several posts, start with the overview and work through the implementation details.

`Internal deployment` describes a team’s own use. `Vendor implementation` describes a product built for customers. Stack tags belong to the article, not the company’s entire stack.

## Alan

**[Re-inventing our craft: how Alan’s Data team is shaping its future with AI](https://medium.com/alan/re-inventing-our-craft-how-alans-data-team-is-shaping-its-future-with-ai-e8d73d095ece)** · Alan · April 2026 · `Internal deployment`

By Sebastien de Larquier ([@sdelarquier](https://github.com/sdelarquier)).

`Nao` · `Claude Code` · `Dust`

Alan’s data team describes using agents for analysis, development, and visualization, including what happened when colleagues outside the team started using them. Useful for the rollout questions: scoped write access, privacy, review fatigue, and how the team’s work changes. This is an adoption account rather than a full architecture walkthrough.

[Back to the directory](README.md)

## AngelList

**[The Semantic Layer Nobody Maintains](https://www.angellist.com/blog/the-semantic-layer-nobody-maintains)** · AngelList · August 2026 · `Internal deployment`

By Beau Rothrock.

`dbt` · `Snowflake` · `Devin` · `GitHub Actions` · `MCP`

AngelList generates its agent’s data catalog from dbt and Snowflake metadata and rebuilds it when changes merge. The post shows what can be pulled from metadata and application code, and where people still need to explain business definitions and check them with domain owners.

[Back to the directory](README.md)

## Anthropic

**[How Anthropic enables self-service data analytics with Claude](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude)** · Anthropic · June 2026 · `Internal deployment`

By Josh Cherry, Clement Peng, Johanne Jiao, Justin Leder, and Chen Chang.

`Claude Code` · `MCP` · `Git`

Anthropic uses Claude skills to guide analysis through agreed metric definitions, documentation, and raw data. When a data model changes, the team reviews the relevant skills and docs and reruns the affected tests. Includes templates you can adapt for your own skills.

**[Self-service data analytics in Slack: how Anthropic deploys Claude Tag for ad-hoc questions](https://claude.com/blog/self-service-data-analytics-in-slack-how-anthropic-deploys-claude-tag-for-ad-hoc-questions)** · Anthropic · August 2026 · `Internal deployment`

By Clement Peng and Lily Zhao, with contributions from Josh Cherry and Michael Segner.

`Claude Tag` · `Slack`

The follow-up on taking the same semantic layer, skills, and evaluations to everyone in Slack. Especially useful on keeping context current: skill files are treated as served content that the agent re-reads on every conversation, because data models change several times a day, and every answer logs which skill versions it loaded. The share of questions answered through the governed layer, tracked by domain, turned out to be the most actionable number: when it dips, a skill has drifted or a new class of questions has appeared. Also covers analyst runbook skills (forecasting, cohorts, funnels), a service account scoped to governed data with PII columns hidden, and labels on every query for audit and cost.

[Back to the directory](README.md)

## Astronomer

**[Building Kepler: Astronomer's Internal Data Assistant](https://www.astronomer.io/blog/building-kepler-astronomer-internal-data-assistant/)** · Astronomer · March 2026 · `Internal deployment`

By Josh Fell ([@josh-fell](https://github.com/josh-fell)) and Milton Li ([@milton-li](https://github.com/milton-li)).

`DuckDB` · `Snowflake` · `Airflow` · `Slack` · `Jupyter`

Astronomer built Kepler as a Slackbot and CLI for ad hoc warehouse questions. Instead of maintaining a semantic layer, the team indexes Snowflake metadata, Airflow and BI code, and table usage into a DuckDB context layer, then a discovery subagent searches that index before the main agent writes SQL. Useful for hybrid search over tables and lineage, a persistent Jupyter kernel for iterative analysis, and playbooks distilled from successful sessions when a question type goes wrong. The team extracted reusable patterns into an [open-source agent toolkit](https://github.com/astronomer/agents).

[Back to the directory](README.md)

## Babylist

**[What we learned building Data Doula, our analytics agent](https://www.babylist.com/engineering/blog/data-doula)** · Babylist · September 2026 · `Internal deployment`

By Arthur Wang.

`dbt` · `Slack` · `MCP`

Babylist’s Data Doula answers questions in Slack and over MCP. After two test sessions produced different, plausible but wrong definitions of “active user,” the team replaced one warehouse-wide query tool with one tool per semantic model, each limited to the tables, metrics, filters, and joins of a business domain; the agent says it doesn’t know rather than leave them. A small generator builds those semantic models from existing dbt metadata, so definitions change through dbt code review and shared concepts are defined once. Useful for the trade-offs of that bounded design, for telemetry such as negative feedback per semantic model, and for rollout: one deep domain first, and the data team tagging the agent in public channels.

[Back to the directory](README.md)

## Bitrise

**[Data Mage: meet our AI data analyst that lives in Slack](https://bitrise.io/blog/post/data-mage-meet-our-ai-data-analyst-that-lives-in-slack)** · Bitrise · July 2026 · `Internal deployment`

By Balazs Mate.

`PydanticAI` · `Claude` · `BigQuery` · `dbt` · `Metabase` · `Slack`

Bitrise shows the code-level shape of Data Mage: typed agent and tool definitions, dry-run cost checks, read-only SQL enforcement, a bounded schema surface, and PostgreSQL-backed memory split between curated and contributor tiers. The post is especially useful for what changed after launch: governed metrics became the default path, tables are ranked by references from dashboards and metrics, and every answer carries a provenance footer. It reports adoption and is candid that a proper evaluation harness is still the next step.

[Back to the directory](README.md)

## BlaBlaCar

**[(Re)Building an AI-Ready data universe at BlaBlaCar](https://medium.com/blablacar/building-an-ai-ready-data-universe-at-blablacar-cb15fbc42020)** · BlaBlaCar · September 2026 · `Internal deployment`

By Maxime Rosina.

`dbt` · `BigQuery` · `Markdown` · `SQL`

BlaBlaCar rebuilt a competitive-intelligence warehouse so people and analytics agents could use the same documented business logic. The post includes dbt doc blocks, naming conventions, metric SQL, and a documenter-reviewer agent loop that checks generated documentation before it ships. It also shows how simpler models and consumption tables reduced maintenance and BigQuery spend; the focus is the data and context layer rather than the analytics-agent runtime.

[Back to the directory](README.md)

## Careem

**[Building an AI-First Analytics Organization](https://engineering.careem.com/tech/posts/building-an-ai-first-analytics-organization)** · Careem · December 2026 · `Internal deployment`

By Mohamad Charafeddine.

`Slack` · `SQL` · `Cube`

Careem launched Sage in Slack on certified data marts across seven business domains. As each domain’s metrics passed validation, the team began routing questions through Cube in place of separate agents writing SQL. In the Quik pilot, Careem reports identical answers at 51% lower compute cost. The team tests paraphrases of more than 400 questions and lets analysts approve resolved Slack threads as examples for future answers.

[Back to the directory](README.md)

## Cloudflare

**[How we built Cloudflare's data platform and an AI agent on top of it](https://blog.cloudflare.com/our-unified-data-platform/)** · Cloudflare · May 2026 · `Internal deployment`

By Brian Brunner ([@brianbrunner](https://github.com/brianbrunner)), Dmitry Alexeenko ([@dalexeenko](https://github.com/dalexeenko)), and Matt Moen.

`Apache Trino` · `R2` · `Apache Iceberg` · `DataHub` · `Workers AI` · `MCP`

Cloudflare built Town Lake as a governed SQL layer over operational databases and object storage, then put its Skipper analytics agent on top. The post explains five layers of context, from schemas and query history to curated data models and runtime inspection; permission checks that run as the requesting user; and a Code Mode MCP design that replaces many individual tool calls with sandboxed JavaScript. It also reports production usage and lessons from simplifying prescriptive prompts and overlapping tools.

[Back to the directory](README.md)

## ConstructConnect

**[How ConstructConnect Built a Governed Semantic Layer for Self-Service Analytics with Claude](https://www.constructconnect.com/company/culture/technology-blog/how-constructconnect-built-a-governed-semantic-layer-for-self-service-analytics-with-claude)** · ConstructConnect · September 2026 · `Internal deployment`

By Julia Salinas, for the ConstructConnect analytics engineering team.

`Power BI` · `dbt` · `BigQuery` · `Claude` · `Glean`

The same business concept meant different things in finance's Power BI models and in the dbt and BigQuery usage metrics. The team ruled out the dbt Semantic Layer because Power BI would have needed DirectQuery and the layer cannot see Power BI measures. Instead a repository, semantic-one, holds 166 metric definitions written for Claude (a plain-language definition, grain, valid dimensions, and generic SQL), each with where it originated, where Claude should query it, and an endorsement level; a `// SEM_ID` tag in each DAX measure lets a sync script propagate changes in both directions once Power BI was moved to text-based PBIP files. Claude looks a metric up before writing SQL, queries a materialized BigQuery table, and may only change the grouping to a dimension the definition lists. Especially useful for keeping context current: every question with no matching metric is logged to a gap table that decides what gets defined next, and an agent checks each generated dbt merge request against Power BI before a person reviews it.

[Back to the directory](README.md)

## Customer.io

**[How we built Smarty, an agentic data analytics platform](https://customer.io/learn/how-we-work/agentic-data-analytics-smarty)** · Customer.io · November 2026 · `Internal deployment`

By Michael Galtress.

`Snowflake` · `dbt` · `Slack` · `OpenClaw` · `Claude`

Customer.io’s data team tried Sigma’s Ask Data and Hex Threads first, found the answers thin, and prototyped Smarty as a Slack agent in a week on OpenClaw; it now runs on their own Talon harness with Opus. The central decision is a hard line: Smarty answers only from governed Snowflake semantic views (14, up from 6 in April) plus per-domain Markdown guides, never writes its own SQL, and labels a proxy when a question isn’t covered, so each gap becomes data-team work. Useful for that trade-off against a tiered fallback to raw SQL, for the “Observatory” that scores answer confidence and groups recurring gaps for review, and for the rule that a person approves every change to the guides. Close to 2,000 questions since February.

[Back to the directory](README.md)

## DoorDash

**[Inside Vera, DoorDash’s Data Agent](https://careersatdoordash.com/blog/inside-vera-doordashs-data-agent/)** · DoorDash · September 16, 2026 · `Internal deployment`

By Ian Baldwin, Jacopo Himberg, and Akshat Khandelwal.

`GPT-5.5` · `SQL`

DoorDash built Vera as an internal conversational data agent with a retrieval layer over modeled tables and institutional knowledge. The post explains how the harness blocks unverified sources, tracks provenance, and gates new knowledge and source changes on evaluations and domain-owner approval. Especially useful for the evaluation workflow: mining Slack threads and Jira tickets into proposals for experts to review, calibrating LLM judges, and keeping time-sensitive questions current.

[Back to the directory](README.md)

## Faire

**[We moved analytics into an IDE — and haven't looked back](https://craft.faire.com/we-moved-analytics-into-an-ide-and-havent-looked-back-f6e0c249cc42)** · Faire · November 2025 · `Internal deployment`

By Alexandra (Alexa) Cerf.

`Cursor` · `Snowflake` · `Mode` · `MCP`

Faire moved analytics work into Cursor and added reusable commands for querying, checking, and documenting results. The post also gets into what it took to get people using it: working through authentication issues, MCP errors, and Git problems, and changing everyday habits.

[Back to the directory](README.md)

## GitHub

**[How we built an internal data analytics agent](https://github.blog/ai-and-ml/github-copilot/how-we-built-an-internal-data-analytics-agent/)** · GitHub · June 2026 · `Internal deployment`

By Matteo Vasirani ([@mvasirani](https://github.com/mvasirani)) and Cynthia Joseph ([@CynthiaJoseph](https://github.com/CynthiaJoseph)).

`GitHub Copilot` · `Kusto` · `Trino` · `MCP`

GitHub’s Qubot answers data questions in Slack and developer tools. The interesting part is how teams maintain what it knows: product, data, and business teams own different layers of the context, and changes go through pull requests with evaluations before they ship.

**[What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)** · GitHub · December 2026 · `Internal deployment`

By Tobias Tschuemperlin ([@ttschuemp](https://github.com/ttschuemp)).

`GitHub Copilot` · `KQL` · `SQL`

The follow-up on how Qubot improves between questions. Every night, a job filters query history down to reusable human-written queries, removes near-duplicates, ranks them by how many people ran them and on how many days, and describes each one by the question it answers. With that library enabled, accuracy on hard questions rose by about 20 percentage points in GitHub's offline evaluations. Every week, a second automation reads the agent's session logs for recurring failures and opens one pull request to fix the skills, instructions, or catalog, including problems users never saw because the agent had worked around them.

[Back to the directory](README.md)

## Gorgias

**[How We Built a Company-Wide Internal AI Platform](https://medium.com/gorgias-engineering/how-we-built-a-company-wide-internal-ai-platform-b57947cad08b)** · Gorgias · July 2026 · `Internal deployment`

By Adam Treen.

`dbt` · `Markdown` · `Git` · `MCP` · `Slack`

Cortex grew from a Slack analytics agent into a shared workspace for skills, automations, apps, and company context. Gorgias explains how these pieces share one runtime and how changes made through the UI become Git changes people can review.

**[Building a context layer from the ground up](https://medium.com/gorgias-engineering/building-a-context-layer-from-the-ground-up-d6f72713915a)** · Gorgias · March 2026 · `Internal deployment`

By Yochan Khoi.

`dbt` · `BigQuery` · `Python` · `Airbyte`

Gorgias organizes context into table descriptions, business topics, and step-by-step instructions for more involved questions. The agent loads what it needs as it goes. Includes SQL and YAML examples showing how to document which table to use, how to query it, and what to check in the answer.

**[Creating a culture of Agent Debugging](https://medium.com/gorgias-engineering/creating-a-culture-of-agent-debugging-97ba4a50e956)** · Gorgias · May 2026 · `Internal deployment`

By Antoine Balliet ([@aballiet](https://github.com/aballiet)).

`LangGraph` · `LangSmith` · `Slack` · `BigQuery`

Gorgias makes agent traces easier to inspect and routes requests for help to the people who own the relevant context. The team debugs answers in Slack, and a weekly job turns problems reported by the agent into proposed code or context changes.

**[Cortex Labs: Benchmarking an Internal AI Agent Beyond Vibes](https://medium.com/gorgias-engineering/cortex-labs-benchmarking-an-internal-ai-agent-beyond-vibes-ec9404ce7f8b)** · Gorgias · July 2026 · `Internal deployment`

By Arthur Edmond ([@Shumatsurontek](https://github.com/Shumatsurontek)).

`LangSmith` · `Fireworks AI` · `Kimi K2.7 Code` · `Claude Sonnet` · `GitHub Actions`

Gorgias turns production conversations into evaluation tasks with human-reviewed rubrics, then compares quality, latency, and cost on its actual agent stack. The experiments separate the model doing retrieval from the model doing the analysis. The article also distinguishes its opt-in PR evaluations from a hard merge gate still being built.

**[How do you handle skill retrieval at scale ? From a small company catalog to more than 300 skills in a month.](https://medium.com/gorgias-engineering/how-do-you-handle-skill-retrieval-at-scale-7a6c524bd77e)** · Gorgias · August 2026 · `Internal deployment`

By Arthur Edmond ([@Shumatsurontek](https://github.com/Shumatsurontek)).

`BM25` · `Markdown`

Gorgias compared an LLM ranker, fine-tuned ColBERT, and BM25 for finding the right skill. BM25 was close enough on their tests to win on maintenance cost. Each skill now has three example requests that test whether its description makes it findable before it ships.

**[Créer la couche de contexte pour l'agent AI Analytics de Gorgias](https://www.youtube.com/watch?v=n61cDUuWDrQ)** · DataGen · July 2026 · `Internal deployment` · Video, in French

Robin Conquet (DataGen) interviews Yochan Khoi, context engineer at Gorgias.

`LangChain` · `BigQuery` · `Markdown` · `MCP`

A 22-minute interview on the context layer behind the agent, which the team rebuilt as a custom LangChain harness in January 2026 and which answers about 1,000 questions a day. It covers three decisions the written posts don’t: no offline evaluation gate, because 200 to 300 questions cannot represent an agent that spans finance, marketing, and product, so the team relies on a daily agent that turns frustrated conversations into context pull requests, a dev environment for context edits, and fixes within 20 minutes of a Slack report; example SQL queries instead of a semantic layer, after MetricFlow and Cube hid how metrics were computed behind a CLI; and a custom build after testing Omni’s and Hex’s agents, to control how context is structured and retrieved. Also covers opening edits to the whole company through an MCP that drafts pull requests and a UI backed by CI checks for format and overlap, and the unsolved problem of one shared permission set for all users.

[Back to the directory](README.md)

## Grab

**[How AI is transforming analytics at Grab](https://engineering.grab.com/how-ai-is-transforming-analytics)** · Grab · August 2026 · `Internal deployment`

By Maanas Prabhakar, with the Spartan, BriX, ContextIQ, Funnelytics, and Monte teams credited as contributors.

`Slack` · `MCP`

Grab frames its analytics work as a ladder of autonomy, from AI-assisted to end-to-end, and describes what runs at each level. Spartan routes Slack questions either to a diagnostic path over certified metrics or to an experiment skill that summarizes a precomputed scorecard, drawing on 50+ skills and 120+ analysis frameworks. Especially useful on keeping context current: ContextIQ treats context as having a lifecycle, a skill updates context documents from instrumentation specs, and one analyst session ended with the agent opening a merge request that added a certified-context reference and a golden-dataset test. Also covers scheduled root-cause commentaries whose edits sync back, and BriX, a portal where data engineers configure team-specific agents once. Reports measured shifts: mechanical tickets fell from 44% to 30% of those closed, and the share of channel requests answered with no analyst rose to 67% for metric questions and 81% for SQL requests.

[Back to the directory](README.md)

## incident.io

**[Institutional knowledge doesn't scale: Building an agentic data analyst](https://incident.io/blog/agentic-data-analyst-pt-i)** · incident.io · August 2026 · `Internal deployment`

By Navo Das.

`Claude Code` · `Cowork` · `BigQuery` · `dbt` · `Go`

incident.io packages its data brain as a plugin with a query skill, domain themes, vetted SQL examples, and per-model schema files. A Go CLI compiles that guidance from versioned sources, the semantic layer, dbt manifest, and BigQuery schema. The useful details are how the team logs exactly which guidance version the agent consulted and audits the assembled corpus for excessive context, missing examples, overlapping triggers, and staleness. The query tool also dry-runs SQL, restricts statement and table access, and rejects expensive scans.

[Back to the directory](README.md)

## LinkedIn

**[Practical text-to-SQL for data analytics](https://www.linkedin.com/blog/engineering/ai/practical-text-to-sql-for-data-analytics)** · LinkedIn · December 2024 · `Internal deployment`

By Albert Chen, Manas Bundele, Gaurav Ahlawat, Patrick Stetz, Zhitao W., Qiang Fei, Don Jung, Audrey Chu, Bharadwaj Jayaraman, Ayushi Panth, Yatin Arora, Sourav Jain, Renjith Varma, Alex Ilin, Iuliia Melnychuk, Chelsea C., Joyan Sil, and Xiaofeng Wang.

`LangChain` · `LangGraph` · `DataHub` · `DARWIN`

LinkedIn’s SQL Bot uses dataset descriptions, query history, and a knowledge graph to choose tables and write queries. The team explains how it removes deprecated datasets, repairs SQL, and tests questions with more than one valid answer. Also worth reading for the decision to put the bot inside the existing query editor.

[Back to the directory](README.md)

## Meta

**[Inside Meta’s Home Grown AI Analytics Agent](https://medium.com/@AnalyticsAtMeta/inside-metas-home-grown-ai-analytics-agent-4ea6779acfb3)** · Meta · March 2026 · `Internal deployment`

Published by Analytics at Meta.

`SQL` · `Python`

Meta’s Analytics Agent starts from each person’s recent query history, then retrieves table descriptions, example queries, column documentation, code, semantic models, and other business context as it works. The article explains its iterative query loop and the Cookbooks, Recipes, and Ingredients system teams use to package domain instructions, reference experts, validation rules, semantic models, documentation, and learned corrections. It also covers rollout from a weekend prototype to company-wide use, with the SQL behind every answer visible for review.

**[Scaling AI-Native Analytics Patterns at Meta](https://medium.com/@AnalyticsAtMeta/scaling-ai-native-analytics-patterns-at-meta-b29162cb46bf)** · Meta · October 2026 · `Internal deployment`

By Benjamin Wan Rothschild.

`Python` · `YAML` · `SQL`

Meta found that seven measurement patterns, such as metrics, retention, funnels, and growth accounting, covered most product analytics, so it turned them into parameterized libraries that generate the SQL and pipelines from typed declarations; more than 9,000 production pipelines run on them. Every output ships with a YAML data model, and agents query it through a deterministic query generator called as a command-line tool, which also picks the best source table, rather than writing SQL themselves. Analysis recipes encode how a senior analyst investigates a metric movement. Candid that standardizing pays off only when reuse outweighs the maintenance, and that exploratory work should stay unconstrained.

[Back to the directory](README.md)

## Notion

**[How we built a personal data scientist for every Notion employee](https://www.notion.com/blog/how-we-built-a-personal-data-scientist-for-every-notion-employee)** · Notion · October 2026 · `Internal deployment`

By David Thomas.

`Snowflake` · `MCP` · `Notion` · `Slack`

Notion’s Data Scout answers questions from governed Snowflake data, with each user signed in under their own Snowflake identity, and reads business context from Notion. Context is a Notion database used as an index of skills, metric definitions, table schemas, and FAQs; the agent routes through it and reads only the pages it needs, keeping the calculation apart from the business interpretation. Especially useful on maintenance: each night a review agent scans conversations, queries, Slack, Notion, and GitHub for missing, stale, or conflicting context, and a triage agent applies small fixes and sends the rest to owners. Every query carries a metadata tag naming the metric, definition, and context pages it used. Reports weekly requests to the data team down about 80% within two months, with about half of employees using it. Data Scout runs on Notion’s own agent product, and the post closes with an early-access offer for customers.

[Back to the directory](README.md)

## OpenAI

**[Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/)** · OpenAI · January 2026 · `Internal deployment`

By Bonnie Xu ([@xubonnie](https://github.com/xubonnie)), Aravind Suresh, and Emma Tang.

`GPT-5.2` · `Codex` · `MCP` · `OpenAI Evals API`

OpenAI explains how its agent learns about the data before anyone asks a question, then looks up more context as it works. The team uses Codex to extract context from code, carries the user’s permissions through to data access, and tests answers against query results.

**[Inside OpenAI: How our data team uses AI to move faster](https://www.linkedin.com/pulse/inside-openai-how-our-data-team-uses-ai-move-faster-vijaye-raji-a0vcc/)** · OpenAI · September 2026 · `Internal deployment`

By Vijaye Raji ([@vijaye-statsig](https://github.com/vijaye-statsig)), on LinkedIn.

`ChatGPT Work` · `Codex` · `Slack`

An adoption account published alongside OpenAI's Data agent launch, written by its CTO of Applications. It describes how a lean data team supports the company: corrections to a definition or filter are saved for future questions, Slack agents take the first pass on questions with a data scientist stepping in, an onboarding skill sets up new hires with the team's plugin and skills, and dashboards are now HTML web apps built in the same conversation as the analysis. Lighter on architecture than the January post, and it closes on the public Data plugin.

[Back to the directory](README.md)

## Pinterest

**[Building an internal data science agent at Pinterest](https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4)** · Pinterest · December 2026 · `Internal deployment`

By Rahul Chaudhary.

`Presto` · `Trino` · `Spark SQL` · `Python` · `Slack` · `MCP`

Dash shows employees the SQL and intermediate results at each step of an analysis. A persistent Python session lets them ask for a different breakdown without starting over. After seeing the agent repeatedly retry failed queries, the team required it to change strategy. A schema error, for example, now triggers a schema lookup before the next attempt.

**[How Pinterest Improved Analytics Agent Compliance with Loop Engineering](https://medium.com/pinterest-engineering/how-pinterest-improved-analytics-agent-compliance-with-loop-engineering-d3c52d0abaa2)** · Pinterest · November 2026 · `Internal deployment`

By Skyler Zheng, Chris Moradi, Lu Liu, Aman Gairola, and Michael Chau.

`Claude` · `SQL`

Pinterest tests each rule on two sets of conversations. In one, the agent should follow the rule. In the other, it should skip the step. One change fixed a missed dashboard search but triggered two unnecessary searches that only the second set caught. These tests measure whether the agent followed the right steps. The team did not measure the effect on answer quality.

[Back to the directory](README.md)

## Pulumi

**[How We Built Platybot: An AI-Powered Analytics Assistant](https://www.pulumi.com/blog/how-we-built-platybot-an-ai-powered-analytics-assistant)** · Pulumi · February 2026 · `Internal deployment`

By Pablo Seibelt and Lucas Crespo.

`Cube` · `Snowflake` · `Slack` · `MCP` · `Metabase`

Pulumi’s two-person data team built a Cube semantic layer before any AI code: seven domains with explicit joins and filters, such as end-of-period snapshots for ARR and exclusion of internal accounts. Platybot then builds Cube queries rather than SQL, falling back to read-only SQL only for gaps, and is available as a web app, a Slack bot, and an MCP server. Useful for the reasoning behind that order (“the AI was the easy part”) and for trust: each answer links to a report showing the reasoning, queries, and a Metabase link. Reports more than 1,700 questions from 83 employees between September 2025 and February 2026.

[Back to the directory](README.md)

## Qonto

**[From Confidently Wrong to Trustworthy: Qonto’s Journey to Agentic Analytics](https://medium.com/qonto-way/from-confidently-wrong-to-trustworthy-qontos-journey-to-agentic-analytics-16f3f7b1f7ff)** · Qonto · October 2026 · `Internal deployment`

By Zainab Manasawala.

`Snowflake` · `Claude` · `Markdown` · `Omni`

Qonto describes four attempts over two years: a text-to-SQL bot, Claude with direct access to the Snowflake warehouse, Claude agents reading a markdown file of governed metrics, join paths and entities, and finally a rebuilt dimensional model with Omni as the context layer. The post walks one question, active customers in Germany last quarter, through the three ways it went wrong on raw tables and how a governed metric resolves it. It also covers the cost of remodeling in paired waves of analytics engineers and domain owners, why metric definitions needed business context to work, and why data literacy had to come before AI literacy.

[Back to the directory](README.md)

## Ramp

**[Meet Ramp Research: Our Agentic Data Analyst](https://engineering.ramp.com/post/meet-ramp-research)** · Ramp · September 2025 · `Internal deployment`

By Faiz Hilaly, Cesar Duran, and Jay Sobel ([@jaysobel](https://github.com/jaysobel)).

`dbt` · `Snowflake` · `Looker` · `Slack` · `Python`

Ramp combines warehouse metadata with docs written by domain owners, then gives its Slack agent tools to explore the data. The team explains why reviewing every answer did not scale and how it moved to tests of both answers and intermediate steps, including tool calls and table choices.

**[Building an Analyst Agent with dbt](https://jaysobel.substack.com/p/building-an-analyst-agents-with-dbt)** · Jay Sobel / Ramp · October 2025 · `Internal deployment`

By Jay Sobel ([@jaysobel](https://github.com/jaysobel)).

`dbt` · `Snowflake` · `Claude`

Jay Sobel shows how to put table metadata, business definitions, and domain docs into dbt models that an agent can query. A practical starting point if your team already uses dbt and Snowflake, with SQL and Jinja examples for building the context tables.

**[The Shape and Feel of the Post-AI Data Stack](https://www.iandmacomber.com/blog/post-ai-data-stack)** · Ian Macomber / Ramp · August 2026 · `Internal deployment`

By Ian Macomber ([@ianmacomber](https://github.com/ianmacomber)).

`Snowflake` · `React`

Ian Macomber describes how Ramp builds dashboards for people and agents to read, and tests whether different interfaces and models produce consistent answers. The later sections cover inspecting traces and turning Gong calls into reusable structured data. A broader essay with concrete updates on how Ramp’s internal system works.

[Back to the directory](README.md)

## Red Hat

**[We built an enterprise data agent—and you can too](https://www.redhat.com/en/blog/we-built-enterprise-data-agent-and-you-can-too)** · Red Hat · August 2026 · `Internal deployment`

By Reid Bryant, William Henry ([@ipbabble](https://github.com/ipbabble)), and Nathan Chandirasegarane.

`OpenShift` · `MCP`

Dataverse Agent answers questions over Red Hat's data products using guidance written by each product's owner: routing guidance maps a term like ACV to a data product, then product documentation drives a logged pipeline that identifies data products, shortlists tables, generates SQL, and runs it. The agent signs in through existing SSO and inherits the user's data permissions. Especially useful on maintenance: owner-written guidance did not scale to hundreds of data products, so the team now drafts it from analysts' past SQL (filters, joins, aggregations) for owners to review. Reports 40 data products, about 1,000 users, and about 70 daily active users. The agent, MCP server, and UI templates are open source: [template-agent](https://github.com/redhat-data-and-ai/template-agent), [template-mcp-server](https://github.com/redhat-data-and-ai/template-mcp-server), [template-ui](https://github.com/redhat-data-and-ai/template-ui).

[Back to the directory](README.md)

## Replit

**[AI adoption starts with truth](https://replit.com/blog/ai-adoption)** · Replit · August 2026 · `Internal deployment`

By Jon Eide and Aadil Hussaini.

`Git`

Replit saves failed analyses, their fixes, and the reasons behind them in a shared Git repository. People review the changes so other agents can use what the team learned. A useful account of how to stop correcting the same mistake in separate conversations.

[Back to the directory](README.md)

## Robinhood

**[Hive Mind: Our Approach to Self-Service Analytics](https://robinhood.com/us/en/careers/tech-blog/hive-mind-our-approach-to-self-service-analytics/)** · Robinhood · October 2026 · `Internal deployment`

By Brandon Sovran ([@bsovs](https://github.com/bsovs)).

`Apache Superset` · `DataHub` · `Trino`

Hive Mind starts with the dashboard the employee has open in Superset. For questions that go beyond it, the agent consults DataHub and runs read-only SQL on a dedicated Trino cluster. When Robinhood withheld table documentation on the same set of questions, the agent’s accuracy in choosing tables fell from 100% to 51%. Requiring a second agent to review every answer consumed about 34% more tokens without a statistically significant gain in accuracy.

[Back to the directory](README.md)

## Sourcegraph

**[Building DataBot: Our always-on data assistant](https://sourcegraph.com/blog/building-databot-our-always-on-data-assistant)** · Sourcegraph · February 2026 · `Internal deployment`

By Aditya Kalia.

`Gemini 2.5 Flash` · `BigQuery` · `Google Cloud Functions` · `Slack` · `Sourcegraph Deep Search`

DataBot answers questions in Slack using a few tools to look up schemas, run SQL, and search the code that produces the data. Sourcegraph shows how the team checks the SQL behind answers and updates the instructions when something goes wrong.

[Back to the directory](README.md)

## Spotify

**[Encoding Your Domain Expert: The Context Layer Behind Spotify's Data Assistant](https://engineering.atspotify.com/2026/6/encoding-your-domain-expert-the-context-layer-behind-spotifys-data-assistant)** · Spotify · June 2026 · `Internal deployment`

By Pavlina Mitsou ([@Pavlmits](https://github.com/Pavlmits)) and Jonathan Warburton.

`Slack` · `MCP` · `SQL`

Spotify’s data assistant, Vedder, answers questions in Slack, over MCP, and in a web UI from domain “clusters,” each owned by a named team of data scientists and analytics engineers. A cluster combines profiled datasets (cardinality, common values, partitions), vetted question-and-SQL pairs used as few-shot examples, and docs on terminology and columns to avoid. Especially useful on curation: when the team generated pairs from warehouse query history, curators accepted only 12.5% of them, which is why every example goes through an expert. Each cluster carries a health score built from signals such as pairs broken by schema changes, coverage of real questions, and SQL reproducibility, and owners see every conversation, query, and piece of feedback. Reports more than 2,100 users, 13,000 conversations, and 177 clusters since August 2025.

[Back to the directory](README.md)

## Uber

**[QueryGPT – Natural Language to SQL Using Generative AI](https://www.uber.com/gb/en/blog/query-gpt/)** · Uber · September 2024 · `Internal deployment`

By Abhi Khune, Callie Busch, Jeffrey Johnson, and Pradeep Chakka.

`GPT-4 Turbo`

Uber walks through the move from a small RAG prototype to separate agents for identifying the business domain, selecting tables, and trimming large schemas. Users can correct the table selection before SQL is written. The evaluation section shows how to test those steps separately and track recurring errors.

[Back to the directory](README.md)

## Vercel

**[We removed 80% of our agent's tools](https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools)** · Vercel · December 2025 · `Internal deployment`

By Andrew Qu ([@quuu](https://github.com/quuu)).

`Claude Opus 4.5` · `AI SDK` · `Vercel Sandbox` · `Cube`

Vercel replaced most of its SQL agent’s specialized tools with bash access to Cube files, keeping a tool for running SQL. The files already documented measures and joins, which made the simpler setup work. Includes code and a before/after comparison on five queries.

[Back to the directory](README.md)

## Webflow

**[Building an AI-native data & insights operating system at Webflow](https://webflow.com/blog/building-an-ai-native-data-and-insights-operating-system)** · Webflow · September 2026 · `Internal deployment`

By Ashwini Chaube.

`Snowflake` · `dbt` · `Cursor` · `Slack`

Webflow's data team rebuilt its warehouse on dimensional models with seven standardized entities, then layered Snowflake semantic views, recurring query patterns, and skills on top so agents answer from approved definitions. Especially useful on governance that does not rely on the prompt: a control plane routes each question to certified semantic views and applies access controls, an evaluation framework gates which agent and skill versions ship, and a "Governor" reviews every production run and returns certify or warn, with answers labeled CONFIRMED or INFERRED. On the team's internal evaluation set, governed context and these controls raised accuracy from 46.2% to 96.2% and cut tool calls 3.7x. Also covers the team's own agents for dbt authoring and pull request review.

[Back to the directory](README.md)

## Cassis

**[The technical architecture of an analytics agent](https://blog.getcassis.com/analytics-agent-architecture/)** · Cassis · December 2026

By Matthieu Blandineau ([@matbcassis](https://github.com/matbcassis)).

`SQL` · `MCP`

A sales manager asks for net sales in France while one region’s figures are missing. The walkthrough follows the same request through a saved report, a metric API, and SQL written by the agent. The API preserves the calculation but loses the report’s warning. A [three-step refresh test](https://blog.getcassis.com/analytics-agent-architecture/#testing-the-connection-before-and-after-a-report-refresh) checks what the manager sees after the missing file arrives but before the figures update.

**[How analytics agents work](https://blog.getcassis.com/how-analytics-agents-work/)** · Cassis · December 2026

By Matthieu Blandineau ([@matbcassis](https://github.com/matbcassis)).

`SQL`

Starting with a question from Qonto about active customers in Germany, we use [four fictional accounts](https://blog.getcassis.com/how-analytics-agents-work/#checking-which-customers-the-agent-counted) to test which customers qualify. Counting the customer who shopped in Germany instead of the one assigned to the German portfolio gives the right total. The walkthrough shows how to check the individual records and repeat the test when the definition changes.

**[LLM analytics benchmark: the best model for your analytics agent](https://blog.getcassis.com/new-llms-is-your-app-keeping-up/)** · Cassis · October 2026 · `Benchmark`

By Matthieu Geoffray ([@R0ntheo](https://github.com/R0ntheo)).

`Cassis` · `SQL` · `Spider 2.0`

We compared eight models using two ways to find business rules in the same context. One follows a tree of business domains and the other searches the files with grep. For 30 Formula 1 cases, we ran the generated SQL and checked the results. For 60 business cases, we had the schema and definitions but no underlying data, so a model judged whether the SQL matched the reference query in meaning.

**[Analytics agents at dbt Summit 2026: emerging foundations, no settled playbook](https://www.linkedin.com/pulse/analytics-agents-dbt-summit-2026-emerging-foundations-blandineau-gyfbe/)** · Matthieu Blandineau / Cassis · September 2026 · `Conference recap`

By Matthieu Blandineau ([@matbcassis](https://github.com/matbcassis)).

A recap of the 40 dbt Summit 2026 sessions on analytics agents and context, sorted by how settled each practice is. Teams are converging on agents that only read governed, tested models, semantic layers that carry business context, and maintained evaluation sets. How they split and publish context, capture meaning when a system is designed, and use agents to prepare model changes for review still differs from team to team. Useful for the numbers teams shared, such as Data Culture’s accuracy as each layer of context was added and Kilo Code’s comparison of retrieval against a structured knowledge base, and for three questions the talks left open: tracing which context an agent used, the review work as usage grows, and approving changes that span domains.

**[Your data context should be debuggable](https://blog.getcassis.com/your-data-context-should-be-debuggable/)** · Cassis · September 2026 · `Vendor implementation`

By Aloÿs Augustin ([@AloysAugustin](https://github.com/AloysAugustin)).

`Cassis` · `Markdown` · `YAML` · `Git`

Why we organize context as a tree of business domains that the agent explores from the root, instead of searching it by similarity or keyword. When the agent misses a rule, you follow its path to the first wrong turn and fix that domain’s description. Covers where each rule should live so it isn’t duplicated, how cross-domain joins pull in their parent context, the domain size we recommend, and how the setup works with or without a semantic layer. On larger deployments, the switch cut context tokens loaded per question by 50% to 80%.

**[How to assemble context for analytics agents from your existing assets](https://blog.getcassis.com/assemble-context-for-analytics-agents/)** · Cassis · August 2026 · `Vendor implementation`

By Matthieu Blandineau ([@matbcassis](https://github.com/matbcassis)).

`dbt` · `SQL` · `YAML` · `Markdown` · `Claude`

How we assemble a first version of context from schemas, dbt, dashboards, query logs, and documentation. The GitLab walkthrough shows what scripts can recover, where an LLM can draft from evidence, and which gaps need a person’s answer. Includes the [open-source context bootstrap kit](https://github.com/GetCassis/ontology-bootstrap).

**[Context engineering for analytics agents: lessons from six months of building and rebuilding](https://blog.getcassis.com/context-engineering-for-analytics-agents/)** · Cassis · June 2026 · `Vendor implementation`

By Aloÿs Augustin ([@AloysAugustin](https://github.com/AloysAugustin)) and Matthieu Blandineau ([@matbcassis](https://github.com/matbcassis)).

`Cassis` · `Markdown` · `Git`

How we organize tables, metrics, and business rules so an agent can find the context it needs. We explain why we removed a layer that duplicated the schema, how we trace wrong answers back to missing or misplaced context, and where keeping one editable copy of each fact is still work in progress.

[Back to the directory](README.md)

## Cube

**[Building an Agentic Analytics Harness](https://cube.dev/blog/building-an-agentic-analytics-harness)** · Cube · September 2026 · `Vendor implementation`

By Artyom Keydunov ([@keydunov](https://github.com/keydunov)).

`Cube` · `Semantic SQL` · `MCP`

Cube walks through the tools behind its analytics agent, from querying data to building dashboards and changing models. Useful details include errors that tell the agent how to retry, results that say when rows have been cut off, and searches that respect the user’s permissions.

[Back to the directory](README.md)

## Omni

**[Benchmarking Omni's agentic analytics harness](https://omni.co/blog/benchmarking-omnis-agentic-analytics-harness)** · Omni · July 2026 · `Vendor implementation`

By Colin Zima.

`Omni` · `Claude`

Omni tests its agent on 100 analytics questions and tracks accuracy, response time, and cost as it changes the context and SQL validation. Useful for planning your own experiments: the results come from Omni’s chosen questions and tuned semantic models.

[Back to the directory](README.md)

## Harvey

**[How We Built Command Center’s Analytics Agent](https://www.harvey.ai/blog/how-we-built-command-center-analytics-agent)** · Harvey · December 2026 · `Vendor implementation`

By Kael Greco and Xiangzhou Xia.

`DuckDB` · `Parquet` · `Turbopuffer`

Harvey exports usage data every few hours into separate Parquet files for each workspace. The agent runs DuckDB in a sandbox with read-only access to the authorized files and no network access. This keeps queries off production and removes the risk of the model forgetting a workspace filter. The team explains why admins could tolerate a few hours of delay and how batching queries helped cut median response time from five minutes to one.

[Back to the directory](README.md)

## Lyft

**[From Day 1 to Production: Building Lyft’s Analytics & Rides Intelligence Assistant as Onboarding Project](https://eng.lyft.com/from-day-1-to-production-building-lyfts-analytics-rides-intelligence-assistant-as-onboarding-5c5643c192d9)** · Lyft · July 2026 · `Internal deployment` · `Production engineering`

By Sagar Baronia.

`Next.js` · `Node.js` · `Envoy` · `Server-Sent Events` · `XState` · `Grafana`

Lyft’s LangGraph orchestration, SQL generation, and semantic layer already existed; this account covers turning its Streamlit interface into a production internal application. It is useful for authentication, service routing, streaming chat state, deployment, and observability, rather than for the agent’s analytical architecture or evaluation.

[Back to the directory](README.md)

## Tencent

**[Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData](https://arxiv.org/html/2612.21432v1)** · Tencent WeData · December 2026 · Preprint

By Yuxiang Wang, Haonan Wang, Haozhe Feng, Danqing Huang, Chen Hou, Huawei Zheng, Sen Yang, Yuhui Zhang, Xuan Yi, Chao Hu, Xinxun Zhang, Xiaokai Zhou, Haowei Han, Xintong Hu, Peng Chen, Jie Jiang, Bin Cui, Xiao Yan, and Jiawei Jiang.

`Subtext` · `LangData` · `SQL`

Subtext uses analysts’ queries to describe tables and columns, samples values to learn which filters make sense, and traces calculations through production SQL. When the evidence changes, it rebuilds the affected records. The authors reran 103 requests involving tables where that evidence had changed. With the rest of the system held fixed, [execution accuracy rose from 46.60% to 58.25% on those requests](https://arxiv.org/html/2612.21432v1#S5.T6).

[Back to the directory](README.md)

## ClickHouse

**[The Agentic Analytics Benchmark: Measuring model accuracy and efficiency in analytical agents](https://clickhouse.com/blog/agentic-analytics-benchmark-data-agent-mnist)** · ClickHouse · September 2026 · `Benchmark`

By Eduardo Vellasques ([@evellasques](https://github.com/evellasques)) and Al Brown ([@sdairs](https://github.com/sdairs)).

`Python` · `chDB` · `ClickHouse`

ClickHouse turns 201 questions from its internal DWAINE agent into a replayable benchmark over a synthetic reconstruction of its warehouse. The post covers question curation, ground truth established through agreement across model providers, a jury that excludes the candidate’s own model family, contamination probes, and measurements of correctness, cost, latency, and turn budgets. It also states the weaknesses of model-generated ground truth. The [open-source harness](https://github.com/ClickHouse/data-agent-mnist) includes two worked warehouses and can be adapted to another team’s questions and schema.

[Back to the directory](README.md)

## Benchouse

**[The Analytics Agent Benchmark](https://benchouse.ai/benchmark)** · Benchouse · Season 2026-S2 · `Benchmark` · Checked September 2026

Published by Benchouse.

A leaderboard comparing analytics agents on accuracy, completeness, restraint, and cost per question, with filters for descriptive, diagnostic, and prescriptive questions. Each entry identifies the model, where disclosed, and its context setup. Useful for comparing the configurations tested in a given season; follow the live page for current results.

[Back to the directory](README.md)

## Checkr

**[How Checkr cut an hours-long metrics investigation to minutes by engineering AI context on dbt and Omni](https://www.getdbt.com/blog/checkr-ai-context-metrics-investigation)** · dbt Labs · October 2026 · `Talk write-up`

By Daniel Poppy (dbt Labs), from a dbt Summit 2026 talk by Sarah Fischbach, staff analytics engineer at Checkr, with Chris Merrick, co-founder and CTO of Omni.

`dbt` · `Snowflake` · `Omni` · `Claude` · `MCP`

Connected directly to Checkr’s Snowflake and dbt project of more than 6,000 models over MCP, an agent returned a different wrong answer each time the same question was asked; it could not tell what First Reply Time, a queue, or a 90% threshold meant from field names alone. The talk splits AI readiness into the warehouse, the semantic layer, and AI context (synonyms, sample values, field descriptions, behavioral guidance, and sample queries in Omni), and fills that context from existing Confluence pages, meeting transcripts, PRDs, and Slack threads rather than new documentation. Especially useful for the maintenance loop: golden evals run against Omni, a Claude agent clusters the failures, a second skill drafts a fix from a vector store of company knowledge, and a third re-runs the evals before a merge request goes to a subject-matter expert. An audience caution is worth keeping: adding context broadly without a failure to fix made answers slower and roughly doubled token costs.

[Back to the directory](README.md)

## KOHO

**[How KOHO built a Claude-powered self-serve analytics tool on years of dbt governance](https://www.getdbt.com/blog/claude-self-serve-analytics-dbt-governance)** · dbt Labs · October 2026 · `Talk write-up`

By Daniel Poppy (dbt Labs), from a dbt Summit 2026 talk by Célia Bru, senior director of data at KOHO, and Gabriel Gambacorta, technical product manager at KOHO.

`dbt` · `Redshift` · `Claude Code` · `Bedrock` · `MCP`

KoDa is a Claude skill (Markdown files plus pre- and post-hook MCP calls) used through Claude Code and connected to certified dbt marts on Redshift through a Redshift MCP server, with Bedrock providing the model. It is limited to analytics questions, reads only certified marts with no raw data or PII, and cannot write back. The talk credits a 2022 rebuild into roughly 1,400 tested and documented dbt models; teams without a governed mart cannot use the tool. Especially useful for evaluation: an “eval council” of about 375 real analyst questions is used offline to test changes and online, where every question is logged and an analyst on a weekly rotation reviews new or high-priority ones.

[Back to the directory](README.md)

## LangChain

**[How LangChain grew self-serve analytics questions 40x by giving its AI agent layered context](https://www.getdbt.com/blog/langchain-self-serve-analytics-ai-agent-context)** · dbt Labs · October 2026 · `Talk write-up`

By Daniel Poppy (dbt Labs), from a dbt Summit 2026 talk by Emily Hawkins, head of analytics engineering at LangChain, and Logan Cochran, analytics engineer at LangChain.

`dbt` · `BigQuery` · `Hex`

LangChain syncs dbt table and column descriptions into BigQuery and rewrote them for an agent reader, gives its Hex agent access to the dbt repository and DAG, and layers Markdown workspace guides (written in the dbt repository and imported through a GitHub Action), a semantic layer for its most important metrics, and selective endorsements of trusted models and dashboards. The team reports a 40x increase in questions asked through self-serve analytics. Especially useful on keeping context current while the business changes: the team documents context continuously rather than as a project with an end date, and argues a domain does not need airtight metric definitions before an agent is useful. Evaluations are next on their list.

[Back to the directory](README.md)

## Okta

**[What Okta learned governing context for AI agents at scale](https://www.getdbt.com/blog/okta-ai-agent-context-governance)** · dbt Labs · October 2026 · `Talk write-up`

By Daniel Poppy (dbt Labs), from a dbt Summit 2026 talk by Pooja Crahen ([@poojacrahen](https://github.com/poojacrahen)), senior manager of analytics engineering at Okta.

`dbt` · `Snowflake Cortex` · `Claude` · `MCP`

Okta’s first Cortex agents read semantic views built in Snowflake’s interface, separate from the governed dbt models that held the business logic. The talk names what broke: context split across two tools, no audit trail, and every instruction in one block, which led to problems with discovery, trust, and duplicated definitions. The team moved all agent context into dbt behind pull requests in three layers: an agent block in model and column YAML with safe uses, uses to avoid, and automatic filters; Markdown documents for company facts and domain routing; and semantic views migrated to the dbt semantic layer spec. Both Claude, over MCP, and Cortex read the same synced context. Next on their list are regression tests on verified queries whenever context changes.

[Back to the directory](README.md)

## Recruit Holdings

**[How Recruit Holdings, the company behind Indeed, taught its text-to-SQL agent to read a website's hidden context](https://www.getdbt.com/blog/recruit-holdings-text-to-sql-agent-website-context)** · dbt Labs · October 2026 · `Talk write-up`

By Daniel Poppy (dbt Labs), from a dbt Summit 2026 talk by Junya Morita, manager on the data management group at Recruit Holdings.

`dbt` · `YAML` · `Slack`

The Car Sensor team’s Slack agent, Goro, had dbt table definitions, golden queries, and a semantic layer, but misread near-identical event names such as tap reserve and tap reserve icon. Rather than build a general ontology, the team fixed specific failures by writing a “web domain context” YAML file that maps user actions to UI elements and log events. Especially useful on keeping it current under dozens of A/B tests a month: the file must be written and reviewed before a feature ships, front-end logging code is generated from it, and QA tests run against it.

[Back to the directory](README.md)

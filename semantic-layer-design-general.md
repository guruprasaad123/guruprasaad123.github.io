# Semantic layer for AI4BI: what we have, what is in progress, and how to improve it

Date: 2026-11-27. Status: design for discussion.

This document explains the semantic layer we are adding to the platform: what it is, how it fits the current flow, what is already built, what is in progress, and the improvements we propose. It uses the product spec and user stories (with Jira keys JKQV-n) and the book *Pro DAX and Data Modeling in Power BI* (Aspin, 2023). Book references give the chapter and the printed page.

Labels: **[phase N]** gives the roadmap phase (section 8) in which the item is delivered. Phase 1 is what exists in the code today. **[in progress]** is being built by another workstream.

## 1. Summary

- **The gap.** Agents in the app each build their own picture of the data by hand. The descriptions written during the business interview are read by only one consumer. The same question can therefore give different answers.
- **The idea.** One **semantic model per dashboard** says what the data means in business terms: the goal, every table and column with a description, the measures (named calculations), and the relationships. All agents and features read it through one entry point.
- **Where we are.** The model, its builder, the measure compiler, the checks, storage and an API are built. **Agents do not read it yet.** Wiring it in is the step that delivers the benefit.
- **In progress elsewhere.** The agent-written PySpark transform from silver to gold, and the measures work.
- **Proposed improvements.** A fuller goal and a "where it is used" map, a **two-way audit** of every change, named business rules, a critic agent that checks answers in place of hand-approved tests, and column lineage from the transform.
- **The book** gives us the modelling vocabulary (facts and dimensions, descriptions, hierarchies, naming, filtered and cascading measures, time intelligence). We reuse the ideas and skip DAX, because the platform runs SQL.

## 2. Where it fits in the flow

The stages are the ones in the product spec. Dotted lines show where the model is **written**, bold lines where it is **read**.

```mermaid
flowchart LR
  %% caption: Existing flow, and where the semantic layer reads and writes (points A to F)
  subgraph FLOW["Existing flow"]
    S1["1 Data ingestion<br/>upload or connect<br/>copied to silver"]
    S2["2 Business interview<br/>BA agent writes spec<br/>and field descriptions"]
    S3["3 Data engineering<br/>agent writes PySpark<br/>silver to gold (in progress)"]
    S4["4 Dashboard creation<br/>spec to tiles, SQL checked,<br/>insights, alerts, publish"]
    S5["5 Use and edit<br/>filters, Edit with AI,<br/>narratives, alerts, forecast"]
    S6["6 Talk to the data<br/>chat agent writes SQL<br/>and charts"]
    S1 --> S2 --> S3 --> S4
    S4 --> S5
    S4 --> S6
  end

  subgraph SEM["Semantic layer: one model per dashboard"]
    M["Semantic model<br/>goal, tables, columns,<br/>measures, relationships"]
  end

  S1 -. "A" .-> M
  S2 -. "B" .-> M
  S3 -. "C" .-> M
  M -- "D" --> S4
  M == "E" ==> S5
  M == "F" ==> S6
```

| Point | Stage | What happens | State |
|---|---|---|---|
| A | Ingestion | The schema and a data profile seed the model's tables and columns (silver). | [phase 1] |
| B | Interview | The BA agent's spec and field descriptions become the goal, column text and measures. The table description and a few more goal fields are still missing. | [phase 1]; additions [phase 2] |
| C | Transform | When the transform succeeds, the model is updated to describe the gold tables. A person's text is kept. | [phase 1]; the call from the transform run [phase 3] |
| D | Creation | Before publish, list undescribed items and broken measures; check SQL against the model's columns. | [phase 1]; wiring [phase 3] |
| E | Use and edit | The edit, narrative and alert agents take context from the model; tiles and alerts take measure SQL from it. | [phase 2] |
| F | Chat | The chat agent gets a compact context and a lookup for detail. | [phase 2] |

### How it helps

```mermaid
flowchart TB
  %% caption: Today each consumer builds its own context, versus one door in and one door out
  BEFORE["<b>Today: each consumer builds its own context</b><br/>Chat agent: fields + summary + hard-coded playbook<br/>Modification agent: fields, tiles, catalog, summary<br/>Narratives: summary, audience, plot rows<br/>Alert assistant: metric names + summary<br/>SQL repair: schema + field descriptions"]

  subgraph After["With the layer: one door in, one door out"]
    SVC["Resolve the model<br/>for this dashboard"]
    CTX["Shared context<br/>plus detail on demand"]
    MS["Named measures<br/>compiled to SQL"]
    AG["Chat, modification, plot edit,<br/>narratives, alerts, SQL repair"]
    TL["Tiles and alert rules"]
    GW["The one SQL door"]
    VAL["SQL validation<br/>using the model's columns"]
    SVC --> CTX --> AG
    SVC --> MS --> TL
    AG --> GW
    TL --> GW
    GW --> VAL
  end

  BEFORE ==> After
```

| Problem today | Evidence from our benchmark | What the layer changes |
|---|---|---|
| No shared meaning between agents | Six consumers, six hand-built contexts | One model, one context |
| Same question, different answers | 96% correct on 24 easy questions and 85% on 16 hard ones; answers changed between runs on 9 of 16 hard questions. "The last 12 months" gave 270,102 orders in one run and 303,509 in another. A named account matched several accounts (54,258 orders instead of 21,477). | Named measures, one time-window rule, synonyms and descriptions that remove ambiguity |
| Business rules in prompts and code | A fee and its thresholds live in a playbook text that narratives quote as their own figures | Named rules defined once |
| SQL checked in four places, none complete | Chat, edit and plot edit skip the column check | One validation step using the model's columns |

## 3. What we have and what is in progress

| Item | State |
|---|---|
| Model: goal, tables, columns, measures, relationships, hierarchies | [phase 1] |
| Builder that derives the model from the spec, sources and interview, keeping a person's text | [phase 1] |
| Measure compiler: aggregates, filters, ratios, differences, time windows, measures on measures | [phase 1] |
| Checks: undescribed items, broken references, duplicates, cycles | [phase 1] |
| Storage (five tables, versioned), service and API | [phase 1] |
| Agents reading the model | [phase 2] |
| Update to gold after the transform; pre-publish check (JKQV-84) | [phase 3] |
| Table description from the BA agent (JKQV-27) | [phase 2] |
| Agent-written PySpark transform, silver to gold (JKQV-32, 34) | [in progress] |
| Measures definition work (JKQV-71) | [in progress] |

## 4. How it works today

### 4.1 Mapping columns to business meaning

The builder uses no LLM: roles, formats and categories come from the spec and from each column's name and type, so it is free, fast and repeatable.

- **Tables** get a role (fact or dimension) and a one-line grain.
- **Columns** get a role: date, flag, measure, identifier or dimension. A column named in the spec's metrics is a measure and one named in its dimensions is a dimension. Names such as `*_id` or `*_no` are identifiers, and `is_*` or `has_*` are flags.
- **Aggregation, display format and category** (state, city, latitude, URL and so on) come from the spec and the name. A month name is sorted by its month number when both exist. A Location hierarchy is built from country, state and city.
- **Names** are matched the way a person reads them, so `Is Strategic Account` equals `is_strategic_account`.
- **Origin** records who wrote the text: drafted (the BA agent), human, or pending. A refresh never replaces human text.

### 4.2 How a measure becomes SQL

A measure is structured data, not free SQL, and one expression is produced for every consumer.

```mermaid
flowchart TB
  %% caption: How a measure becomes one SQL expression
  M["Measure, by name"] --> B{"Built on another measure?"}
  B -- yes --> R["Expand that measure first<br/>(with its own filters and window)<br/>cycle check"]
  B -- no --> A["Aggregate one column: sum, mean, min, max,<br/>count, distinct count<br/>with filters joined by AND<br/>and an optional time window"]
  R --> Z{"Ratio or difference?"}
  A --> Z
  Z -- ratio --> D["100.0 * value / NULLIF(denominator, 0)"]
  Z -- difference --> E["(value) - (other measure)"]
  Z -- neither --> V["value as is"]
  D --> SQL["One SQL expression, used by tiles,<br/>alerts, narratives and chat"]
  E --> SQL
  V --> SQL
```

- **Ratios are computed after aggregation**, so a rate is never averaged row by row (book ch 12, p281, ratio of sums against sum of ratios).
- **Time windows** (month, quarter and year to date, same period last year, rolling months) are measured back from the **newest date in the data**, not from today. This is why "the last 12 months" now means the same thing every time.
- **Filters** cover in, not in, equals, not equals, greater and less than, contains, and null tests, joined with AND (book ch 9, p215 to 233).
- Numbers are cast safely, so text such as currency strings aggregates and bad values become null.

### 4.3 From silver to gold

```mermaid
flowchart LR
  %% caption: Keeping the model in step when the transform produces gold
  SIL["Silver model<br/>derived from sources<br/>and the BA interview"]
  TR["Transform<br/>agent-written PySpark<br/>(in progress)"]
  GS["Gold schema<br/>names and types"]
  MAN["Column manifest<br/>output, from, operation<br/>(proposed)"]
  RB["Update to gold<br/>keep human text, follow renames,<br/>drop removed, new ones pending"]
  AUD["Two-way audit<br/>(proposed)"]
  REV["Creator reviews<br/>the updated descriptions"]
  GOLD["Gold model<br/>stage = gold, new version"]
  SIL --> TR
  TR --> GS --> RB
  TR --> MAN --> RB
  RB --> AUD --> REV --> GOLD
```

When a transform run succeeds, the model is rebound to the gold tables. A person's text is kept, a renamed column keeps its description, removed columns are dropped, and new columns are marked pending. Measures stay and are flagged if their column is gone. Two gaps today: nothing builds the rename map, and the transform run does not yet call the update.

## 5. The components

```mermaid
flowchart TB
  %% caption: The seven responsibilities of the layer
  P1["<b>1 Define</b>: what the model is<br/>goal, tables, columns,<br/>measures, relationships, hierarchies"]
  P2["<b>2 Build</b>: where it comes from<br/>derive from spec and sources,<br/>refresh, update to gold"]
  P3["<b>3 Compile</b>: meaning to SQL<br/>phase 1: measures (aggregates, filters, cascading, ratios, time windows)<br/>later phases: segments and rules, calendar rules"]
  P4["<b>4 Govern</b>: keep it trustworthy<br/>phase 1: checks, origin, versioned storage<br/>later phases: two-way audit"]
  P5["<b>5 Serve</b>: how consumers read it<br/>one entry point, compact context, detail on demand, API"]
  P6["<b>6 Enforce</b>: rules at the SQL door<br/>later phases: one validation step, sensitivity masking"]
  P7["<b>7 Evaluate</b>: prove it works<br/>later phases: competency-question regression tests"]

  P1 --> P2 --> P3 --> P5
  P4 --> P5
  P5 --> P6 --> P7

  classDef built fill:#e6f4ec,stroke:#1a7f4b,color:#10331f
  classDef partial fill:#fff4e0,stroke:#b26a00,color:#3d2600
  classDef planned fill:#f3ecfa,stroke:#6b3fa0,color:#2a1744,stroke-dasharray:5 5
  class P1,P2,P5 built
  class P3,P4 partial
  class P6,P7 planned
```

Green is phase 1 (delivered), amber is partly delivered, dashed purple is planned for later phases.

Design rules we keep:
1. Always resolved by dashboard, so switching dashboards switches the meaning.
2. No model-written code runs. Measures are structured fields compiled to SQL.
3. A person's text is never overwritten.
4. The model never refers to a column that is not there.
5. Portable SQL, so it runs on the local engine and on Databricks SQL.
6. Small prompts: names and one-line meanings go in, detail is fetched on demand.

## 6. How it can be improved

### 6.1 A fuller goal and a "where it is used" map [phase 2]

The spec (JKQV-82) says the goal holds the audience, the decision, the measures that matter, the **breakdowns**, the time window and the **alerts**. Our goal holds the audience, the decision and the time window; measures are stored separately. Breakdowns and alerts are missing. We propose adding:
- the Creator's original **request** (JKQV-28 requires it to continue),
- **purpose and use case**: who uses it, when, for which decision,
- **breakdowns** and **alerts** (each alert pointing at a measure),
- **key questions** the dashboard must answer, which also seed the tests in 6.4,
- a full **allowed-value list** for low-cardinality columns, and a clear **business term** where it differs from the label.

The spec also says the layer records **where it is used**: which table each tab and planned visual reads from. We have nothing for this yet. We propose a usage map of tab, visual, table, measures, columns and alerts, derived from the spec and refreshed from the saved tiles. It is the base for the audit below.

### 6.2 Two-way audit of every change [phase 3 and 4]

Every proposed change is checked logically in two directions before it is saved:
- **Forward (business to data):** is every business claim backed by data? A KPI, visual or alert has a definition, and its measures, columns and tables exist and suit the use.
- **Backward (data to business):** does every piece of data have a business reason, and what breaks if it changes? Every column in use says what uses it, and any change shows the KPIs, tiles, alerts and narratives it affects.

This is standard lineage and impact analysis; the book does not cover it. It does support the ingredients: descriptions on tables, fields and measures (ch 3 p59, ch 8 p211), unique names so a field cannot be taken from the wrong place (ch 3 p77), and measures built on measures (ch 8 p201 to 206), which the forward check walks.

```mermaid
flowchart TB
  %% caption: The two-way audit: forward checks go down, backward checks go up
  K["<b>KPIs, visuals, alerts</b><br/>what the dashboard promises"]
  L["<b>Measures, segments, rules</b><br/>business logic"]
  C["<b>Columns</b><br/>with description, type, role"]
  T["<b>Tables</b><br/>silver or gold"]
  K -->|"forward: defined by"| L
  L -->|"forward: uses"| C
  C -->|"forward: lives in"| T
  T -.->|"backward: who depends on this"| C
  C -.->|"backward: used by"| L
  L -.->|"backward: feeds"| K

  classDef biz fill:#eef2fb,stroke:#2457c5,color:#10223f
  classDef data fill:#e6f4ec,stroke:#1a7f4b,color:#10331f
  class K,L biz
  class C,T data
```

| Check | Direction | State |
|---|---|---|
| Every visual and alert refers to a defined measure or column | forward | partly in the spec validation (JKQV-29) |
| Every measure compiles and its columns exist; every filter column exists | forward | [phase 1] |
| The aggregation suits the column's type | forward | [phase 3] |
| Filter values exist in the data (for example "Yes" against a true/false column) | forward | [phase 3] |
| Every table and column in use has a description | forward | [phase 1]; wiring [phase 3] |
| Every column in use says which measure or visual uses it; unused columns are listed | backward | [phase 4] |
| Before a change is applied, list the measures, tiles, alerts and narratives that depend on it | backward | [phase 4] |
| No two measures or columns claim the same name or synonym | backward | [phase 4] |
| After a change, re-run the forward checks on everything it touched | both | [phase 4] |

It runs as a gate on edits, the BA agent's output, the transform and the measures work, and again in the pre-publish check. An error blocks the save; a warning is shown and recorded.

**Example 1, a rename (illustrative names).** The KPI is "Strategic account share of order value". Its measure sums `line_total` where `is_strategic_account` is true, over the total. The transform proposes renaming the flag to `strategic_flag`.
- *Backward, before applying:* "this column feeds 2 measures, 3 tiles, 1 alert and 1 narrative" (counts illustrative).
- *Forward, after:* the filter column is missing. With the column manifest in 6.5 the reference is rewritten; without it the change is blocked and the measure flagged.

**Example 2, a new measure.** Someone proposes "Average order value" as the mean of `line_total`.
- *Forward:* `line_total` is currency text that needs a cast, so the check asks for one.
- *Backward:* an existing "Order value" measure already claims that synonym, so the clash is shown.

### 6.3 Named segments and rules [phase 6]

A **segment** is a business label with an exact yes/no test on each row, written once, such as "strategic account". A **rule** is a named number, such as a below-minimum-order fee. Today these are scattered across prompts and code, and each agent reads them in its own way, so a narrative can quote the fee as its own figure.

With segments and rules there is one entry, for example "strategic account is the flag being true". Tiles, alerts, narratives and chat all use it, and a change is made in one place. A segment is stored as structured filters, like a measure's, so the model still writes no code.

Book anchor: a segment is a reusable filter (filtered measures, ch 9 p215 to 233), and grouping and binning (ch 3 p72) is the book's nearest idea for named bands. Open question: whether a rule that is general to a domain belongs in the domain skill (JKQV-30) or in the model.

### 6.4 Competency-question tests [phase 2 onward]

After a change, check that the chat agent still gives the right numbers. Approving every question and answer by hand does not scale, so a critic agent does the routine work and a person sees only the exceptions.

```mermaid
flowchart LR
  %% caption: Competency-question tests: a critic agent, repeat runs and a gate
  CH["A change: measure, description,<br/>prompt, model or transform"] --> C["Critic agent<br/>writes business questions and its own SQL<br/>from the data and the goal"]
  CH --> A["Chat agent<br/>answers the same questions,<br/>repeated a few times"]
  C --> CMP["Compare the answers"]
  A --> CMP
  CMP --> GATE{"Agree and stable,<br/>at or above the baseline?"}
  GATE -- yes --> OK["Accept the change"]
  GATE -- no --> H["A person reviews only<br/>the short exception list"]
```

1. **Critic agent.** An independent agent writes realistic business questions and its own SQL from the data and the goal, without seeing the chat agent's answers.
2. **Chat agent.** It answers the same questions with the semantic context. The hard questions are run a few times, because 9 of 16 changed between runs in the benchmark.
3. **Compare.** Where the two agree and the chat agent's answers are stable, the question passes. A disagreement or an unstable answer goes to a person as an exception.
4. **Gate.** The change is blocked if the score drops below the baseline (96% on the 24 easy questions, 85% on the 16 hard ones in the benchmark) or a previously correct question flips. The report names the questions that flipped.
5. **Person.** The Creator already reviews the model before publish, so "confirm a few questions" can sit on that screen. Otherwise a person sees only the exceptions. The existing 40 benchmark questions are a reviewed seed.

Whether the compiler produces correct SQL is covered by ordinary unit tests, not by this flow.

**Limits.** The critic and the chat agent can share blind spots, since both are language models. The checks show the system is consistent, not that a business definition is right: if "active customer" is defined wrongly everywhere, both agree with it. This is a stated trade-off, and a person still owns the definitions.

Only the one-off benchmark exists today, not automated tests. This is not from the book.

### 6.5 Column lineage from the transform [phase 5]

Today a renamed column looks like "old dropped, new added": its description is lost and the measures that used it break. A split column has no link back. The transform is written as PySpark code by an agent and is in progress, so this is a request to that workstream.

- **A column manifest.** Next to the code, the agent emits one line per output column: the input columns it came from and the operation. Parsing arbitrary PySpark for this is fragile.
- **Check it.** Every gold column appears in the manifest or is unchanged, and every source column exists in silver. A false mapping is rejected.
- **Fallback.** If a manifest is missing, guess matches by name, type and sample values, show a confidence, and let a person confirm. Never apply a guess silently.

| Operation | What the update to gold does |
|---|---|
| rename | Carry the description over, rewrite measures and filters that used the old name |
| cast | Carry the description, update the type, show the share of failed casts (JKQV-33) |
| derive or split | Mark the new column "derived from X", with a drafted description to review |
| merge or join | Keep the sources and propose a combined description |
| drop | List every measure, tile and alert that used it before it goes |

The Creator reviews the result before publishing (JKQV-36). Joins also matter for the book's many-to-many point (ch 17 p429): a join on a non-unique key repeats rows and inflates sums, so the transform review should warn when a join key is not unique.

### 6.6 Other additions [phase 7 and 8]

- A **sensitivity tag** per field, enforced at the SQL door.
- The **model version in every answer**, so a viewer can see why two answers differ.

## 7. What we took from the book

The book teaches modelling inside Power BI. We reuse the ideas as plain data that compiles to SQL. Chapters and printed pages come from the table of contents; points marked "read" were checked in the text.

```mermaid
flowchart LR
  %% caption: Book chapters mapped to the layer's components
  C1["<b>Ch 1 to 2</b><br/>relationships, properties, categories,<br/>summarisation, sort-by, keys, formats"]
  C58["<b>Ch 5 and 17</b><br/>cross filter direction, many to many,<br/>inactive relationships (lower priority here)"]
  C3["<b>Ch 3 The Semantic Layer</b><br/>topology, names, descriptions, hiding,<br/>folders, hierarchies, groups and bins,<br/>naming, tabs"]
  C810["<b>Ch 8 to 10</b><br/>measures, cascading, filtered measures,<br/>percent of total"]
  C1314["<b>Ch 13 to 14</b><br/>date dimension, time intelligence"]

  A["<b>Define</b><br/>tables, columns, roles"]
  C["<b>Govern</b><br/>checks and origin"]
  D["<b>Serve</b><br/>context for agents"]
  B["<b>Compile</b><br/>measures to SQL"]

  C1 --> A
  C58 --> A
  C58 --> C
  C3 --> A
  C3 --> D
  C3 --> C
  C810 --> B
  C1314 --> B

  classDef book fill:#eef2fb,stroke:#2457c5,color:#10223f
  classDef comp fill:#e6f4ec,stroke:#1a7f4b,color:#10331f
  class C1,C3,C58,C810,C1314 book
  class A,B,C,D comp
```

| Idea in the book (chapter, page) | How we use it | State |
|---|---|---|
| Dimensional model: facts to aggregate, dimensions to filter; star schema (3, p57; read) | Table roles and grain. The transform decides the shape of gold, so this guides how it builds each gold table. | [phase 1] role; transform guidance [phase 5] |
| Clear, business-friendly names that match users' words (3, p59; read) | Labels and synonyms, printed in the agent context | [phase 1] |
| Descriptions on tables, fields and measures (3, p59; 8, p211; read) | Descriptions with origin; undescribed items are flagged | [phase 1] |
| Hide tables and fields; display folders; measure tables (3, p61 to 67) | Hidden flag and display folder | [phase 1] |
| Hierarchies (3, p69) | A Location hierarchy is derived | [phase 1] |
| Grouping and binning (3, p72) | Groups and bins; also the nearest idea to segments | [phase 5] |
| Naming convention for measures (3, p77; 8, p211) | Core measures versus user-facing measures | [phase 1] |
| Keep column names unique across tables (3, p77; read) | Name-clash check in the audit | [phase 4] |
| Custom formats so dashboards share a standard (3, p78; read) | Display format | [phase 1] |
| Layout tabs: show a slice of a large model (3, p83; read) | Context scoped to the active table | [phase 1] |
| Data category, default summarisation, sort-by, key, nullable (2) | Fields on each column | [phase 1]; key and nullable inferred from the manifest [phase 5] |
| Relationships and cardinality (1) | Stored, low priority: each tile reads one gold table and joins are written in the transform | [phase 1] |
| Cross filter direction (5, p123; read) | Not needed while a tile reads one table | deferred |
| Avoid many-to-many with a distinct-values bridge (17, p429; read) | Becomes a join-key uniqueness warning in the transform review | [phase 5] |
| Several date columns, one active at a time (17) | A per-measure date field (order date versus ship date) | [phase 2] |
| Composite and cascading measures (8, p201 to 206) | Measures built on measures, with cycle detection | [phase 1] |
| Filtered measures (9, p215 to 233) | Filters on a measure, joined with AND; OR across columns later | [phase 1] |
| Percent of total (10, p239) | A measure kind with an explicit scope | [phase 5] |
| Ratio of sums versus sum of ratios (12, p281) | Ratios computed after aggregation | [phase 1] |
| Date dimension (13, p306; read) | Anchored windows today; a generated calendar later for fiscal years or week rules | [phase 6] |
| Time intelligence (14, p327 to 358) and without a date dimension (14, p359) | Year, quarter and month to date, prior year, rolling periods, anchored on the newest date | [phase 1] |
| Evaluation context, iterators, variables, table functions (11, 12, 15, 16, 18) | Not needed: SQL does the work and no model-written code runs | skipped |

## 8. Roadmap

| Phase | Work | Status |
|---|---|---|
| 1 | Model, builder, measures, checks, storage, service, API | planned |
| 2 | Shared context into chat, modification, plot edit, narratives and alerts; table description from the BA agent; fuller goal and usage map | planned |
| 3 | Update to gold from the transform run; pre-publish check; one SQL validation step; forward checks as a change gate | planned |
| 4 | Edit screen; measures plugged in; backward checks and impact lists | planned |
| 5 | Column manifest from the transform; groups and bins; OR filters; percent of total | depends on the transform workstream |
| 6 | Named segments and rules | proposed |
| 7 | Sensitivity tags at the SQL door | proposed |
| 8 | Model version in every answer | proposed |
| Track | Critic-agent competency checks, started in phase 2 and extended in each phase | proposed |

## 9. Decisions we need

1. **Scope.** One model per dashboard?
2. **Measures.** Can the measures workstream share its shape so the model can match it?
3. **Manifest.** Will the transform workstream emit a column manifest, and in what form?
4. **Blocking publish.** Should undescribed columns block publishing (JKQV-84 says yes) or only be listed?
5. **Goal fields.** Do we add breakdowns, alerts, purpose and key questions to the goal, and the usage map?
6. **Business rules.** Does a domain-wide rule live in the domain skill or in the model?
7. **Order.** Start phase 2 (agent wiring) next, with the competency tests alongside it?

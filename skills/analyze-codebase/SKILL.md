---
name: analyze-codebase
description: "Use when: analyzing an existing codebase to identify licensable capabilities, premium features, API quotas, exports, integrations, or monetization candidates; classifies findings as access gates, rate limits, allowances or limits."
agent: monaiq
auto-invoke:
  - "User wants to identify what capabilities in their app could be licensed or monetized"
  - "User asks what parts of their codebase are licensable or worth gating"
  - "User wants help figuring out what to monetize in their application — has existing code to analyze"
tags: [discovery, analysis, codebase, capabilities]
category: discovery
allowed-tools: [Read, Grep, Glob, product_feature, fetch_step_resources, monaiq_journal, mcp__plugin_monaiq_monaiq__product_feature, mcp__plugin_monaiq_monaiq__fetch_step_resources, mcp__plugin_monaiq_monaiq__monaiq_journal]
tier: 2
invoked-by: [getting-started]
---

<objective>
Analyze an existing app and produce an evidence packet of licensable capabilities, classified as `access`, `rate-limit`, `allowance` or `limit` features, with suggested FeatureKey values and downstream routing. This skill is read-only except for journal updates.
</objective>

<input-context>
Receives from getting-started:
- userScenario: "greenfield" | "brownfield" | "returning" — informs scanning depth
- detectedState (optional): { hasProducts } — if products exist, compare against existing catalog

If invoked without upstream context, performs full project scan.
</input-context>

<output-context>
Provides to scenario-advisor:
- capabilities: [{ name, type: "access" | "rate-limit" | "allowance" | "limit", sourceFile, reason, suggestedFeatureKey }]
- techStack: detected technology stack (e.g., "React + Express", ".NET 8 Web API")

Discovery chain: analyze-codebase [capabilities] → scenario-advisor [selectedScenario] → design-monetization [pricingPlan] → manage-catalog
</output-context>

<execution_context>
Follows the skill layout and shared workflows in `_shared/protocols.md`. This skill contributes only read-only codebase evidence, capability classification, and downstream discovery handoff. Uses `_shared/workflows/checkpoint.md` for `CHECKPOINT-ANALYSIS-SCOPE`.
</execution_context>

<monaiq-agent-handoff>
Follow the Direct Invocation Contract in `_shared/protocols.md` (mutation-capable variant — journal startup applies because catalog gap analysis writes journal evidence).
</monaiq-agent-handoff>

<workflow>
1. Run `_shared/workflows/startup.md` for `analyze-codebase`.
2. **Response Pattern.** Follow `_shared/protocols.md` § Response Pattern. The gate this skill owns is **codebase-evidence emission**. Evidence sources, in priority order: detected project files (csproj/package.json/manifests), business-code areas matching scenario taxonomy, existing `product_feature` list when catalog exists, prior journal analyses, `monaiq://patterns/scenarios`, `monaiq://platforms/api-surface/{platform}`. The recommendation is the classified capability list with FeatureKey suggestions, not a question about which capabilities to include.
3. Resolve `monaiq://patterns/scenarios`, `monaiq://domain/model`, and platform resources such as `monaiq://platforms/api-surface/{platform}` or `monaiq://platforms/pitfalls/{platform}` when the stack is known before classifying capabilities. Stop before recommendation if taxonomy or domain context is unavailable.
3. Determine scan scope from route context, prior journal state, existing conversation analysis, and project structure. Use `CHECKPOINT-ANALYSIS-SCOPE` before broad scans or scope changes.
4. If products exist, call `product_feature` list and compare catalog features against codebase findings so the output can distinguish existing coverage from gaps.
5. Scan project configuration and key business-code areas. Keep evidence bounded: file paths, area summaries, observed patterns, and confidence; do not quote secrets or dump full files.
6. Classify findings as `access` (yes/no), `rate-limit` (a cap per rolling window inside each runtime), `allowance` (so many uses per billing period) or `limit` (a number the app holds to) features using fetched scenario/domain taxonomy. Generate stable suggested FeatureKey values.
6.5. For every `rate-limit` or `allowance` finding, trace its **value paths** (see § Trace Value Paths): every other surface that returns the same value. A limit holds only if each path is metered by the same feature, bounded on purpose, or recorded as free on purpose.
7. Present the evidence packet using `_shared/response-patterns.md` "Evidence Backing" plus source areas.
8. If missing or stale evidence prevents a confident recommendation, route to `analyze-codebase`, profile/catalog state detection, or the narrowest prerequisite journey step before catalog/pricing recommendations.
9. Output the codebase evidence packet for `scenario-advisor`, coalesce analysis artifacts, checklist progress, and handoff context into the completion workflow, then call `skill_completed` once.
</workflow>

<reference>
## State Routing Reference

- No prior analysis -> full scan.
- Prior analysis exists -> summarize prior findings and rescan only if scope changed or evidence is stale.
- Existing catalog features -> highlight gaps between source capabilities and catalog features.

## Scan Project Structure

Perform a deep scan of the user's project:

- Read project config files: `package.json`, `*.csproj`, `Program.cs`, `Startup.cs`, `appsettings.json`, `tsconfig.json`
- Identify the tech stack (React, .NET, Node, etc.) and project structure
- Determine key directories containing business logic (controllers, services, middleware, routes, API handlers)

## Identify Licensable Capabilities

Read key source files — controllers, services, middleware, route handlers — and identify capabilities that could be gated:

- Premium features or modules
- API endpoints with business value
- Data exports or report generation
- Third-party integrations
- Compute-intensive operations
- Admin or management tools

For each identified capability, note the source file, the functionality, and why it's licensable.

## Classify Capabilities

Using the feature type taxonomy from `monaiq://patterns/scenarios`, classify each capability:

- **Feature flag** (called `ProductAccessFeature` in Monaiq): Binary yes/no — user either has access or doesn't. Use for premium modules, feature flags, advanced tools, exclusive content.
- **Usage limit** (called `ProductRateLimitFeature` in Monaiq): a cap per rolling window inside each runtime. Use for throughput: API calls per minute, burst protection.
- **Allowance** (`allowance` feature): so many uses per billing period, counted per seat across every runtime. Use when the use itself is the product: documents processed, exports, compute units. An allowance of 0 is no cap: the uses are counted and reported, never refused. An allowance with a charge per use is included, then charged: each seat has the allowance included in each billing period, and each use past it is billed at the rate and never refused. An allowance with no charge is a cap.
- **Limit** (called `ProductLimitFeature` in Monaiq): a number the app holds to, counted by the app itself. Use for what the buyer keeps: projects per plan, days of history retained, largest file size.

Apply the heuristic: "Is the answer yes/no?" → Feature flag. "How fast?" → Usage limit. "How many this period?" → Allowance. "How many can they keep (projects, retention days, file size)?" → Limit.

## Trace Value Paths

A limit meters a call, but a buyer pays for the value the call returns. Before recommending a rate limit or an allowance, find every path that delivers the same value:

- preview, test or "dry run" paths that return the real output
- the same data in a second format or through an export
- an API that returns what a UI meters, or the reverse
- diagnostic, debug or admin endpoints
- batch or bulk variants of a single-item call

For each path, record one decision: **metered** (same FeatureKey), **bounded** (its own feature, sized so it cannot replace the metered path), or **free on purpose** (with the reason). A rate limit per runtime does not bound a path on a scale-out host, because it multiplies with instances.

## Present Findings

Present a structured table of identified capabilities:

| Capability | Source File | Suggested FeatureKey | Feature Type | Value Paths | Reasoning |
|-----------|-------------|---------------------|--------------|-------------|-----------|
| [capability name] | [file path] | [suggested-key] | access / rate-limit / allowance / limit | [other paths and their decision, or "none found"] | [why this type] |

Follow with a brief narrative summary: how many capabilities were found, the split between access, rate-limited, allowance and limit features, any value path left unmetered and why, and observations about the application's licensing potential.

## Suggest Next Step

After presenting findings, suggest: "To map these capabilities to a licensing scenario, run the `scenario-advisor` skill with these findings."

</reference>

<success_criteria>
- Project config files and key source files were read (not just config)
- Each identified capability has a suggested FeatureKey, feature type classification, and reasoning
- Every `rate-limit` or `allowance` finding lists its value paths, each metered, bounded or free on purpose
- Classifications align with `monaiq://patterns/scenarios` feature type taxonomy
- Findings distinguish existing catalog coverage from codebase gaps when product features are available
- Findings presented as structured table plus narrative summary
- `scenario-advisor` suggested as next step
</success_criteria>

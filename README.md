# finance-skills

finance-skills 是面向金融分析、量化、fintech、投资研究和运营决策的 skill 包，覆盖公司 memo、估值检查、模型 QA、市场简报、风险 memo 和 fintech 产品分析。 欢迎大家 star 这个仓库，也欢迎 fork、提 issue 或提交 PR 一起完善。

finance-skills provides analyst-style workflows for financial research, valuation review, model QA, market briefs, portfolio or product risk memos, and fintech product strategy. It is for structured reasoning, not personalized financial advice. If this repository helps you, please star it, follow the maintainer on GitHub, and open issues for workflows you want to see next.

---

## Installation

`finance-skills` is a repository of reusable instruction bundles centred on `SKILL.md`.
Each `skills/<topic>` directory is one installable unit. Copy the whole folder, not
only `SKILL.md`, because future versions may include `references/`, assets, scripts,
or README context.

### 1. Codex

Codex can use these folders directly as local skills. This is the simplest installation path.

**Clone the repo**

```bash
git clone https://github.com/wdzhwsh4067/finance-skills.git
cd finance-skills
```

**Install one skill**

```bash
mkdir -p ~/.codex/skills
cp -R skills/company-memo ~/.codex/skills/
```

**Install all current skills**

```bash
mkdir -p ~/.codex/skills
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Update after pulling new changes**

```bash
git pull
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Finish**

- Restart Codex so newly added skills are picked up.
- Then ask naturally, for example: `Review this valuation model for assumption risk.` or `Write a market brief on this sector.`

If you prefer not to use the terminal, copying the `skills/<topic>` folder(s) into
`~/.codex/skills/` manually works as well.

### 2. Claude Code

**Primary method: Plugin marketplace installation**

After this repository is published as a Claude Code plugin marketplace, installation can be done with:

```bash
# Add the marketplace (one-time)
/plugin marketplace add https://github.com/wdzhwsh4067/finance-skills

# Install the plugin
/plugin install finance-skills

# Reload to apply
/reload-plugins
```

All skills in this pack are available automatically after reload.

**Alternative: subagent wrapper**

If you prefer manual control over individual skills, create a user-level subagent:

```bash
mkdir -p ~/.claude/agents
cp skills/company-memo/SKILL.md ~/.claude/agents/company-memo.md
```

Then open `~/.claude/agents/company-memo.md` and make sure the frontmatter is valid
for Claude Code subagents:

```yaml
---
name: company-memo
description: Write company analysis memos covering business model, revenue drivers, unit economics, margins, competition, management, catalysts, valuation context, risks, and monitoring indicators.
---
```

After that, start a new Claude Code session or open `/agents`, and invoke it naturally or explicitly:

```text
Use the company-memo subagent to help with my workflow.
```

If you prefer commands instead of subagents, create a project or user command under
`.claude/commands/` or `~/.claude/commands/` and paste or adapt the corresponding
`SKILL.md` content there.

Official Claude Code docs:

- [Subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Slash commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)

### 3. Other agents or manual use

If your agent supports reusable prompt files, system prompts, or agent profiles, the minimum
portable unit is the skill directory itself:

```text
skills/<topic>/
└── SKILL.md
```

In that case:

1. Copy the whole skill directory into your prompt library or project.
2. Preserve `SKILL.md` and any future `references/`, `assets/`, or `scripts/` files together.
3. Adapt the frontmatter and body to the target agent's native format if needed.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wdzhwsh4067/finance-skills&type=Date&cache_bust=2026-05-15T20)](https://star-history.com/#wdzhwsh4067/finance-skills&Date)


## Skill index

| Skill | Status | Purpose | Trigger keywords |
|-------|--------|---------|-----------------|
| [`company-memo`](skills/company-memo/SKILL.md) | Beta | Write company analysis memos covering business model, revenue drivers, unit economics, margins, competition, management, catalysts, valuation context, risks, and monitoring indicators | "company-memo", "company memo", "company" |
| [`finance-analyst`](skills/finance-analyst/SKILL.md) | Beta | Financial analyst workflow for market research, company analysis, valuation review, model QA, fintech product analysis, quant strategy notes, portfolio risk memos, and investor-ready briefs | "finance-analyst", "finance analyst", "finance" |
| [`fintech-product`](skills/fintech-product/SKILL.md) | Beta | Analyze fintech product ideas across user pain, money movement, compliance exposure, fraud, unit economics, data requirements, risk controls, pricing, and launch sequencing | "fintech-product", "fintech product", "fintech" |
| [`market-brief`](skills/market-brief/SKILL.md) | Beta | Produce market briefs for macro, sector, fintech, crypto, rates, commodities, or equity themes, separating verified data, narrative, catalysts, risks, and watchlist indicators | "market-brief", "market brief", "market" |
| [`model-qa`](skills/model-qa/SKILL.md) | Beta | QA financial models for formula errors, hardcodes, date logic, sign conventions, circularity, balance-sheet integrity, scenario switches, units, currencies, and presentation quality | "model-qa", "model qa", "model" |
| [`risk-memo`](skills/risk-memo/SKILL.md) | Beta | Draft risk memos for portfolios, fintech products, lending, treasury, trading, or operations, covering exposure, scenarios, controls, monitoring, escalation, and residual risk | "risk-memo", "risk memo", "risk" |
| [`valuation-check`](skills/valuation-check/SKILL.md) | Beta | Review valuation logic for DCF, comps, precedent transactions, revenue multiples, unit economics, sensitivity tables, assumptions, discount rates, terminal value, and sanity checks | "valuation-check", "valuation check", "valuation" |

> **Adding a new skill?** Create a new `skills/<topic>/SKILL.md`, keep the frontmatter clear, and add a row to the index above.

---

## company-memo

**What it does** — Write company analysis memos covering business model, revenue drivers, unit economics, margins, competition, management, catalysts, valuation context, risks, and monitoring indicators.

**Key workflow**

- Identify company, segment, decision, and source hierarchy.
- Analyze business model, revenue, margins, cash flow, balance sheet, moat, competition, management, and catalysts.
- Separate facts, assumptions, and thesis.
- Include counterarguments and monitoring indicators.

**Primary output** — Return `Thesis`, `Business overview`, `Drivers`, `Risks`, `Counterarguments`, and `Monitoring checklist`.

**Reference files**

```text
skills/company-memo/
└── SKILL.md
```
---

## finance-analyst

**What it does** — Financial analyst workflow for market research, company analysis, valuation review, model QA, fintech product analysis, quant strategy notes, portfolio risk memos, and investor-ready briefs.

**Key workflow**

- Define the decision: investment, product, credit, pricing, treasury, risk, forecast, market scan, or model QA.
- Identify source hierarchy: filings, audited statements, official data, exchange data, company materials, reputable market data, then commentary.
- Build the analytical frame: revenue drivers, cost structure, unit economics, liquidity, leverage, valuation, sensitivity, downside case, catalysts.
- Check the model: formulas, signs, circularity, hardcodes, dates, units, currencies, scenario toggles, and balance-sheet integrity.
- Separate observed facts from assumptions and opinions.

**Primary output** — `Analyst brief:` concise answer and context.; `Key drivers:` assumptions and evidence.; `Model or data checks:` if applicable.; `Risks and counterarguments:`; `Next diligence:` exact source or analysis needed..

**Reference files**

```text
skills/finance-analyst/
└── SKILL.md
```
---

## fintech-product

**What it does** — Analyze fintech product ideas across user pain, money movement, compliance exposure, fraud, unit economics, data requirements, risk controls, pricing, and launch sequencing.

**Key workflow**

- Define user, transaction flow, funds flow, data flow, and value proposition.
- Identify regulated activities, partner dependencies, fraud vectors, and operational controls.
- Analyze pricing, unit economics, support burden, and launch sequence.
- Produce questions for counsel, compliance, banking partners, or risk.

**Primary output** — Return `Product thesis`, `Flow map`, `Risk/compliance questions`, `Unit economics`, and `Launch sequence`.

**Reference files**

```text
skills/fintech-product/
└── SKILL.md
```
---

## market-brief

**What it does** — Produce market briefs for macro, sector, fintech, crypto, rates, commodities, or equity themes, separating verified data, narrative, catalysts, risks, and watchlist indicators.

**Key workflow**

- Define market, timeframe, audience, and decision.
- Gather source hierarchy and separate current data from commentary.
- Summarize drivers, positioning, catalysts, risks, and uncertainty.
- Create monitoring indicators and follow-up questions.

**Primary output** — Return `Market summary`, `Key drivers`, `Catalysts`, `Risks`, and `Watchlist`.

**Reference files**

```text
skills/market-brief/
└── SKILL.md
```
---

## model-qa

**What it does** — QA financial models for formula errors, hardcodes, date logic, sign conventions, circularity, balance-sheet integrity, scenario switches, units, currencies, and presentation quality.

**Key workflow**

- Identify model purpose, tabs, outputs, and scenario controls.
- Check formulas, hardcodes, signs, dates, units, currencies, links, and circularity.
- Verify accounting relationships and sensitivity toggles.
- Produce an issue log by severity.

**Primary output** — Return `Model map`, `Issue log`, `Formula checks`, `Scenario checks`, and `Fix priority`.

**Reference files**

```text
skills/model-qa/
└── SKILL.md
```
---

## risk-memo

**What it does** — Draft risk memos for portfolios, fintech products, lending, treasury, trading, or operations, covering exposure, scenarios, controls, monitoring, escalation, and residual risk.

**Key workflow**

- Identify exposure, owner, time horizon, loss mechanism, and control environment.
- Build scenarios: base, stress, severe, operational failure, liquidity shock, regulatory change, and counterparty failure.
- Map controls, monitoring, escalation, and residual risk.

**Primary output** — Return `Risk summary`, `Scenario table`, `Controls`, `Monitoring`, and `Escalation plan`.

**Reference files**

```text
skills/risk-memo/
└── SKILL.md
```
---

## valuation-check

**What it does** — Review valuation logic for DCF, comps, precedent transactions, revenue multiples, unit economics, sensitivity tables, assumptions, discount rates, terminal value, and sanity checks.

**Key workflow**

- Identify valuation method, time horizon, assumptions, and source data.
- Check revenue, margin, working capital, capex, discount rate, terminal value, multiples, and share count.
- Run sensitivity and downside cases.
- Flag assumptions that dominate the output.

**Primary output** — Return `Valuation summary`, `Assumption audit`, `Sensitivity ideas`, `Sanity checks`, and `Questions for diligence`.

**Reference files**

```text
skills/valuation-check/
└── SKILL.md
```
---

## Shared design principles

All skills in this collection follow these rules:

1. **Output-first** — every skill should produce a message, checklist, memo, script, audit, or decision artifact the user can use immediately.
2. **Evidence-grounded** — do not invent facts, documents, claims, numbers, policies, prices, citations, or legal/financial conclusions.
3. **Workflow-specific** — each skill focuses on one concrete job instead of becoming a generic assistant.
4. **Portable by design** — every skill is self-contained in its own directory and can be copied independently.
5. **Safe boundaries** — regulated areas include clear reminders to verify with qualified professionals or primary sources.

## Adding a new skill

To add a skill to this collection:

**1. Create a directory**

```text
skills/<new-skill-name>/
```

**2. Add the required file**

| File | Required | Purpose |
|------|----------|---------|
| `SKILL.md` | Yes | Frontmatter (`name`, `description`) plus workflow rules loaded by the agent |
| `references/*.md` | Optional | Longer rule files, examples, policies, templates, or checklists |
| `scripts/*` | Optional | Deterministic tools for repeatable file or data operations |

**3. Frontmatter template**

```yaml
---
name: <new-skill-name>
description: One-sentence description of what the skill does, when to trigger it, and what it returns.
version: 0.1.0
---
```

**4. Update this README**

Add a row to the [Skill index](#skill-index) table and, if useful, add a short section describing the new skill.

**5. Status labels**

| Label | Meaning |
|-------|---------|
| `Draft` | Rules defined; not yet tested on realistic examples |
| `Beta` | Tested on examples; edge cases may remain |
| `Stable` | Validated on real workflows; rules are settled |

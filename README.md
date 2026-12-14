# Corporate Action Explainer — an AI skill for Indian market filings

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![standard](https://img.shields.io/badge/standard-source%20first-111111)](./documentation/the-standard.md)
[![docs](https://img.shields.io/badge/docs-documentation%2F-0EA5E9)](./documentation/quickstart.md)

> **Show step by step what a bonus, split, buyback, rights, dividend, demerger or merger does to an Indian shareholder's holding.**

Generic chat invents numbers, buries red flags, and drifts into soft advice. This skill locks the agent to: **official document only → cite every figure → weak points first → no verdict.**

**Author:** Abhilash Rathod — trade surveillance and compliance, NISM PGDM (Securities Markets) · [abhilashrathod.com](https://abhilashrathod.com)

---

## About

**Corporate Action Explainer** is an [Agent Skill](https://github.com/vercel-labs/skills) that explains what a **bonus, split, buyback, rights issue, dividend, demerger or merger** does to an Indian shareholder’s holding — **step by step**, from the exchange filing.

### Problem it solves
Chat answers often guess ratios, confuse tender vs open-market buybacks, halve cost basis on bonus incorrectly, or tell the user whether to tender. This skill takes ratios and dates only from the **BSE/NSE announcement or letter of offer**, shows outcomes of each choice, and refuses tender/apply advice.

### What this repo is
- One runnable skill: [`skills/corporate-action-explainer/SKILL.md`](./skills/corporate-action-explainer/SKILL.md)
- Filing-first procedure; tax rates only from current official sources when searchable — otherwise “check the current rule”
- Worked example under [`examples/`](./examples/)
- Shared Market Skills rules in [`shared/`](./shared/)

### Who it is for
Shareholders and learners who want a clear map of what the company filed. Educational only. Not tax, legal or investment advice. Personal project — not related to any employer.

### What you should attach
The stock-exchange corporate filing (or letter of offer). News is only a pointer to find that filing.

### Install
```bash
npx skills add VitruvianBrain/corporate-action-explainer
```
Then restart the agent, attach the filing, and run `/corporate-action-explainer`.

Part of the **Market Skills** set (six separate repos, same standard). See sibling links below.

## What you give / what you get

| Give it | You get |
|---|---|
| BSE/NSE corporate-action announcement or letter of offer | Share and cash outcomes step by step — no tender/apply advice |

Runnable skill: [`skills/corporate-action-explainer/SKILL.md`](./skills/corporate-action-explainer/SKILL.md) · Worked example: [`examples/corporate-action-explainer.md`](./examples/corporate-action-explainer.md)

---

## Install

```bash
npx skills add VitruvianBrain/corporate-action-explainer
```

From a clone: `bash tools/install-skill.sh`

Then restart the agent, attach the official PDF, and run `/corporate-action-explainer` (or ask it to use **corporate-action-explainer**).

Claude.ai: zip `skills/corporate-action-explainer` → Settings → Capabilities → Skills → upload.

Full paths: **[documentation/install.md](./documentation/install.md)**.

---

## Quickstart

```text
1. npx skills add VitruvianBrain/corporate-action-explainer
2. Attach the official filing
3. /corporate-action-explainer
4. Spot-check one cited page
```

More: **[documentation/quickstart.md](./documentation/quickstart.md)**.

---

## How it works

1. **Gate** — refuse news blogs and wrong document types.
2. **Read** — only the attached / official source.
3. **Cite** — page or paragraph; label calculations.
4. **Surface risk first.**
5. **No verdict** — educational disclaimer last.

Deep dive: [how-it-works.md](./documentation/how-it-works.md) · [when-to-use.md](./documentation/when-to-use.md) · [the-standard.md](./documentation/the-standard.md)

---

## The standard

1. **Source first** — official document only. No figures from memory.
2. **Cited** — page or paragraph on every number.
3. **Weak points first** — flags and status before the story.
4. **No verdict** — no buy / sell / subscribe / tender / switch; no price targets.
5. **Plain words** — each term explained once, in time order.
6. **Check, not error** — mismatches wait for a human page read.

---

## Sibling skills

Same standard, separate repos (install only what you need):

| Skill | Repo |
|---|---|
| [IPO Breakdown](https://github.com/VitruvianBrain/ipo-breakdown) | `ipo-breakdown` |
| [SEBI Order Decoder](https://github.com/VitruvianBrain/sebi-order-decoder) | `sebi-order-decoder` |
| [Earnings Promise Tracker](https://github.com/VitruvianBrain/earnings-promise-tracker) | `earnings-promise-tracker` |
| [Annual Report Red Flags](https://github.com/VitruvianBrain/annual-report-red-flags) | `annual-report-red-flags` |
| [MF Factsheet Reader](https://github.com/VitruvianBrain/mf-factsheet-reader) | `mf-factsheet-reader` |

---

## Disclaimer

See [DISCLAIMER.md](./DISCLAIMER.md). Education only. Not investment, tax or legal advice. Not research recommendations or investment advice under the SEBI (Research Analysts) or (Investment Advisers) Regulations. Author is not a SEBI-registered RA or IA. Personal project — not related to any employer.

## License

MIT — see [LICENSE](./LICENSE).

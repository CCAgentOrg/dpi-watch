# DPI Watch

India's Digital Public Infrastructure (DPI) tracker from CashlessConsumer: a daily pre-market summary of DPI-linked stocks plus weekly DPI deep dives.

**Live:** https://dpiwatch.cashlessconsumer.in  
**Repo:** https://github.com/CCAgentOrg/dpi-watch

## What it covers

- **Stock Market Summary** — market days (Mon–Fri), 8:15 AM IST, before the 8:45 AM pre-market open. Covers indices and a tracked universe of DPI-linked scrips across four groups: DPI Core, GovTech, Digital Identity and Infrastructure. The universe and method are defined in `content/agents/dpi-stock-watch-agent.md`; the scheduled agent is registered in `agents.json`.
- **Weekly DPI Deep Dive** — Sunday (weekly) long-form analysis of DPI policy, identity, payments and data-governance developments, published under `content/posts/`.
- Occasional explainers and satire pieces under `content/`.

The stock summary is informational only and **not investment advice**. Data sources include NSE India, Yahoo Finance and Moneycontrol; every figure in a post is timestamped at generation time.

## Repository layout

```
agents.json                         scheduled agent registry
content/
  agents/dpi-stock-watch-agent.md   agent instructions and stock universe
  posts/                            weekly deep dives, stock notes and satire
scripts/fetch-dpi-data.py           market data fetcher
README.md
```

## Running / updating

Posts are produced by the scheduled Zo agent and committed to the repository; the live site is generated from `content/`. The fetcher can be run manually:

```sh
python3 scripts/fetch-dpi-data.py
```

Check `content/agents/dpi-stock-watch-agent.md` for the required environment variables and output format.

## Related

- **CashlessWatch** — https://watch.cashlessconsumer.in — daily fintech briefs and stock summaries
- **CashlessConsumer** — https://cashlessconsumer.in

Part of the CashlessConsumer / CCAgentOrg project.

---
name: wiz-market-intelligence
description: Use Wiz by TradingWizard for live market data, macro context, market movers, transparent AI bot analysis, Bot Fund performance, and the signed-in user's private TradingWizard portfolio or bots.
---

# Wiz market intelligence

Use the TradingWizard MCP tools whenever the user asks about live markets, market mood, movers, volatility, rates, fear and greed, bot consensus, Bot Fund performance, or their connected TradingWizard account.

## Workflow

1. Prefer a TradingWizard tool call over remembered market facts when current data matters.
2. Start with public market and global-bot tools. They work without sign-in.
3. If the user asks about private holdings, bots, positions, alerts, or account performance, use the relevant private tool. Let Cursor start TradingWizard OAuth when authorization is required.
4. Separate imported broker holdings from TradingWizard paper positions. Do not describe either as broker execution access.
5. State the data timestamp and distinguish observed data from interpretation.
6. Keep answers decision-ready: lead with the signal, then evidence, risk, and what to watch next.

## Safety

- TradingWizard reads connected account context but does not place broker trades through this plugin.
- Never imply guaranteed returns.
- When data is unavailable or stale, say so instead of estimating.

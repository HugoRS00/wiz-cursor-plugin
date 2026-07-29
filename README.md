# Wiz by TradingWizard for Cursor

Bring live market intelligence and transparent AI trading-bot context into Cursor through one install.

## What Cursor gets

- Live market snapshots, movers, volatility, rates, and fear and greed context
- Market Track events and macro context
- Public TradingWizard bot reads, consensus, and Bot Fund performance
- Optional TradingWizard OAuth for private holdings, bots, positions, alerts, and account tools
- A focused skill that helps Cursor turn tool output into clear signals, evidence, risks, and watch items

Public tools work without an account. Private capabilities follow the connected TradingWizard account's Free, Pro, or Ultimate access.

## Install

Once approved in the Cursor Marketplace, search for **Wiz by TradingWizard** or run:

```text
/add-plugin wiz-by-tradingwizard
```

Until marketplace approval, add the hosted MCP server manually in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tradingwizard": {
      "url": "https://www.tradingwizard.ai/api/mcp"
    }
  }
}
```

## Privacy and auth

TradingWizard OAuth is requested only for private account capabilities. Public market tools do not require sign-in. Uploaded portfolio screenshots and files are parsed for confirmation and are not stored; only holdings the user explicitly confirms are saved to their TradingWizard account.

- Product: https://www.tradingwizard.ai/mcp?client=cursor
- Privacy: https://www.tradingwizard.ai/policy
- Terms: https://www.tradingwizard.ai/terms
- Support: hi@tradingwizard.ai

## License

MIT

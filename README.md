# Pinpoint for Claude and ChatGPT

## Claude listing description

Create and edit construction estimates in Pinpoint. Use past bids to explore local markets, see which contractors bid against your company, and track your company's win rate. If your app can read PDFs, it can use quantities listed in a bid form. Importing an Excel workbook requires an app that can transfer the file to Pinpoint.

## ChatGPT listing description

Create and edit construction estimates in Pinpoint. Use past bids to explore local markets, see which contractors bid against your company, and track your company's win rate. If your app can read PDFs, it can use quantities listed in a bid form. Importing an Excel workbook requires an app that can transfer the file to Pinpoint. Requires an active Pinpoint Analytics subscription. Your permissions, licensed data, and usage limits apply. Contact sales@pinpointanalytics.ai to subscribe.

The [Claude package](plugins/pinpoint) includes skills for bid analysis and estimating. The [ChatGPT package](plugins/pinpoint-chatgpt) includes the estimate skill and the app listing and review prompts. Both connect to your Pinpoint account.

## Install in Claude Code

You need access to this private GitHub repository to install from the marketplace.

Run these commands inside Claude Code:

```text
/plugin marketplace add PinPoint-Analytics/pinpoint-mcp
/plugin install pinpoint@pinpoint-analytics
/reload-plugins
```

Open `/mcp`, select the Pinpoint server and authenticate. Sign in to Pinpoint, check the company and approve the requested access. Claude discovers the public OAuth registration endpoint. Each user signs in with their own account.

## Connect from Claude web or Desktop

For a custom connector, enter the name **Pinpoint** and this server URL:

```text
https://api.pinpointanalytics.ai/api/v2/mcp
```

Choose automatic OAuth client registration if a registration option appears. Your workspace administrator may need to enable custom connectors. A standalone connector provides the server tools. The plugin also bundles skills for bid analysis and estimating.

## Try it

- “Check my Pinpoint account and tell me what I can do.”
- “How did my company do on Kentucky bids in 2025, and who bid against us?”
- “Show my recent estimates.”
- “Show me the quantity and unit price of the hauling item in my estimate. I want to review them before making a change.”

Use `/pinpoint:bid-analysis` or `/pinpoint:estimate` to invoke a bundled skill directly in Claude Code. Production data and permissions come from [Pinpoint](https://app.pinpointanalytics.ai).

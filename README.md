# Pinpoint for Claude

Connect Claude to your Pinpoint account to analyze construction bids and prepare estimates. You need access to this private GitHub repository to install from the marketplace, and a Pinpoint account with the appropriate company permissions to use the tools.

## Install in Claude Code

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
- “How many New Jersey bid projects had more than four bidders in 2025?”
- “Show my recent estimates.”
- “Read this bid form and specification. Prepare the estimate items and show me the proposed changes before saving.”

Use `/pinpoint:bid-analysis` or `/pinpoint:estimate` to invoke a bundled skill directly in Claude Code. Production data and permissions come from [Pinpoint](https://app.pinpointanalytics.ai).

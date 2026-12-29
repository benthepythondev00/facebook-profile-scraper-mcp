# ChatGPT setup for Facebook Profile Scraper: Public Profiles, Pages & 17 More Sources

Open Settings -> Connectors -> Advanced -> Developer mode -> Create connector.

- Name: `facebook-profile-scraper-mcp`
- MCP server URL: `https://facebook-profile-scraper-mcp.mcpize.run/mcp`
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY` when custom headers are available
- Key: https://mcpize.com/mcp/facebook-profile-scraper-mcp

For the OpenAI Responses API, copy `configs/chatgpt-responses-api.json` into the request `tools` array and replace `YOUR_MCPIZE_API_KEY`. Keyless x402 pay-per-call is $0.01 USDC on Base per call.

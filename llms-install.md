# Facebook Profile Scraper: Public Profiles, Pages & 17 More Sources install guide for AI agents

- Server: Facebook Profile Scraper: Public Profiles, Pages & 17 More Sources (`facebook-profile-scraper-mcp`)
- MCP endpoint: https://facebook-profile-scraper-mcp.mcpize.run/mcp (Streamable HTTP)
- Auth header: Authorization: Bearer YOUR_MCPIZE_API_KEY
- Get a key or pay per call with x402 ($0.01 USDC on Base): https://mcpize.com/mcp/facebook-profile-scraper-mcp
- Plans: Free $0 (50 calls/month); Pro $9/month (491 calls/month); Business $29/month (1,584 calls/month)
- Tools (20): check_facebook_profile_activity, get_douyin_videos, get_facebook_page_contacts, get_facebook_page_posts, get_facebook_profiles, get_instagram_highlights, get_instagram_profiles, get_instagram_reel_transcripts, get_tiktok_profile_videos, get_tiktok_profiles, get_tiktok_trending_videos, get_tiktok_videos, search_businesses_for_sale, search_etsy_listings, search_expired_domains, search_furnished_finder_rentals, search_github_repositories, search_gleif_companies, search_tiktok_ads, search_upwork_jobs

## Client setup

Claude Code:

```bash
claude mcp add --transport http facebook-profile-scraper-mcp https://facebook-profile-scraper-mcp.mcpize.run/mcp --header "Authorization: Bearer YOUR_MCPIZE_API_KEY"
```

Cursor: copy configs/cursor.mcp.json to ~/.cursor/mcp.json or .cursor/mcp.json.

VS Code: copy configs/vscode.mcp.json to .vscode/mcp.json.

ChatGPT: add the MCP server URL in Settings -> Connectors -> Developer mode, or use configs/chatgpt-responses-api.json with the OpenAI Responses API.

## First call

Ask: "Check recent posting activity for Facebook page 4"

Full tool schemas: tools.json. Sample real output: examples/sample-output.json. Glama connector: https://glama.ai/mcp/connectors/io.github.benthepythondev00/facebook-profile-scraper-mcp.

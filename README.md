# Facebook Profile Scraper MCP: 20 Public Data Tools, No Login

Read public Facebook profiles and Pages plus 17 more public sources for AI agents: exact followers, bio, email, phone, address, Page posts, Instagram profiles with bio emails, related accounts and latest-post engagement, highlights and Reel transcripts, TikTok profiles, videos, Explore trending by country and 21 categories, no TikTok login, ads and profile videos, GitHub repositories, Etsy listings, Upwork jobs by keyword or search URL with client spend, filters and no Upwork login, Furnished Finder rentals, Douyin videos, BusinessesForSale listings, expired domains and GLEIF LEI records. 20 read-only tools, JSON rows, no source login.

Facebook Profile Scraper MCP gives AI agents 20 read-only tools across public profiles, Pages, posts, videos, ads, marketplaces and company records. Every tool runs one benthepythondev Apify Actor on our account and returns JSON rows. No Facebook, Instagram, TikTok, GitHub, Etsy, Upwork, Furnished Finder, Douyin or GLEIF login, cookie or API key is needed on your side. **Sample compact JSON output** (`get_facebook_profiles`, `profiles: ["https://www.facebook.com/zuck"]`, real run 2026-12-05)

- MCPize listing and API key: https://mcpize.com/mcp/facebook-profile-scraper-mcp
- MCP endpoint: `https://facebook-profile-scraper-mcp.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`, or keyless x402 pay-per-call at $0.01 USDC on Base per call
- Plans: Free $0 (50 calls/month); Pro $9/month (491 calls/month); Business $29/month (1,584 calls/month)
- Tools: 20 read-only tools; full live input schemas and examples in [tools.json](tools.json)
- Sample output: [examples/sample-output.json](examples/sample-output.json)
- Glama connector: https://glama.ai/mcp/connectors/io.github.benthepythondev00/facebook-profile-scraper-mcp
- License: MIT (see [LICENSE](LICENSE)); last updated 2026-12-29
- Support: open an issue at https://github.com/benthepythondev00/facebook-profile-scraper-mcp/issues or email benthepythondev0@gmail.com; privacy: https://mcpize.com/privacy; terms: https://mcpize.com/terms

## One-command client setup

### Claude Code

```bash
claude mcp add --transport http facebook-profile-scraper-mcp https://facebook-profile-scraper-mcp.mcpize.run/mcp --header "Authorization: Bearer YOUR_MCPIZE_API_KEY"
```

### Cursor

Copy `configs/cursor.mcp.json` into `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "facebook-profile-scraper-mcp": {
      "url": "https://facebook-profile-scraper-mcp.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

### VS Code

Copy `configs/vscode.mcp.json` into `.vscode/mcp.json`:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "mcpize-api-key",
      "description": "MCPize API key for Facebook Profile Scraper: Public Profiles, Pages & 17 More Sources",
      "password": true
    }
  ],
  "servers": {
    "facebook-profile-scraper-mcp": {
      "type": "http",
      "url": "https://facebook-profile-scraper-mcp.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${input:mcpize-api-key}"
      }
    }
  }
}
```

### ChatGPT

In ChatGPT Settings -> Connectors -> Advanced -> Developer mode, create a connector with MCP server URL `https://facebook-profile-scraper-mcp.mcpize.run/mcp` and the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header when custom headers are available. The Responses API object is in [configs/chatgpt-responses-api.json](configs/chatgpt-responses-api.json) and full steps are in [configs/chatgpt.md](configs/chatgpt.md).

## What can you ask?

- "Check recent posting activity for Facebook page 4"
- "Get details for this specific Douyin video"
- "Find contact info for the official NASA Facebook page"
- "Get the latest 3 posts from NASA's Facebook page"
- "Get profile details for Mark Zuckerberg and NASA"

## Tools

| Tool | What it returns |
|---|---|
| `check_facebook_profile_activity` | Check audience size and latest posting activity for 1-10 public Facebook profiles or Pages without login. profiles: 1-10 Facebook profile/Page URLs, usernames, or numeric IDs including short IDs like "4". max_items... |
| `get_douyin_videos` | Get Douyin videos by link, share message or id with a no-watermark MP4 link, caption, hashtags and stats (5-30 s). |
| `get_facebook_page_contacts` | Extract compact lead-enrichment contact fields from 1-10 public Facebook Pages or profiles without login. profiles: 1-10 Facebook Page/profile URLs, usernames, or numeric IDs including short IDs like "4". max_items... |
| `get_facebook_page_posts` | Get public Facebook Page or profile posts with text, date, reactions, comments, shares and media links (10-40 s). |
| `get_facebook_profiles` | Fetch full public Facebook profile or Page records for 1-10 URLs, usernames, or numeric IDs including short IDs like "4" without login. profiles: 1-10 Facebook profile/Page links, usernames, or numeric IDs, e.g.... |
| `get_instagram_highlights` | Get public Instagram story highlights with every story's media, date, links and mentions (5-30 s). |
| `get_instagram_profiles` | Get public Instagram profiles with followers, bio, bio emails and phones, real bio link destinations, business category, related accounts and optional latest-post engagement (3-20 s). |
| `get_instagram_reel_transcripts` | Transcribe the spoken text of public Instagram Reels by username or Reel link, with timings and language (20-90 s). |
| `get_tiktok_profile_videos` | Get all public videos of TikTok profiles from newest back to the first post, with views, likes, shares and hashtags (5-45 s). |
| `get_tiktok_profiles` | Get exact followers, likes, bio, bio link and recent videos for public TikTok profiles (5-30 s). |
| `get_tiktok_trending_videos` | Get trending TikTok videos from the Explore feed by country and category, no TikTok login or cookies required (5-30 s). |
| `get_tiktok_videos` | Get TikTok profile videos or single video posts with exact stats, dates, author bio and optional transcript or comments (5-30 s). |
| `search_businesses_for_sale` | Search BusinessesForSale.com acquisition listings with asking price, revenue, cash flow and location (5-30 s). |
| `search_etsy_listings` | Search Etsy listings by keyword, listing link or shop with price, tags, photos, favorites and shop sales (5-30 s). |
| `search_expired_domains` | Search ExpiredDomains.net deleted and expired domains with backlinks, pop, archive age and drop data (3-20 s). |
| `search_furnished_finder_rentals` | Search US monthly furnished rentals on Furnished Finder with rent, beds, baths, availability and host details (10-60 s). |
| `search_github_repositories` | Search GitHub repositories or fetch exact repositories, with stars, language mix, topics and README text (2-20 s). |
| `search_gleif_companies` | Search the GLEIF global LEI registry for companies by name or LEI code, with status, jurisdiction and addresses (2-15 s). |
| `search_tiktok_ads` | Search the TikTok Ad Library for competitor ads by advertiser, keyword or ad link, with dates and reach (5-30 s). |
| `search_upwork_jobs` | Search public Upwork jobs with budget or hourly range, skills, proposals and client spending history, no Upwork login or cookies (10-40 s). |

Full input schemas, example arguments and example prompts for all 20 tools are in [tools.json](tools.json).

## Sample JSON output

`get_facebook_profiles` (MCPize listing long description (https://mcpize.com/mcp/facebook-profile-scraper-mcp), read 2026-12-29, 2026-12-05):

```json
{
  "profileId": "4",
  "pageId": "111895498378878",
  "url": "https://www.facebook.com/zuck",
  "username": "zuck",
  "name": "Mark Zuckerberg",
  "profileType": "profile",
  "accountType": "Profile · Public figure",
  "category": "Public figure",
  "verified": true,
  "bio": "Bringing the world closer together.",
  "followers": 121487993,
  "talkingAbout": 965837,
  "work": [
    "Founder and CEO at Meta",
    "Works at Biohub"
  ],
  "education": [
    "Studied Computer Science and Psychology at Harvard University"
  ],
  "currentCity": "Palo Alto, California",
  "postsVisible": true,
  "latestPostAt": "2026-11-18T19:12:04+00:00"
}
```

## Plans

| Plan | Price | Included calls |
|---|---|---|
| Free | $0 | 50 calls/month |
| Pro | $9/month | 491 calls/month |
| Business | $29/month | 1,584 calls/month |
| x402 | $0.01 USDC per call on Base | Keyless pay as you go |

## Links and limits

- [MCPize listing and API key](https://mcpize.com/mcp/facebook-profile-scraper-mcp)
- [Glama connector](https://glama.ai/mcp/connectors/io.github.benthepythondev00/facebook-profile-scraper-mcp)
- [Privacy policy](https://mcpize.com/privacy)
- [Terms](https://mcpize.com/terms)
- Every tool is read-only and returns JSON. Per-tool input fields and hard caps are declared in tools.json; the MCPize listing documents source coverage and limits.
- This repository is an independent companion for the hosted server at the MCPize endpoint above. It is not affiliated with or endorsed by the data sources the server reads.

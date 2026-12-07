# HenryCrawl Jobs MCP: LinkedIn & Indeed

LinkedIn and Indeed job postings as JSON for your AI agent: exact post date, salary min/max, no login.

**For:** Recruiters, HR-tech and labour-market analysts.
**2 tools**, pay per result (no subscription), callable from Claude, ChatGPT, Cursor or any MCP client.

| Tool | Price |
|---|---|
| [LinkedIn Jobs Scraper - Exact Post Date, No Browser Needed](https://apify.com/henrycrawl/linkedin-jobs-scraper) | $0.0015 per row ($1.50 per 1,000) |
| [Indeed Jobs Scraper - Salary, Company Rating & Post Date](https://apify.com/henrycrawl/indeed-jobs-scraper) | $0.001 per row ($1 per 1,000) |


**Ready-made example (open, change the input, run):**
- [LinkedIn remote jobs posted in the last 24 hours, by keyword](https://apify.com/henrycrawl/linkedin-jobs-scraper/examples/linkedin-remote-jobs-last-24h)

## Remote MCP server for the whole bundle
Remote URL (Claude "Add custom connector", Cursor, any MCP client):

```
https://mcp.apify.com/?tools=henrycrawl/linkedin-jobs-scraper,henrycrawl/indeed-jobs-scraper
```

Claude Desktop (`claude_desktop_config.json`), using your own Apify token: each call is billed to your Apify account at the prices above.

```json
{
  "mcpServers": {
    "henrycrawl-tuyen-dung": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?tools=henrycrawl/linkedin-jobs-scraper,henrycrawl/indeed-jobs-scraper",
        "--header",
        "Authorization:Bearer ${APIFY_TOKEN}"
      ],
      "env": {
        "APIFY_TOKEN": "<your Apify API token>"
      }
    }
  }
}
```


## Key features
- LinkedIn job search by keyword + location with exact posting date
- Indeed salaries parsed into min / max / period numbers
- No LinkedIn login or cookies needed
- Pay per result: $1.50 / 1,000 LinkedIn jobs, $1 / 1,000 Indeed jobs

## Example uses
- Ask Claude: 'list every data-engineer job posted in Berlin this week and chart the salary ranges'
- Track hiring activity of competitor companies for sales or market research

## FAQ
**How am I billed?**
Each tool call runs an Apify actor on your own Apify account; you pay per row returned ($1.50 per 1,000 LinkedIn jobs, $1 per 1,000 Indeed jobs). No subscription.

**Do I need a LinkedIn account?**
No. The LinkedIn tool reads public job listings without login or cookies.

**Is there free usage?** New Apify accounts get monthly free platform credit, enough to try every tool.

---
Built and maintained by **HenryCrawl** ([Apify Store](https://apify.com/henrycrawl)). Issues and feature requests: open a GitHub issue here.

# IB Mentors MCP: install for Cline and other agents

IB Mentors is a remote MCP server. There is nothing to clone, build or install, and no API key.

Add this to the Cline MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "ibmentors": {
      "url": "https://ib-mentors.com/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

Tools (all read-only except send_enquiry, which needs the user to confirm the text): `get_overview`, `get_courses`, `get_course`, `get_mentors`, `get_blog_posts`, `get_blog_post`, `get_faqs`, `get_contact`, `send_enquiry`.

Check it works: ask "What IB courses does IB Mentors offer in Japan, and how much do they cost?"

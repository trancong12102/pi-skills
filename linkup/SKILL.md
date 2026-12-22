---
name: linkup
description: Web search with sourced answers, and page content, from the Linkup API. Use when an answer needs current information from the web.
---

# Linkup

Use the API, not the Linkup MCP server:

```bash
curl -s https://api.linkup.so/v1/search \
  -H "Authorization: Bearer $LINKUP_API_KEY" -H "Content-Type: application/json" \
  -d '{"q": "QUERY", "depth": "standard", "outputType": "sourcedAnswer"}'
curl -s https://api.linkup.so/v1/fetch \
  -H "Authorization: Bearer $LINKUP_API_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/article", "renderJs": false}'
```

`depth` is also `deep`, for research across many sources; `outputType` is also `searchResults`. Search takes `includeDomains`, `excludeDomains` and `maxResults`.

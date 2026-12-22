---
name: context7
description: Current documentation and code examples for a library or framework, from the Context7 API. Use when an API may have changed since training or you are unsure of its usage.
---

# Context7

```bash
curl -s -H "Authorization: Bearer $CONTEXT7_API_KEY" \
  "https://context7.com/api/v2/libs/search?libraryName=nextjs&query=routing"   # gives the library id
curl -s -H "Authorization: Bearer $CONTEXT7_API_KEY" \
  "https://context7.com/api/v2/context?libraryId=/vercel/next.js&query=app+router&type=txt"
```

The first search result is sometimes the wrong library: check its title. `query` ranks the results, so make it specific.

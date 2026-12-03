# YouTube Transcript & Chapters -> Semantic RAG Chunker API

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-FF9900?style=for-the-badge&logo=apify&logoColor=white)](https://apify.com/viktornovakuae/youtube-transcript-rag-chunker?fpr=1q038u)
[![MCP Ready](https://img.shields.io/badge/MCP-Ready-38BDF8?style=for-the-badge)](https://mcp.apify.com/?tools=viktornovakuae/youtube-transcript-rag-chunker)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

Turn any YouTube video into **LLM-ready 60-second semantic Markdown chunks** with clickable `?t=Ns` citation links, video chapters, and extracted sponsor/resource URLs — ready for Pinecone, Qdrant, Supabase pgvector, LangChain, and n8n.

## Quick Start (Python)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")
run = client.actor("viktornovakuae/youtube-transcript-rag-chunker").call(run_input={
    "videoUrlsOrIds": ["https://www.youtube.com/watch?v=aircAruvnKk"],
    "chunkDurationSeconds": 60,
    "preferredLanguages": ["en"]
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Quick Start (MCP for Claude / Cursor)
```json
{
  "mcpServers": {
    "youtube-rag": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=viktornovakuae/youtube-transcript-rag-chunker"
    }
  }
}
```

## Related Workflows & Docs
- **Run live in browser (Free demo included):** https://apify.com/viktornovakuae/youtube-transcript-rag-chunker?fpr=1q038u
- **n8n & Make.com Templates:** https://github.com/Viktornovakuae/apify-b2b-ai-n8n-actors
- **Tutorial:** https://dev.to/viktornovakuae/how-to-feed-clean-youtube-transcripts-live-b2b-data-into-ai-agents-mcp-n8n-apify-5662

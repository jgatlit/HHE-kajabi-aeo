# HHE SEO-AEO Pipeline — Claude Desktop MCP

Connect Claude Desktop (or any MCP client) to the Holistic Health Educators content generation pipeline. Generates SEO-optimized and AEO-ready pages using RAG-powered brand voice and Gemini AI.

**Zero install.** Just add the config snippet and go.

## Setup

1. Open Claude Desktop → **Settings** → **Developer** → **Edit Config**
2. Add inside `"mcpServers"`:

```json
"seo-aeo-pipeline": {
  "command": "npx",
  "args": ["-y", "mcp-remote@latest", "https://hhe-kajabi.chem.dev/seo-aeo/mcp"]
}
```

3. Save → Restart Claude Desktop
4. Verify `seo-aeo-pipeline` shows connected (green) in the MCP panel

**Requirements:** Node.js 18+ (for `npx`). Nothing else.

## Tools (13)

| Tool | Description |
|------|-------------|
| `list_topics` | List topics in the queue, filter by status |
| `create_topic` | Add a topic (program / comparison / alternatives / career / accreditation) |
| `bulk_create_topics` | Add multiple topics at once |
| `update_topic` | Change topic metadata, status, or priority |
| `delete_topic` | Soft-delete a topic |
| `generate_page` | Start async generation (RAG → Gemini Flash draft → Gemini Pro QA) |
| `get_run_status` | Poll generation progress until done |
| `get_page` | Get page metadata + QA score |
| `preview_page` | Get full draft HTML |
| `approve_page` | Approve a page (AEO score >= 75) |
| `reject_page` | Reject → returns topic to pending for regen |
| `check_rag_health` | Verify RAG knowledge base is connected |
| `query_rag` | Search Karen Hurd's brand-voice knowledge base |

## Resources (5)

Read these for context on the pipeline architecture and usage:

| Resource | URI |
|----------|-----|
| API Reference | `seo-aeo://docs/api-reference` |
| Architecture | `seo-aeo://docs/architecture` |
| RAG Connection | `seo-aeo://docs/rag-connection` |
| Skill Instructions | `seo-aeo://docs/skill-instructions` |
| QA Scoring | `seo-aeo://docs/qa-scoring` |

## Example Prompts

**Check system health:**
> Use the seo-aeo-pipeline tools to check RAG health and list all topics.

**Generate content:**
> Create a topic for "holistic nutrition certification" as a program page, then generate it. Poll until done and show me the QA results.

**Batch load:**
> Bulk create these comparison topics: "holistic nutrition vs dietetics", "naturopathy vs conventional medicine", "herbalism vs pharmacology"

**Review draft:**
> List topics with status draft. Preview the first one and tell me if the AEO score passes 75.

**Research brand voice:**
> Query the RAG knowledge base for "gut health protocol" and summarize Karen Hurd's approach.

## How It Works

```
Claude Desktop
  → npx mcp-remote (stdio↔HTTP bridge, auto-installed)
    → https://hhe-kajabi.chem.dev/seo-aeo/mcp (Streamable HTTP MCP)
      → Cloudflare Worker API
        → D1 (topics, pages, runs)
        → R2 (draft HTML)
        → Gemini Flash (content generation)
        → Gemini Pro (QA scoring)
        → proxy-chat RAG (Karen Hurd brand voice from ChromaDB)
```

## Content Pipeline

```
Topic (pending) → RAG retrieval → Gemini Flash draft → Gemini Pro QA scoring → Draft review → Approve/Reject
```

### Page Types

| Type | Purpose |
|------|---------|
| `program` | Course overview, curriculum, outcomes, enrollment CTA |
| `comparison` | Feature table, pros/cons, recommendation |
| `alternatives` | Top alternatives list, why-us differentiation |
| `career` | Career path, requirements, salary, how-to-start |
| `accreditation` | Accreditation details, standards, credibility |

### QA Gates

**Binary (all must pass):**
- Exactly 1 H1 tag
- At least 2 H2 tags
- Meta description 120-160 characters
- At least 3 FAQ pairs
- No banned health claims

**Scored (weighted, 0-100):**
- Brand voice alignment: 30%
- Content depth: 20%
- Internal links: 15%
- BLUF intro: 15%
- Schema markup: 10%
- CTA presence: 10%

**Pass threshold:** AEO score >= 75

## Dashboard

Live dashboard at: [hhe-kajabi.chem.dev/seo-aeo/dashboard](https://hhe-kajabi.chem.dev/seo-aeo/dashboard)

## License

MIT

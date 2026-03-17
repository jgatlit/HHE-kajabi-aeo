# SEO-AEO Content Generation Pipeline

MCP server for orchestrating SEO/AEO content generation for Holistic Health Educators.

## Quick Start

Add to Claude Desktop config (`Settings → Developer → Edit Config`):

```json
"seo-aeo-pipeline": {
  "command": "npx",
  "args": ["-y", "mcp-remote@latest", "https://hhe-kajabi.chem.dev/seo-aeo/mcp"]
}
```

No repo clone or local dependencies needed. Just Node.js 18+.

## Available Tools (13)

| Tool | Description |
|------|-------------|
| `list_topics` | List topics in queue, filter by status |
| `create_topic` | Add topic (program/comparison/alternatives/career/accreditation) |
| `bulk_create_topics` | Add multiple topics at once |
| `update_topic` | Update topic metadata or status |
| `delete_topic` | Soft-delete a topic |
| `generate_page` | Start async generation (returns run_id) |
| `get_run_status` | Poll generation progress (started → scoring → done) |
| `get_page` | Get page metadata + QA results |
| `preview_page` | Get full draft HTML |
| `approve_page` | Approve page (AEO >= 75) |
| `reject_page` | Reject → topic returns to pending |
| `check_rag_health` | Verify RAG knowledge base connection |
| `query_rag` | Query Karen Hurd brand-voice knowledge base |

## Available Resources (5)

| Resource | URI |
|----------|-----|
| API Reference | `seo-aeo://docs/api-reference` |
| Architecture | `seo-aeo://docs/architecture` |
| RAG Connection | `seo-aeo://docs/rag-connection` |
| Skill Instructions | `seo-aeo://docs/skill-instructions` |
| QA Scoring | `seo-aeo://docs/qa-scoring` |

## Orchestration Workflow

1. **Check RAG health** → `check_rag_health`
2. **Create or find a topic** → `create_topic` or `list_topics` with status=pending
3. **Generate** → `generate_page` (returns run_id, 409 if already running)
4. **Poll** → `get_run_status` every 5s until done or error
5. **Review** → `get_page` for QA score, `preview_page` for HTML
6. **Decide** → AEO >= 75 + all gates pass → `approve_page`, otherwise `reject_page`

## QA Gates

- **Binary gates** (all must pass): H1 count = 1, H2 >= 2, meta desc 120-160 chars, FAQ >= 3 pairs, no compliance flags
- **Scored checks** (0-100): internal links (15%), BLUF intro (15%), schema (10%), CTA (10%), content depth (20%), brand voice (30%)
- **Pass threshold**: AEO score >= 75

## Page Types

- **program** — Course overview, curriculum, outcomes, enrollment CTA
- **comparison** — Feature table, pros/cons, recommendation
- **alternatives** — Top alternatives list, why-us differentiation
- **career** — Career path, requirements, salary, how-to-start
- **accreditation** — Accreditation details, standards, credibility

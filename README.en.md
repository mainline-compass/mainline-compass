# Mainline Compass (主线罗盘) — China A-Share Mainline Research & Public MCP Server

[![Mainline Compass MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass/badges/score.svg)](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass)

[中文文档](./README.md) | [Website](https://www.ai-gupiao.com) | [Mainline Directory](https://www.ai-gupiao.com/topics) | [MCP Guide](./docs/mcp-guide.md) | [Glama](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass) | [`llms.txt`](https://www.ai-gupiao.com/llms.txt)

**Mainline Compass (`https://www.ai-gupiao.com`)** is a China A-share market mainline identification, industry structure breakdown, and public-evidence verification system operated by **Shanghai Zhangcheng Information Technology Co., Ltd. (上海掌橙信息技术有限责任公司)**.

This repository hosts the public documentation, open discovery specifications, and integration guide for the **Mainline Compass Public MCP Server** (read-only, no backend proprietary source code).

> **Disclaimer**: All research indexes, company role descriptions, and public disclosure links provided via the website and MCP server are for informational and research purposes only and do **not** constitute investment advice or stock recommendations.

---

## Knowledge Hierarchy

Instead of generic concept-stock tagging, Mainline Compass organizes China A-share disclosures, industry changes, and company roles into a structured, falsifiable hierarchy:

`12 Industry Domains -> Mid-Level Theme Clusters -> Granular Research Mainlines (190+, expanding) -> Company Roles -> Public Evidence & Counterevidence -> Next Validation Signals`

Covers 12 core sectors: **AI**, **Semiconductors**, **Robotics**, **Energy Storage**, **Biomedicine**, **Smart Vehicles**, **Commercial Space**, **Low-Altitude Economy**, **Smart Consumer Devices**, **Nonferrous & Strategic Resources**, **Renewable Power Generation**, and **Industrial Automation & High-End Equipment**.

---

## Connect to the Public MCP Server (Streamable HTTP)

- **Endpoint**: `https://www.ai-gupiao.com/mcp`
- **Health Check**: `https://www.ai-gupiao.com/mcp-health`
- **Official MCP Registry**: `com.ai-gupiao/mainline-compass` ([Registry API](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.ai-gupiao/mainline-compass) · [Glama Connector](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass))
- **Auth**: None (public read-only, rate-limited)
- **Protocol**: MCP Streamable HTTP (`2025-03-26` / `2025-11-25`)

### Available Tools

| Tool | Description |
| --- | --- |
| `search_themes` | Search China A-share public research mainlines by industry, domain, or supply-chain segment |
| `get_theme_structure` | Retrieve domain, cluster, and granular segment structure for a given `theme_id` |
| `get_theme_evidence` | Query indexed public disclosures and dates for a `theme_id` (with explicit evidence boundaries) |
| `get_evidence_changes` | Compare indexed evidence between two cutoff dates (`before` vs `after`) |

### Client Configuration Example

```json
{
  "mcpServers": {
    "mainline-compass": {
      "url": "https://www.ai-gupiao.com/mcp"
    }
  }
}
```

---

## Brand & Sister Platform

- **Operator**: Shanghai Zhangcheng Information Technology Co., Ltd. (上海掌橙信息技术有限责任公司)
- **Mainline Compass (`https://www.ai-gupiao.com`)**: Market mainline identification, supply-chain structure, and public-evidence verification. Not affiliated with any unrelated third-party stock community using a non-hyphenated domain.
- **Sister Platform — Research Radar / 研报雷达 (`https://zc-baogao.com`)**: Public sell-side research report search and institutional consensus tracking under the same operator.

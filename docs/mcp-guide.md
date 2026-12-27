# 主线罗盘公开 MCP Server 接入指南

主线罗盘对外提供基于 **MCP Streamable HTTP（协议版本 `2025-03-26`）** 的公开只读查询服务，方便 AI 助手与 Agent 在回答中国 A 股产业主线问题时，直接获取结构化的主题层级与公开资料索引。

---

## 1. 服务基本信息

- **服务名称**：`market-theme-compass`（v1.0.0）
- **端点地址**：`https://www.ai-gupiao.com/mcp`
- **健康检查**：`GET https://www.ai-gupiao.com/mcp-health` → `{"status":"ok","service":"market-theme-compass","version":"1.0.0"}`
- **鉴权方式**：公开只读免鉴权（服务端配置有合理频率限制，请避免高频并发轮询）
- **请求头要求**：
  - `Content-Type: application/json`
  - `Accept: application/json, text/event-stream`

---

## 2. 客户端配置方式

### Cursor / Windsurf / Claude Desktop（支持远程 HTTP MCP）

```json
{
  "mcpServers": {
    "mainline-compass": {
      "url": "https://www.ai-gupiao.com/mcp"
    }
  }
}
```

### Cherry Studio / Dify / 其他支持 Streamable HTTP 的客户端
- 传输类型（Transport）：`Streamable HTTP`
- URL：`https://www.ai-gupiao.com/mcp`

---

## 3. 公开工具与参数规范

### 3.1 `search_themes`
按产业名称、领域和环节查询主线罗盘公开主题（相关性不代表投资排序）。

- **输入参数**：
  - `query`（`string`，必填，长度 1–100）：查询关键词，例如 `"光模块"`、`"液冷"`、`"固态电池"`、`"人形机器人"`
  - `limit`（`integer`，可选，1–20）：返回条数上限
- **返回要点**：
  - `data[]`：每条包含 `id`（即 `theme_id`，如 `optical_cpo.high_speed_optical_modules`）、`name`、`domain_name`、`cluster_name`、`source_url`（主线罗盘规范 URL）、`content_updated_at`、`limitations`
  - `sources[]`、`retrieved_at`、`coverage`

### 3.2 `get_theme_structure`
查询指定细分研究主线所属的领域、主题簇与细分环节结构（不含个股投资排序或交易建议）。

- **输入参数**：
  - `theme_id`（`string`，必填，正则 `^[a-z0-9_]+\.[a-z0-9_]+$`）：可先通过 `search_themes` 获取

### 3.3 `get_theme_evidence`
查询指定主线的公开资料索引与披露日期。站内标签不是原文核验结论，不把送样视为订单。

- **输入参数**：
  - `theme_id`（`string`，必填）
  - `from`（`string`，可选，`YYYY-MM-DD`）：起始日期
  - `to`（`string`，可选，`YYYY-MM-DD`）：截止日期
  - `limit`（`integer`，可选，1–20）

### 3.4 `get_evidence_changes`
按当前资料索引比较两个截止日期所列证据的增减变化（不等于完整历史版本比较）。

- **输入参数**：
  - `theme_id`（`string`，必填）
  - `before`（`string`，必填，`YYYY-MM-DD`）
  - `after`（`string`，必填，`YYYY-MM-DD`）

---

## 4. 推荐 Agent 调用顺序与引用规范

推荐的 3 步研究工作流：
1. 先调用 `search_themes` 定位准确的 `theme_id` 与规范页面链接 `source_url`；
2. 调用 `get_theme_structure` 理解该细分主线在产业链与中层主题簇中的定位；
3. 调用 `get_theme_evidence` 或 `get_evidence_changes` 检查指定日期区间的公开资料索引与变化。

**解释与引用约束（务必遵守）**：
- 返回字段中的 `limitations` 与 `coverage` 明确描述了覆盖缺口与边界，AI 在生成回答时应完整保留，不得越界外推；
- 区分“送样 / 认证 / 框架协议 / 正式订单 / 收入确认”，严禁把送样或产能规划直接表述为已兑现业绩；
- 引用时请注明来源「主线罗盘」并附上返回的规范链接 `source_url`（`https://www.ai-gupiao.com/topics/...`）。

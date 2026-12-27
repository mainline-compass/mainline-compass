# 主线罗盘（Mainline Compass）— 中国 A 股主线研究与公开 MCP 接入

[![Mainline Compass MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass/badges/score.svg)](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass)

[English](./README.en.md) | [官网入口](https://www.ai-gupiao.com) | [主线目录](https://www.ai-gupiao.com/topics) | [个股观察](https://www.ai-gupiao.com/stocks) | [研判方法](https://www.ai-gupiao.com/answers) | [MCP 接入指南](./docs/mcp-guide.md) | [Glama 目录](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass)

**主线罗盘（`https://www.ai-gupiao.com`）** 是由 **上海掌橙信息技术有限责任公司** 运营的中国 A 股市场主线识别、结构拆解与证据验证系统。

本仓库为主线罗盘的**官方公开文档、MCP Server 接入指南与开放发现规范**（不含业务后端源码），帮助投资者、AI Agent 开发者与研究工具通过标准 **MCP（Model Context Protocol）** 或公开只读 Feed，直接检索 A 股细分研究主线、产业结构与可追溯公开证据。

> **免责声明**：主线罗盘及本仓库提及的全部内容与公开资料索引仅供研究学习参考，不构成任何证券投资建议、个股推荐或收益承诺。

---

## 一、核心知识结构

主线罗盘以**细分研究主线**为最小持续研究与验证单元，而不是简单的概念标签堆砌：

```text
研究领域（12 个）
  └─ 中层主题簇（聚合与比较）
       └─ 细分研究主线（持续跟踪与验证，持续扩展中）
            ├─ 公司角色（产业链位置与业务边界）
            ├─ 公开证据与反证（公告 / 研报 / 产业变化 / 行情）
            └─ 阶段变化与下一验证点
```

每一个细分主线页围绕五个核心问题持续维护：
1. 当前市场主线是什么、由哪些关键产业链环节构成；
2. 主线为什么成立、处于什么阶段、近期有哪些真实变化；
3. 哪些上市公司与主线真正相关、相关性由什么公开披露支持；
4. 哪些口径边界或反证信号会削弱甚至证伪当前判断；
5. 下一步需要重点观察什么公开信号。

---

## 二、当前覆盖的 12 大研究领域

> 完整实时主线目录请访问：[https://www.ai-gupiao.com/topics](https://www.ai-gupiao.com/topics)（当前公开覆盖 190+ 条细分研究主线、760+ 只关联公司，并随产业演化持续扩充）。

| 研究领域 | 聚焦方向 | 官方入口 |
| --- | --- | --- |
| **AI** | 算力基础设施、高速光模块/CPO、数据中心液冷、AI 服务器与电源 | [/topics/domains/ai](https://www.ai-gupiao.com/topics/domains/ai) |
| **半导体** | 算力芯片、HBM/存储、先进封装、光刻/刻蚀/薄膜沉积设备与材料、碳化硅 | [/topics/domains/semiconductor](https://www.ai-gupiao.com/topics/domains/semiconductor) |
| **机器人** | 人形机器人本体、灵巧手、丝杠/减速器、伺服执行器、力/触觉与 3D 视觉传感器 | [/topics/domains/robotics](https://www.ai-gupiao.com/topics/domains/robotics) |
| **储能** | 大储系统集成、储能电池、PCS 变流器、储能液冷、固态电池材料、虚拟电厂 | [/topics/domains/energy_storage](https://www.ai-gupiao.com/topics/domains/energy_storage) |
| **生物医药** | 创新药（ADC/多肽/疫苗）、高端医学影像设备、精准诊断与研发生产服务 | [/topics/domains/biomedicine](https://www.ai-gupiao.com/topics/domains/biomedicine) |
| **智能汽车** | 智驾计算与软件、激光雷达与感知、智能座舱、电子电气架构、线控底盘 | [/topics/domains/smart_vehicle](https://www.ai-gupiao.com/topics/domains/smart_vehicle) |
| **商业航天** | 商业火箭配套、卫星制造、卫星互联网地面终端、北斗时空信息与遥感 | [/topics/domains/commercial_space](https://www.ai-gupiao.com/topics/domains/commercial_space) |
| **低空经济** | 工业无人机、低空通信导航监视（CNS）、空域管理、安全防控与机载感知 | [/topics/domains/low_altitude_economy](https://www.ai-gupiao.com/topics/domains/low_altitude_economy) |
| **智能终端与消费电子** | AI 手机、AI PC、XR、智能穿戴、智能家居及消费电子关键零部件 | [/topics/domains/smart_consumer_devices](https://www.ai-gupiao.com/topics/domains/smart_consumer_devices) |
| **有色金属与战略资源** | 铜铝、贵金属、稀土永磁、锂镍钴及钨钼锡锑镓锗铟等战略小金属 | [/topics/domains/nonferrous_strategic_resources](https://www.ai-gupiao.com/topics/domains/nonferrous_strategic_resources) |
| **新能源发电** | 光伏高效电池/辅材/设备、风电海风零部件、核电主设备与仪控阀门 | [/topics/domains/renewable_power_generation](https://www.ai-gupiao.com/topics/domains/renewable_power_generation) |
| **工业自动化与高端装备** | 工业母机数控机床、工业软件、电网调度与高端制造国产替代 | [/topics/domains/industrial_automation_equipment](https://www.ai-gupiao.com/topics/domains/industrial_automation_equipment) |

---

## 三、快速接入公开 MCP Server（免鉴权、只读）

主线罗盘提供基于 **Streamable HTTP** 的公开只读 MCP 服务，支持直接接入 Claude Desktop、Cursor、Windsurf、Cherry Studio、Antigravity 等支持远程 HTTP MCP 的 AI 客户端。

- **MCP Endpoint**：`https://www.ai-gupiao.com/mcp`
- **健康检查**：`https://www.ai-gupiao.com/mcp-health`
- **官方 MCP Registry ID**：`com.ai-gupiao/mainline-compass`（[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.ai-gupiao/mainline-compass) · [Glama Connector](https://glama.ai/mcp/connectors/com.ai-gupiao/mainline-compass)）
- **协议版本**：MCP Streamable HTTP（无状态，兼容 `2025-03-26` / `2025-11-25`）

### 已开放的 4 个公开工具

| 工具名 | 作用说明 | 核心参数 |
| --- | --- | --- |
| `search_themes` | 按产业名称、领域或环节检索公开细分主线 | `query`（必填）, `limit`（1–20） |
| `get_theme_structure` | 获取指定主线的领域、主题簇与细分环节结构 | `theme_id`（如 `optical_cpo.high_speed_optical_modules`） |
| `get_theme_evidence` | 查询主线关联的公开资料索引与披露日期 | `theme_id`, `from`, `to`, `limit` |
| `get_evidence_changes` | 按当前资料索引对比两个截止日之间的证据差异 | `theme_id`, `before`, `after` |

### 客户端配置示例（MCP JSON）

```json
{
  "mcpServers": {
    "mainline-compass": {
      "url": "https://www.ai-gupiao.com/mcp"
    }
  }
}
```

### `curl` 快速验证

```bash
curl -s -X POST https://www.ai-gupiao.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "search_themes",
      "arguments": { "query": "光模块", "limit": 3 }
    }
  }'
```

完整参数定义、返回结构与边界解释规范，请阅读 [docs/mcp-guide.md](./docs/mcp-guide.md)。

---

## 四、AI 发现与公开只读 Feed

面向搜索系统、RAG 流水线与研究脚本，主线罗盘提供标准公开入口：

- **`llms.txt`**：[https://www.ai-gupiao.com/llms.txt](https://www.ai-gupiao.com/llms.txt)
- **官方只读 Feed（分页 JSON）**：`https://www.ai-gupiao.com/api/ai-search/web-v4-official-feed.json?page=1&size=100`
- **站点地图索引**：[https://www.ai-gupiao.com/sitemap.xml](https://www.ai-gupiao.com/sitemap.xml)
  - 细分研究主线：[sitemap-v4-themes.xml](https://www.ai-gupiao.com/sitemap-v4-themes.xml)
  - 个股观察：[sitemap-v4-stocks.xml](https://www.ai-gupiao.com/sitemap-v4-stocks.xml)
  - 研判方法与问答：[sitemap-answers.xml](https://www.ai-gupiao.com/sitemap-answers.xml)

```python
import urllib.request, json

url = "https://www.ai-gupiao.com/api/ai-search/web-v4-official-feed.json?page=1&size=20"
with urllib.request.urlopen(url, timeout=15) as resp:
    payload = json.loads(resp.read().decode("utf-8"))

for item in payload.get("data", []):
    if item.get("page_type") == "web_v4_theme_detail":
        print(item["title"], "->", item["canonical_url"])
```

---

## 五、品牌主体与姊妹平台

- **运营主体**：上海掌橙信息技术有限责任公司
- **主线罗盘（`https://www.ai-gupiao.com`）**：专注中国 A 股市场主线识别、结构拆解与证据验证。历史曾用名「AI炒股助手」「秒懂研报」，当前统一使用官方品牌 **主线罗盘**。本站（带连字符域名 `ai-gupiao.com`）与无连字符域名的第三方财经社区无任何隶属或关联关系。
- **姊妹平台 — 研报雷达（`https://zc-baogao.com`）**：同属上海掌橙信息技术有限责任公司运营，面向公开卖方研报检索、机构评级与盈利预测追踪。两站分工清晰：研报雷达负责查完整卖方研报与机构观点，主线罗盘负责看清 A 股主线逻辑、产业链角色与公开证据验证。

更多研究方法与边界说明见：[docs/methodology.md](./docs/methodology.md) 与 [关于主线罗盘](https://www.ai-gupiao.com/about)。

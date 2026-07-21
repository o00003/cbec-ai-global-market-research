---
name: factory-overseas-ai-toolkit
description: 面向中国 B2B 出口制造企业的「工厂出海 AI 工具箱」编排技能。把搜索发现、定点深挖、本地 AI 合成、外贸业务技能、邮件运营、合同法务整合成一条"找客户 → 挖情报 → 背调 → 写开发信 → 监控 → 成交/法务"的外贸流水线。当用户说"工厂出海"、"找海外买家"、"挖竞品官网"、"客户背调"、"写开发信"、"监控竞品站"、"外贸流水线"、"工厂怎么用 AI 做外贸"时触发。依赖：Firecrawl MCP、wigolo MCP、OmniRoute 本地网关、ft-osint / ft-lead-gen / ft-doc-gen 技能、agently-mail（可选）、claude-for-legal-ZH 精选库（可选）。
---

# 工厂出海 AI 工具箱 · Factory Overseas AI Toolkit

## 定位（Positioning）

一句话：把原本分散的 AI 能力，编排成一条**"找客户 → 挖情报 → 背调 → 写开发信 → 监控 → 成交 / 法务"**的外贸流水线。

这不是一个单点工具，而是一个**编排层（orchestration layer）**：它决定"看到一类需求时，该调哪个引擎、按什么顺序调、产出落到哪里"。所有重活都由下面四类引擎完成。

## 何时使用（When to use）

- 用户是工厂 / 外贸业务员 / 企服顾问，想用 AI 做海外客户开发。
- 触发词（中 / 英）："工厂出海"、"找海外买家"、"挖竞品"、"客户背调"、"写开发信"、"监控竞品站"、"外贸流水线"、"工厂怎么用 AI 做外贸" / "factory overseas"、"find overseas buyers"、"competitor intelligence"、"customer vetting"。
- 不要在本技能里做"单国行业市场调研"——那归 `cbec-ai-global-market-research` 技能；本技能聚焦**单客户 / 单竞品的开发作战**。

## 四大引擎与分工（Engines）

| 引擎类别 | 代表工具 | 职责 | 本机状态 |
|---|---|---|---|
| **搜索发现**（找地址） | Firecrawl MCP / WebSearch（内置） | 批量找买家 / 进口商 / 经销商官网 | ✅ 稳定，作为搜索主入口 |
| **定点深挖**（上门挖） | wigolo：`fetch` / `extract` / `crawl` / `diff` / `watch` | 抽结构化数据、爬整站、监控变更 | ✅ 国内站极稳；⚠️ 外国站部分被网络劫持 |
| **本地 AI 合成**（出报告） | OmniRoute 网关 + wigolo `research` / `agent` | 带引用的深度调研 brief，零 API 成本 | ⚠️ 须保持运行 |
| **外贸业务技能**（干活） | `ft-osint` / `ft-lead-gen` / `ft-doc-gen` 等 | 背调、写信、出业务单据 | ✅ 已装，按指令直接调用 |
| **邮件运营** | `agently-mail`（Agent Mail CLI） | 发开发信 / 跟进 | ⚠️ 已装，待 OAuth 授权 |
| **合同法务** | `claude-for-legal-ZH` 精选库 | 合同质量门禁审查 | ✅ 已精选，可直接当参考库 |

## 调用路由（Routing）— 看到需求先判断走哪条路

| 用户需求 | 走哪条路 | 备注 |
|---|---|---|
| 找一批买家 / 进口商 / 经销商名单 | **Firecrawl MCP 搜索**（不要走 wigolo `search`，本机已废） | 输入"德国仓储货架进口商"直接吐真实公司 + 官网 |
| 抽某个官网的结构化信息（公司 / 产品 / 社媒） | **wigolo `fetch` + `extract`**（`--named-schema=Product` / `metadata` / `brand`） | 93ms 出画像 |
| 爬整站 / 建本地知识库 | **wigolo `crawl`**（bfs / dfs / sitemap） | 配合 `find_similar` 做站内语义检索 |
| 盯某个站变更（上新 / 调价 / 改文案） | **wigolo `diff`**（建基线）+ `watch`（注册监控） | 每天自动比对报差异 |
| 背调某公司 / 域名 / 邮箱 | **`ft-osint`** | 风险评级、关键联系人、进出口、制裁反查 |
| 写多语种开发信 / 跟进 | **`ft-lead-gen`**（可自动喂入 `ft-osint` 报告） | 德语 / 英文，多主题行 + Day1 / 跟进多版本 |
| 出报价单 / PI / CI / 合同 / 箱单 | **`ft-doc-gen`** | 输入产品、买卖方、数量、价格、条款即出可编辑 DOCX / XLSX |
| 带引用的深度市场 / 选品调研 | **wigolo `research` + OmniRoute** | 多步拆解 → 并行检索 → 交叉验证 → 出引用 brief |
| 审合同 / 法务门禁 | **`claude-for-legal-ZH` 精选库** | 效力 → 主体 → 8 维度条款 → 修订路由 → 风险提示 |
| 发邮件 | **`agently-mail`** | 需先完成 OAuth 授权 |
| 供应商比价 / 产品图批量整理 | **`ft-1688`** / **`ft-image-batch`** / **`ft-geo`** | 采购比价、图批量下载 / 水印、地理分析 |

## 9 大功能清单（Capabilities）

1. **找海外买家 / 进口商 / 经销商** — Firecrawl MCP + WebSearch。输入行业 + 国家，吐真实公司 + 官网链接。实测：creditsUsed=2/次。
2. **挖竞品 / 客户官网情报（结构化抽取）** — wigolo `extract`。93ms 抽出公司名、主营、ODM/OEM 能力、交期、库存、Logo / 社媒资产。
3. **整站爬取 + 建本地知识库** — wigolo `crawl`。把目标站全站抓下，配 `find_similar` 做站内语义检索。
4. **监控客户 / 竞品站变更** — wigolo `diff`（建基线）+ `watch`。每天自动比对，页面有改动立即报差异。
5. **海外客户 / 买家背调** — `ft-osint`。公司名 / 域名 / 邮箱 → 风险评级、关键联系人、规模、进出口、制裁反查。
6. **写多语种开发信 / 跟进邮件** — `ft-lead-gen`。德语 / 英文开发信，多套主题行变体 + 多版本跟进。
7. **带引用的深度市场 / 选品调研** — wigolo `research` + OmniRoute。零 API 成本，出带引用 brief。
8. **外贸业务文档自动生成** — `ft-doc-gen`。报价单 / PI / CI / 销售合同 / 装箱单，可编辑 DOCX / XLSX。
9. **合同 / 法务门禁审查** — `claude-for-legal-ZH` 精选库。按质量门禁审合同，偏乙方修订。

> 另已装：`ft-1688`（供应商比价）、`ft-image-batch`（产品图批量下载 / 重命名 / 水印）、`ft-geo`（地理 / 区域分析）。

## 典型流水线（Daily loop）

```
晨间   Firecrawl 找 10 个新买家
        → ft-osint 背调 Top3
        → ft-lead-gen 写开发信
盘中   wigolo extract 抽竞品新品规格 → 对比自家产品差距
        → ft-doc-gen 出报价单
睡前   wigolo diff 自动比对重点客户站变更 → 次日晨报
```

## 使用前提（Prerequisites）

1. **Firecrawl MCP** 已配置（API Key 形如 `fc-...`）。
2. **wigolo MCP** 已接入：`WIGOLO_DATA_DIR` 指向非系统盘（如 `D:\wigolo-data`），LLM 指向 OmniRoute（`WIGOLO_LLM_PROVIDER=http://127.0.0.1:20128/v1`，`WIGOLO_LLM_MODEL=gpt-4o-mini`，假 key 即可）。
3. **OmniRoute 网关运行中**（端口 `20128`）。否则 `research` / `agent` 调 LLM 失败——会话结束或重启后双击启动脚本重启。
4. **外贸技能已安装**：`ft-osint` / `ft-lead-gen` / `ft-doc-gen` / `ft-1688` / `ft-image-batch` / `ft-geo`。
5. **agently-mail 已装并完成 OAuth**（邮件发送用，可选）。
6. **claude-for-legal-ZH 精选库已就位**（合同审查用，可选）。

详细配置片段见 `references/environment-setup.md`。

## 环境避坑清单（Pitfalls — 务必读）

1. **wigolo `search` 在本机弃用**：多引擎并发被沙箱网络超时 + 结果被污染（返回词典 / 百度百科）。搜索一律走 **Firecrawl MCP**。
2. **wigolo 抓外国站"看运气"**：国内 B2B 厂站（diorstorage / maxrac / calin）极稳；德国站 bartels 能抓，okestorage 被劫持跳 baidu。**做外国站自动化前先用 WebSearch 验证可达**。
3. **OmniRoute 须保持运行**（端口 20128）：否则 `research` / `agent` 调 LLM 失败。
4. **agently-mail 已装但 OAuth 未完成**：发信前需先在浏览器打开授权链接、扫码、点「授权」。
5. **wigolo 数据目录在非系统盘**：浏览器引擎 + 模型下载体积大，务必指到 D 盘等空闲盘。

## 输出规范（Output conventions）

- 背调 / 竞品 / 监控结果以 Markdown 落盘到工作区，命名含对象 + 日期，便于回溯。
- 涉及外部站可达性，先用 WebSearch 验证再上 wigolo 定点深挖，避免空跑。
- 所有"带引用"的调研结论，必须标注来源与置信度，不编造数据。

## 参考（References）

- `references/environment-setup.md` — wigolo MCP 配置、OmniRoute 启动、agently-mail OAuth、避坑详解。
- `references/workflow-examples.md` — 德国仓储货架进口商、diorstorage 抽取 / 爬取 / 监控 实战记录。

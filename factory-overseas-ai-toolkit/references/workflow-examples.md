# 实战示例 · Workflow Examples

以下为「工厂出海 AI 工具箱」在本机跑通的真实案例，可作为复用模板。

## 示例 A：找德国仓储货架进口商

**需求**：德国仓储货架进口商名单。

**路径**：Firecrawl MCP 搜索（替代已废的 wigolo search）。

**结果**：命中 STILL GmbH、AR Racking GmbH、Bartels、SSI Schaefer 等真实公司 + 官网链接，creditsUsed≈2/次。

**要点**：搜索一律走 Firecrawl MCP；wigolo `search` 本机已废。

## 示例 B：抽 diorstorage.com 结构化画像

**需求**：抽产品 / 公司结构化数据。

**路径**：wigolo `fetch` + `extract`（`--named-schema=Product` / `metadata` / `brand`）。

**结果**：约 93ms 抽出"南京迪奥仓储设备制造有限公司"完整画像——主营、ODM/OEM 能力、交期、库存、Logo / 社媒资产。

**命令示意**：
```
wigolo fetch https://diorstorage.com
wigolo extract https://diorstorage.com --named-schema=Product
```

## 示例 C：diorstorage 整站爬取 + 竞品池

**需求**：整站抓下建知识库，并挖竞品。

**路径**：wigolo `crawl`（bfs 策略）+ WebSearch 补位（find_similar 被本机网络拦截时）。

**结果**：抓到重型 / 轻中型 / 配件 3 大类 20+ 产品页；WebSearch 补位挖出 Jracking、Sin-Sino、Dongjian、King Global、Spieth、Maxrac、Calin 等 10 家竞品厂。

## 示例 D：监控 diorstorage 变更

**需求**：盯重点客户站上新 / 调价 / 改文案。

**路径**：wigolo `diff` 建基线 + `watch` 注册监控。

**结果**：已建基线（`unchanged +0 -0`），可建每日定时任务次日晨报。

**命令示意**：
```
wigolo diff https://diorstorage.com --baseline init
wigolo watch https://diorstorage.com --every 24h
```

## 示例 E：菲律宾线索背调

**需求**：3 条菲律宾广告线索背调，重点核查"Sundara Samar Philippines"。

**路径**：`ft-osint`（公司名 / 域名 / 邮箱反查）。

**结果**：识别出"把公司名填成地名"的假 B2B 线索，避免浪费跟进；合并输出背调报告。

## 示例 F：带引用的深度调研

**需求**：FOB vs CIF 深度调研 brief。

**路径**：wigolo `research` + OmniRoute（本地 LLM）。

**结果**：约 26s 出 5 源 / 5 引用的交叉验证 brief，零 API 成本。（本沙箱检索素材偏弱，普通网络质量更高。）

---

*所有示例均基于本机实测，功能状态为当前环境真实表现。*

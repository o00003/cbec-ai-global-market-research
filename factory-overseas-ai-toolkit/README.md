# 工厂出海 AI 工具箱 · Factory Overseas AI Toolkit

> 一套面向中国 **B2B 出口制造企业** 的 AI 外贸作战包。把"找客户 → 挖情报 → 背调 → 写开发信 → 监控 → 成交 / 法务"整成一条可复用的流水线。

本工具箱不是单点工具，而是一个**编排层**：它决定"看到一类需求时，该调哪个引擎、按什么顺序调、产出落到哪里"。所有重活由四类引擎完成——搜索发现、定点深挖、本地 AI 合成、外贸业务技能，并辅以邮件运营与合同法务。

---

## 你能用它干什么（9 大功能）

| # | 功能 | 用什么 | 能干啥 |
|---|------|--------|--------|
| ① | **找海外买家 / 进口商 / 经销商** | Firecrawl MCP + WebSearch | 输入"德国仓储货架进口商"，直接吐 STILL GmbH、AR Racking 等**真实公司 + 官网链接** |
| ② | **挖竞品 / 客户官网情报（结构化抽取）** | wigolo `extract` | 93ms 抽出公司名、主营、ODM/OEM 能力、交期、库存、Logo / 社媒资产 |
| ③ | **整站爬取 + 建本地知识库** | wigolo `crawl` | 把目标站全站抓下，配合 `find_similar` 做站内语义检索 |
| ④ | **监控客户 / 竞品站变更** | wigolo `diff` + `watch` | 每天自动比对，页面有新上架 / 调价 / 改文案立即报差异 |
| ⑤ | **海外客户 / 买家背调** | `ft-osint` | 公司名 / 域名 / 邮箱 → 风险评级、关键联系人、规模、进出口、制裁反查 |
| ⑥ | **写多语种开发信 / 跟进** | `ft-lead-gen` | 德语 / 英文开发信，多套主题行变体 + Day1 / 跟进多版本 |
| ⑦ | **带引用的深度市场 / 选品调研** | wigolo `research` + OmniRoute | 多步拆解 → 并行检索 → 交叉验证 → 出带引用 brief，零 API 成本 |
| ⑧ | **外贸业务文档自动生成** | `ft-doc-gen` | 报价单 / PI / CI / 销售合同 / 装箱单，输入即出可编辑 DOCX / XLSX |
| ⑨ | **合同 / 法务门禁审查** | `claude-for-legal-ZH` 精选库 | 按"效力 → 主体 → 8 维度条款 → 修订路由 → 风险提示"质量门禁审合同 |

> 另已装：**ft-1688**（供应商比价）、**ft-image-batch**（产品图批量下载 / 重命名 / 水印）、**ft-geo**（地理 / 区域分析）。

---

## 典型一天怎么用

```
晨间   Firecrawl 找 10 个新买家
        → ft-osint 背调 Top3
        → ft-lead-gen 写开发信
盘中   wigolo extract 抽竞品新品规格 → 对比自家产品差距
        → ft-doc-gen 出报价单
睡前   wigolo diff 自动比对重点客户站变更 → 次日晨报
```

---

## 前置环境

| 组件 | 作用 | 状态 |
|------|------|------|
| Firecrawl MCP | 搜索主入口（找地址） | 必须，已配置 |
| wigolo MCP | 定点深挖（fetch/extract/crawl/diff/watch） | 必须，数据目录指非系统盘 |
| OmniRoute 本地网关 | 给 wigolo 供本地 LLM（端口 20128） | 必须保持运行 |
| ft-osint / ft-lead-gen / ft-doc-gen | 背调 / 写信 / 出单据 | 已装 |
| agently-mail | 发开发信 / 跟进 | 已装，待 OAuth |
| claude-for-legal-ZH 精选库 | 合同审查 | 已精选 |

详细配置见 `references/environment-setup.md`。

---

## 环境避坑（务必看）

1. **wigolo `search` 在本机弃用**：多引擎并发被网络超时 + 结果被污染（返回词典 / 百度百科）。搜索一律走 **Firecrawl MCP**。
2. **wigolo 抓外国站"看运气"**：国内 B2B 厂站极稳；部分外国站被劫持跳 baidu。**做外国站自动化前先用 WebSearch 验证可达**。
3. **OmniRoute 须保持运行**（端口 20128），否则 `research` / `agent` 调 LLM 失败。
4. **agently-mail 已装但 OAuth 未完成**：发信前需先在浏览器打开授权链接、扫码、点「授权」。
5. **wigolo 数据目录在非系统盘**：浏览器引擎 + 模型下载体积大，务必指到 D 盘等空闲盘。

---

## 安装到 WorkBuddy

把 `factory-overseas-ai-toolkit` 文件夹复制到 WorkBuddy skills 目录：

```bash
cp -r factory-overseas-ai-toolkit ~/.workbuddy/skills/
```

随后在对话中输入：

```
帮我找德国仓储货架进口商
抽一下 diorstorage.com 的产品和公司信息
背调这家公司 xxx
给 Top3 写德语开发信
监控 maxrac.com 的变更
```

---

## 许可证

MIT License — 与父仓库 `cbec-ai-global-market-research` 一致。

---

**由 [V+ CBEC AI](https://github.com/o00003) 维护 · 子技能随 `cbec-ai-global-market-research` 仓库发布**

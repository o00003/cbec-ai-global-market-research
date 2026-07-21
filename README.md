# CBEC-AI Global Market Research

跨境电商品牌全球化市场调研 AI Skill

## 简介

专为跨境电商卖家、外贸企业和品牌出海团队设计的 AI 市场调研技能。输入产品和目标国家，自动生成结构化的行业调研报告（Obsidian 兼容的 Markdown 格式）。

## 核心功能

### 📊 全维度市场调研

自动生成 15+ 个结构化报告文件：

1. **00-行业总览与开发结论.md** - 市场进入判断
2. **01-行业地图与需求结构.md** - 市场规模与增长
3. **02-产品类型与规格.md** - 产品分类与技术规格
4. **03-应用场景与用户痛点.md** - 真实用户反馈与痛点
5. **04-品牌与竞品数据库.md** - 竞品分析与市场份额
6. **05-进口贸易与供应链.md** - 供应链与物流
7. **06-价格带与销售渠道.md** - 价格分析与渠道策略
8. **07-关键词与买家搜索习惯.md** - SEO 关键词研究
9. **08-内容生态与流量渠道.md** - 内容营销与流量分析
10. **09-商业模式与客户类型.md** - 客户画像与商业模式
11. **10-认证关税合规.md** - 法规认证与关税
12. **11-进入风险.md** - 市场风险评估
13. **12-机会地图与开发策略.md** - 进入策略与机会点
14. **13-信息源清单.md** - 数据来源与可信度
15. **14-后续验证任务.md** - 待验证事项

### 🔄 报告刷新模式

支持已有报告的增量更新：

- 检测已有报告文件夹
- 询问更新范围（全量/指定章节/轻量）
- 标记更新内容（Obsidian 兼容）
- 自动维护更新记录和下次更新日期

### 📄 一页纸执行摘要

每次调研后自动生成 `00-执行摘要-一页纸.md`：

- Go/No-Go 进入判断
- 🟢🟡🔴 四维度评估（市场需求/竞争格局/合规门槛/利润空间）
- 三大机会 + 三大风险
- 优先级下一步行动
- 关键数据速查表

## 使用方法

### 前置要求

- WorkBuddy 或兼容的 AI 助手
- Python 3.11+（用于运行 scaffold 脚本）

### 安装

将 `cbec-ai-global-market-research` 文件夹复制到 WorkBuddy skills 目录：

```bash
cp -r cbec-ai-global-market-research ~/.workbuddy/skills/
```

### 运行

在 AI 对话中输入：

```
帮我调研 [产品] 在 [国家] 市场
```

示例：

```
帮我调研 太阳能水泵 在 肯尼亚 市场
我之前做过 泰国电力电缆 调研，帮我基于这个做 SEO 方案
更新 东南亚电力电缆 报告（仅更新价格和认证）
```

## 输出格式

所有报告以 Markdown 格式保存，可直接：

- 在 Obsidian 中打开（支持双向链接）
- 转换为 PDF（使用 Pandoc 或 Markdown PDF 插件）
- 导入 Notion / 飞书文档

### Obsidian 集成

建议在 Obsidian Vault 中创建专用文件夹：

```
你的Vault/
├── 01-行业调研/
│   ├── 东南亚电力电缆行业-Industry-Landscape/
│   ├── 肯尼亚太阳能水泵行业-Industry-Landscape/
│   └── ...
├── 02-客户开发/
├── 03-竞品跟踪/
└── 00-Dashboard.md   ← 索引页
```

## 技术架构

### 文件结构

```
cbec-ai-global-market-research/
├── SKILL.md                          # 技能主文件
├── references/
│   ├── execution-sop.md             # 执行标准操作流程
│   └── source-policy.md             # 数据源政策与可信度规则
└── scripts/
    └── scaffold_industry_os.py      # 报告脚手架生成脚本
```

### Scaffold 脚本

自动生成报告文件夹结构：

```bash
# 新建调研
python3 scripts/scaffold_industry_os.py "泰国电力电缆行业" \
  --market "泰国" \
  --root "/path/to/output"

# 更新模式
python3 scripts/scaffold_industry_os.py "泰国电力电缆行业" \
  --market "泰国" \
  --root "/path/to/output" \
  --update
```

## 数据源与可信度

遵循严格的数据源政策（`references/source-policy.md`）：

| 可信度 | 数据源 |
|--------|----------|
| 🟢 High | 官方网站、政府/监管机构、行业协会、贸易数据 |
| 🟡 Medium | 知名行业媒体、研究报告（有方法论）、平台公开数据 |
| 🔴 Low | 单一文章、社交传言、未验证的博客 |

**重要原则：**

- 允许自由检索，但不允许自由下结论
- 每个重要声明必须有来源链接、日期和可信度标注
- 无法找到信息时记录失败路径，不编造数据
- 标注未经验证的声明为 `待验证` 或 `推测`

## 适用场景

✅ **适合：**

- 跨境电商选品前的市场调研
- 品牌出海进入新市场前的可行性分析
- 竞品分析与市场份额评估
- SEO 关键词策略（配合 `b2b-seo-audit` 技能）
- 长期维护市场知识库（每 3 个月刷新一次）

❌ **不适合：**

- 单个客户背景调查
- 病毒式内容生态研究
- 持续的情报监控（需用其他工具）

## 与其他技能集成

### + `b2b-seo-audit`

从市场调研直接生成 SEO 优化方案：

```
调研报告 → 提取关键词/竞品/痛点 → SEO 审计 → 执行清单
```

### + `market-to-seo-pipeline`

市场调研到 SEO 执行的全链路自动化（新建技能，开发中）

## 📦 子技能 / Sub-skills

本仓库除根技能外，附带可独立安装的子技能：

### `factory-overseas-ai-toolkit` — 工厂出海 AI 工具箱

面向中国 B2B 出口制造企业的 AI 外贸作战编排层。把搜索发现（Firecrawl MCP）、定点深挖（wigolo）、本地 AI 合成（OmniRoute）、外贸业务技能（ft-*）与邮件 / 法务整合成「找客户 → 挖情报 → 背调 → 写开发信 → 监控 → 成交 / 法务」流水线。

- 功能：9 大能力（找买家 / 抽竞品 / 爬整站 / 监控变更 / 背调 / 写开发信 / 深度调研 / 出单据 / 审合同）
- 文档：`factory-overseas-ai-toolkit/README.md`（功能介绍）、`SKILL.md`（编排指令）、`references/`（环境配置 + 实战示例）
- 安装：`cp -r factory-overseas-ai-toolkit ~/.workbuddy/skills/`

## 更新日志

### v2.0 (2026-06)

- ✅ 新增报告刷新模式（Update Mode）
- ✅ 新增一页纸执行摘要自动生成
- ✅ 支持 Obsidian 兼容的更新标记
- ✅ 自动维护更新记录和下次更新日期

### v1.0 (2026-05)

- ✅ 初始版本发布
- ✅ 15 个结构化报告文件
- ✅ 数据源政策与可信度规则
- ✅ Scaffold 脚本自动生成文件夹结构

## 贡献

欢迎提交 Issue 和 Pull Request！

**贡献指南：**

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 支持

- GitHub Issues: https://github.com/o00003/cbec-ai-global-market-research/issues
- WorkBuddy 文档: https://www.workbuddy.ai/docs

---

**由 [V+ CBEC AI](https://github.com/o00003) 维护**

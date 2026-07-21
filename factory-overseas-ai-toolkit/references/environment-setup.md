# 环境配置与避坑详解 · Environment Setup

本文件给出「工厂出海 AI 工具箱」各引擎在本机（Windows，C/D 盘隔离）落地的真实配置片段与已知问题。所有状态均为实测表现。

## 1. wigolo MCP 接入

`~/.workbuddy/mcp.json` 加入：

```json
{
  "mcpServers": {
    "wigolo": {
      "command": "C:\\Path\\To\\npx.cmd",
      "args": ["-y", "wigolo"],
      "env": {
        "WIGOLO_DATA_DIR": "D:\\wigolo-data",
        "WIGOLO_LLM_PROVIDER": "http://127.0.0.1:20128/v1",
        "WIGOLO_LLM_API_KEY": "sk-local",
        "WIGOLO_LLM_MODEL": "gpt-4o-mini"
      }
    }
  }
}
```

- `WIGOLO_DATA_DIR` 指向 **D 盘**等非系统盘（浏览器引擎 + 模型下载约 1.5GB）。
- LLM 直接指向本机 OmniRoute 网关，免鉴权（假 key 即可）。

## 2. OmniRoute 本地网关

- 统一端点：`http://127.0.0.1:20128/v1`
- Dashboard：`http://127.0.0.1:20128/dashboard`
- 启动脚本（带 7897 代理出网 + 启动清洗代理）：`D:\npm-global\omniroute-with-proxy.cmd`
- **务必保持运行**；会话结束或重启后双击该脚本重启，否则 wigolo `research` / `agent` 调 LLM 失败。

## 3. Firecrawl MCP

- 远程搜索 API（走托管出口），本环境替代 wigolo `search` 的最强方案。
- 配置 API Key（形如 `fc-...`）。

## 4. agently-mail（Agent Mail CLI）

- 技能 `agently-mail` 已装于 `~/.workbuddy/skills/`。
- 首次发信前需在浏览器打开授权链接、扫码、点「授权」完成 OAuth。
- 注意：未签名 exe 可能被 Windows Defender 实时防护隔离删除，需管理员 PowerShell 加排除项：
  ```powershell
  Add-MpPreference -ExclusionPath "C:\Path\To\agently-cli.exe"
  ```

## 5. 外贸技能与法务库

- 已装：`ft-osint` / `ft-lead-gen` / `ft-doc-gen` / `ft-1688` / `ft-image-batch` / `ft-geo`。
- 合同审查：`claude-for-legal-ZH` 精选库（commercial-legal 等 5 插件 + 9 份方法论），可直接当参考库调用。

## 6. 已知问题（Pitfalls）

| # | 问题 | 表现 | 处理 |
|---|------|------|------|
| 1 | wigolo `search` 多引擎超时被污染 | 返回词典 / 百度百科，无真实结果 | 弃用，统一走 Firecrawl MCP |
| 2 | wigolo 抓外国站部分被劫持 | okestorage 跳 baidu | 先 WebSearch 验证可达再定点 fetch |
| 3 | OmniRoute 未运行 | research/agent 调 LLM 失败 | 双击启动脚本拉起 20128 |
| 4 | agently-mail OAuth 未完成 | 无法发信 | 浏览器完成授权 |
| 5 | wigolo 数据目录占系统盘 | C 盘空间紧张 | 数据目录指 D 盘 |

---

*以上配置基于本机实测，非理论推测。*

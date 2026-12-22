# DeckFlow developer docs

DeckFlow 的开发者文档站。Mintlify 托管和构建，从仓库根目录读取 `docs.json`；推送到部署分支即上线。页面用英文写。

版式风格是安静的界面、细边线、小圆角和等宽小标签，颜色、字体和 logo 用 DeckFlow 的。

## 结构

顶部八个 Tab，对应 `docs.json` 里的 `navigation.tabs`，顺序和官网 Developers 菜单一致。每个 Tab 有自己的侧栏。

| Tab | 入口页 | 内容 | 目录 |
| --- | --- | --- | --- |
| DeckFlow | `/deckflow` | 快速开始、概念，以及 Core、Ops、Share、Album 四组产品指南 | `deckflow.mdx` `deckflow/` |
| DeckOps | `/deckops` | 快速开始、格式、文件输入输出，以及各项处理能力 | `deckops.mdx` `deckops/` |
| API Reference | `/api` | 概览、约定、Common，以及按资源对象分组的端点 | `api.mdx` `api/` `common/` |
| SDK | `/sdk` | DeckFlow SDK 和 DeckOps SDK，各自一组 | `sdk.mdx` `sdk/` |
| Agent | `/agent` | Agent 快速开始、接口选择、AI 可读文档 | `agent.mdx` `agent/` |
| CLI | `/cli` | 按产品分组的命令行文档 | `cli.mdx` `cli/` |
| MCP | `/mcp-guide` | 文档 MCP 和业务 MCP 的区别与可用情况 | `mcp-guide.mdx` |
| Skills | `/skills` | 按任务组织的 agent 技能 | `skills.mdx` `skills/` |

组织规则：

- API 和 Skills 不按产品分。API 按资源对象和操作分组，Skills 按任务分组。
- SDK、CLI、MCP 在各自的 Tab 里按 DeckFlow 和 DeckOps 两个产品分开写。
- 同一个接口、机制或技能只有一处定义，其他页面链接过去。认证、API Key、权限、Credit、配额、后台任务、错误、幂等、数据保留这些公共机制都在 `common/`，挂在 API Reference 的侧栏里。
- DeckUse、DeckProbe、DeckRender 是独立的开源项目，文档在各自的 GitHub 仓库，这里只放链接。
- 没有发布的能力不建页面。入口页写清楚现在能用什么。
- `/mcp` 是 Mintlify 给文档搜索 MCP 保留的路径，不能放页面，也不能做重定向。业务 MCP 的文档放在 `/mcp-guide`。
- 没有单独的首页。`index.mdx` 不存在时，Mintlify 把 `/` 转到导航里的第一个页面，也就是 `/deckflow`。

其他文件：

| 文件 | 用途 |
| --- | --- |
| `docs.json` | 导航、品牌色、logo、顶栏、页脚、重定向、全站变量 |
| `style.css` | 品牌样式层，自动加载到每个页面。颜色都在文件顶部的变量里 |
| `snippets/stub.mdx` | 未写完页面顶部的统一提示 |
| `logo/light.png` `logo/dark.png` `favicon.png` | 站点实际使用的 logo 和图标，由 `logo/` 下的品牌源文件裁切生成 |
| `changelog.mdx` | 更新日志，顶栏有入口 |
| `drafts/` | 暂不发布的页面，Mintlify 不构建这个目录 |
| `local-docs/` | 只留在本机的参考资料和内部备忘，已加入 `.gitignore`，不入库也不发布 |
| `AGENTS.md` | 给 coding agent 的写作规则：术语、风格、内容边界 |

官网 Developers 菜单的落点：

| 菜单项 | 路径 |
| --- | --- |
| DeckFlow Quickstart | `/deckflow` |
| DeckOps Quickstart | `/deckops` |
| API Reference | `/api` |
| SDK | `/sdk` |
| Agent Quickstart | `/agent` |
| CLI | `/cli` |
| MCP | `/mcp-guide` |
| Skills | `/skills` |
| llms.txt、Full docs | `/llms.txt`、`/llms-full.txt`（Mintlify 自动生成） |

## 全站变量

API 地址、文档域名、MCP 域名和应用地址定义在 `docs.json` 的 `variables` 里，页面里写 `{{apiBaseUrl}}`、`{{docsUrl}}`、`{{mcpUrl}}`、`{{appUrl}}`。`apiBaseUrl` 的值是环境变量 `$DECKFLOW_API_URL`，所以只能用在 shell 示例里。改一处，全站示例跟着变。

## 页面状态

顶部带 `<Stub />` 的页面是占位页，示例和字段说明待补，缺什么写在页面里的 `{/* TODO */}` 注释中。这个仓库是公开的，注释里只写内容缺口，决策、上线状态和内部信息不写进仓库。查看全部待办：

```sh
grep -rn "TODO" --include="*.mdx" .
```

写完一页后删掉 `<Stub />` 和对应的 import。

## 本地预览与检查

在仓库根目录执行（已在 Node.js 24 下验证）：

```sh
npx --yes mint@4.3.204 dev        # http://localhost:3000
npx --yes mint@4.3.204 validate   # 构建检查，提交前必跑
npx --yes mint@4.3.204 broken-links --check-anchors --check-redirects --check-snippets
```

PR 会自动跑后两项检查，见 `.github/workflows/docs.yml`。检查只做校验，不发布站点。贡献流程见 `CONTRIBUTING.md`。

## 约定

- 新增页面后把路径加进 `docs.json` 的导航。没进导航的页面不出现在侧栏，也不进搜索和 `llms.txt`。
- 调整已发布页面的路径时，在 `redirects` 里保留旧入口。
- API 地址、文档域名一律写 `{{apiBaseUrl}}`、`{{docsUrl}}`，不写死。
- 每个接口路由和方法名都要在服务端契约里查得到，每条命令和选项都要在对应工具的发布版本里查得到。
- 术语和写作风格见 `AGENTS.md`。

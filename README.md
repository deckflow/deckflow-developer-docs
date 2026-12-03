# DeckFlow developer docs

DeckFlow 的开发者文档站。Mintlify 托管和构建，从仓库根目录读取 `docs.json`；推送到部署分支即上线。页面用英文写。

信息架构和版式参考 Supabase 文档，颜色、字体和 logo 用 DeckFlow 的。

## 结构

顶部五个分区，对应 `docs.json` 里的 `navigation.tabs`：

| 分区 | 内容 | 目录 |
| --- | --- | --- |
| Start | 首页、三个快速开始、基础概念、鉴权、接口约定、错误 | `index.mdx` `quickstart.mdx` `concepts.mdx` `authentication.mdx` `platform/` |
| Products | 每个产品一个下拉项，各有自己的侧栏，第一页是 Overview | `library/` `search/` `share-pages/` `albums/` `deckops/` `tools/` |
| Agents | Agent 入口、AI 可读文档、CLI、MCP、Skills | `agents/` |
| Reference | API reference（按资源分组）和 TypeScript SDK | `api-reference/` `sdk/` |
| Resources | 套餐与限制、更新日志、开源项目 | `platform/plans-and-limits.mdx` `changelog.mdx` `resources/` |

其他文件：

| 文件 | 用途 |
| --- | --- |
| `docs.json` | 导航、品牌色、logo、页脚、重定向、全站变量 |
| `style.css` | 品牌样式层，自动加载到每个页面。颜色都在文件顶部的变量里 |
| `snippets/stub.mdx` | 未写完页面顶部的统一提示 |
| `logo/light.png` `logo/dark.png` `favicon.png` | 站点实际使用的 logo 和图标，由 `logo/` 下的品牌源文件裁切生成 |
| `local-docs/` | 只留在本机的参考资料和内部备忘，已加入 `.gitignore`，不入库也不发布 |
| `AGENTS.md` | 给 coding agent 的写作规则：术语、风格、内容边界 |

官网 Developers 菜单的落点：

| 菜单项 | 路径 |
| --- | --- |
| DeckFlow Quickstart | `/quickstart` |
| DeckOps Quickstart | `/deckops/quickstart` |
| API Reference | `/api-reference/overview` |
| SDK | `/sdk/typescript` |
| Agent Quickstart | `/agents/quickstart` |
| CLI | `/agents/cli` |
| MCP | `/agents/mcp` |
| Skills | `/agents/skills` |
| llms.txt、Full docs | `/llms.txt`、`/llms-full.txt`（Mintlify 自动生成） |

## 上线前要改的占位值

1. **API 地址。** `docs.json` 的 `variables.apiBaseUrl` 现在是占位值 `https://api.example.com`。改这一处，全站示例跟着变。
2. **文档域名。** `variables.docsUrl` 是占位值，用在 Agents 分区的 MCP 和 llms.txt 示例里。
3. **应用地址。** 顶栏的 Sign in、Start for free 和 `variables.appUrl`。
4. **SDK 的安装命令。** 在 `sdk/typescript.mdx`，包的发布位置变了就改这里。
5. **API reference。** `api-reference/` 下目前是按资源整理的端点表。有 OpenAPI 规范文件后，在 `docs.json` 的导航上挂 `openapi`，由 Mintlify 生成带参数表和 Playground 的页面，再删掉这些表。

## 页面状态

顶部带 `<Stub />` 的页面是占位页，示例和字段说明待补，缺什么写在页面里的 `{/* TODO */}` 注释中。这些注释会出现在页面的 Markdown 版本里（给 agent 读的 `.md` 和 `llms-full.txt`），所以只写内容缺口。这个仓库是公开的，决策、上线状态和内部信息不写进仓库。查看全部待办：

```sh
grep -rn "TODO" --include="*.mdx" .
```

写完一页后删掉 `<Stub />` 和对应的 import。

## 本地预览与检查

在仓库根目录执行（已在 Node.js 24 下验证）：

```sh
npx mint dev            # http://localhost:3000
npx mint validate       # 构建检查，提交前必跑
npx mint broken-links   # 站内链接检查
```

## 约定

- 新增页面后把路径加进 `docs.json` 的导航，没进导航的页面不出现在侧栏。
- 调整已发布页面的路径时，在 `redirects` 里保留旧入口。
- API 地址、文档域名一律写 `{{apiBaseUrl}}`、`{{docsUrl}}`，不写死。
- 每个接口路由和方法名都要在服务端契约里查得到。
- 术语和写作风格见 `AGENTS.md`。

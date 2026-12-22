# DeckFlow developer docs (legacy)

`legacy` 分支维护旧版文档站，中英双语，用 Mintlify 构建。新版文档在 `main` 分支。两个分支的目录结构和 URL 各自独立，不要互相合并，需要两边都改的内容分别提交。

内容来自 [kobebryantwt/deckhtml](https://github.com/kobebryantwt/deckhtml) 的 `docs/` 目录（分支 `codex/docs-product-architecture`，提交 `365637d`），提交历史和作者信息已保留。

## 结构

| 路径 | 内容 |
| --- | --- |
| `docs.json` | 导航、品牌、重定向。英文和中文各一套导航 |
| `introduction.mdx` 等根目录页面、`examples/` | 入门、选型和示例 |
| `deckprobe/` `deckrender/` `deckops/` `deckuse/` `html2deck/` | 各产品文档 |
| `platform/` | MCP 和云端任务 API |
| `zh/` | 中文页面，路径与英文页面一一对应 |
| `snippets/` | 多个页面共用的提示 |
| `llms.txt` | 手工维护的索引，增删页面时同步修改 |

`deckops/` 中带版本提示的页面只适用于 DeckOps 3 及更早版本，为保留已有链接而保留。

## 预览与检查

在仓库根目录执行，需要 Node.js 24：

```sh
npx --yes mint@4.3.204 dev
npx --yes mint@4.3.204 validate
npx --yes mint@4.3.204 broken-links --check-anchors --check-redirects --check-snippets
```

PR 会自动跑后两项检查。检查只做校验，不发布站点。

## 约定

- 英文页面和中文页面一起改。
- 不改已发布页面的路径。必须改时，在 `docs.json` 的 `redirects` 里保留旧入口。
- 每条命令和选项都要在对应工具的发布版本里查得到。
- 这个仓库是公开的，不写凭据、内部域名和内部信息。

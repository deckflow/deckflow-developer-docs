# DeckFlow developer documentation

[Published documentation](https://docs.deckflow.com/) · [Documentation index for agents](https://docs.deckflow.com/llms.txt) · [Source](https://github.com/deckflow/docs) · [Report a documentation problem](https://github.com/deckflow/docs/issues) · [Contributing](CONTRIBUTING.md)

This repository contains English MDX guides and a Mintlify configuration. Use the [product guide](choose-a-product.mdx) to pick a tool for your task. For published URLs, follow the documentation index. Source paths can differ from the live site.

| Product | Use it for | npm CLI | Where the file goes |
| --- | --- | --- | --- |
| [DeckFlow](https://github.com/deckflow/deckflow) | Manage files, revisions and searches in a shared library | `deckflow` | Hosted library |
| [DeckOps](https://github.com/deckflow/deckops) | Convert files to Markdown, extract content or render previews | `deckops` | Local probe. Cloud processing for the other three operations |
| [DeckUse](https://github.com/deckflow/deckuse) | Edit and export a presentation or Word document | `deckuse` | Local workspace |
| [DeckProbe](https://github.com/deckflow/deckprobe) | Read metadata, counts and file structure as JSON | `deckprobe` | Local inspection |
| [DeckRender](https://github.com/deckflow/deckrender) | Render supported documents to images, PDF or video | `deckrender` | Cloud by default. Select `--engine local` for supported local routes |

## Find a guide

- [Agents](agents/overview.mdx) links to the [CLI](agents/cli.mdx), [MCP servers](agents/mcp.mdx), [skills](agents/skills.mdx) and [Markdown exports](agents/ai-ready-docs.mdx).
- [DeckFlow quickstart](quickstart.mdx) covers library authentication and search. See the [HTTP reference](api-reference/overview.mdx) and [TypeScript SDK](sdk/typescript.mdx) for integration details.
- [DeckOps quickstart](deckops/quickstart.mdx) starts with local inspection. The [Node.js SDK](deckops/node-sdk.mdx) exposes the same operations in code.
- [DeckUse](agents/cli.mdx#list-slides-with-deckuse) provides both the CLI and the JavaScript API in the `deckuse` package.

## Preview and check changes

Use Node.js 24 and run these commands from the repository root. Stop the preview with Ctrl+C.

```sh
npx --yes mint@4.3.204 dev
npx --yes mint@4.3.204 validate
npx --yes mint@4.3.204 broken-links --check-anchors --check-redirects --check-snippets
```

[Pull request checks](.github/workflows/docs.yml) validate the source and internal links. They do not publish the site. See [CONTRIBUTING.md](CONTRIBUTING.md) for navigation, examples and review guidelines.

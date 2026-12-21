# Contributing to DeckFlow documentation

## Update a guide

1. Read [AGENTS.md](AGENTS.md) for terms and content boundaries. Write English MDX with a short `title` and a task-specific `description`. Start with the input, the output and where processing happens.
2. Check the released npm package and its README before copying commands. Test with a small synthetic file. Show the expected result and explain which operations upload data or may incur charges.
3. Add new pages to the appropriate group in [docs.json](docs.json). Use root-relative internal links without file extensions. When moving a published page, add a redirect from its old path.
4. Keep [product selection](choose-a-product.mdx) and [agent instructions](agents/overview.mdx) consistent with the guide. Link to a product's original `skills/…/SKILL.md` for task instructions.

## Protect users and their data

- Confirm each method, route and field against the public contract. Distinguish the library API from the hosted task API. Use the address variables in `docs.json`.
- Keep API keys, signed URLs, internal endpoints and customer files out of examples and pull requests. Read credentials from the environment. Use read-only access when the example only reads data.
- When uploads are prohibited, use a supported local operation and stop if it fails. Never retry in the cloud without authorization.
- Mark incomplete guides with [the stub component](snippets/stub.mdx). Keep MDX comments public-safe because Markdown exports can include them.

## Check your pull request

Run the [preview and validation commands](README.md#preview-and-check-changes). Verify changed code blocks, navigation, links and Markdown output. The automated checks cover the Mintlify build and internal links. Check external links and any product examples separately.

Mintlify generates the documentation site's `llms.txt`, `llms-full.txt` and page Markdown from the source. Keep navigation and page descriptions current. The main website's product index is maintained separately.

Describe the affected task and pages in the pull request. Include the package versions and commands you checked, along with any examples you could not run.

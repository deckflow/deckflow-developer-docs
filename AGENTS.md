> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is the developer documentation for DeckFlow and DeckOps, built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter, written in English
- Configuration lives in `docs.json`; site-wide styling lives in `style.css`
- `README.md` describes the structure, the organizing rules, and how to preview
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- There are two products. **DeckFlow** is the document platform. **DeckOps** is the document processing tools product. Write the platform's name as DeckFlow everywhere in prose. Other spellings appear only inside real identifiers, such as the key prefix `dbk_`. The published packages are `@deckflow/sdk` and `deckflow` for DeckFlow, and `@deckops/sdk` and `deckops` for DeckOps.
- Use "library" for the place where documents live, "space" for the tenant container, "folder", "file", and "revision" (not "version" when you mean the resource). These are the API's terms. The pages `deckflow/core/workspaces` and `deckflow/core/documents` introduce "workspace" and "document" once and then use "space" and "file".
- Use "exact search" for `search.find`, "semantic search" for `search.query`, and "answers" for `search.answer`.
- Use "share page" and "album" (lowercase in prose).
- Use "API key" (not "token" or "secret key"), with scopes "read-only" and "write".
- Write method names as `resource.action` (`file.add`) and routes with braces (`POST /spaces/{spaceId}/files`).
- DeckOps capabilities are "probe", "render", "extract", and "convert". Say where each one runs: on the reader's machine or in the cloud.
- DeckUse, DeckProbe, and DeckRender are separate open-source projects. Link to their GitHub repositories. Do not copy their documentation into this site.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Icons come from Lucide (`icons.library` in `docs.json`)
- Each of the eight tabs starts with a landing page at its root path (`/deckflow`, `/deckops`, `/api`, `/sdk`, `/agent`, `/cli`, `/mcp-guide`, `/skills`)
- Show HTTP examples as cURL first and the TypeScript SDK second, inside `<CodeGroup>`
- Never hard-code the API or docs address. Use `{{apiBaseUrl}}`, `{{docsUrl}}`, `{{mcpUrl}}`, and `{{appUrl}}`, defined under `variables` in `docs.json`

## Stub pages

- A page that is not finished starts with `<Stub />` (imported from `/snippets/stub.mdx`) and lists what is missing in `{/* TODO: ... */}` comments.
- TODO comments are visible in this public repository. Write them as content gaps ("add a response example"). Keep decisions, launch status, and anything internal out of this repository.
- Remove `<Stub />` and its import when the page has complete examples and no open TODO.
- State only what the product does today. If a fact is missing, leave a TODO instead of guessing.

## Structure rules

- The API reference and the skills are not split by product. Group API pages by resource and skills by task.
- SDK, CLI, and MCP pages are split by product: DeckFlow first, then DeckOps.
- Define each endpoint, mechanism, or skill once. Shared mechanisms live in `common/`. Link to them from product pages instead of repeating them.
- Do not create a page for a client or capability that is not released. A landing page states what is available.
- Never create a page or a redirect at `/mcp`. Mintlify reserves it for the documentation MCP server. Product MCP documentation lives at `/mcp-guide`.

## Content boundaries

- Document what an API key or a signed-in user can call. Do not document admin, billing, payment-callback, or sign-in endpoints.
- Every route and method name must exist in the API contract of the DeckFlow service, and every command and option in the released version of its tool. Check before adding one.
- Do not publish internal host names, the service's own environment variable names, or deployment details. Environment variables that a released client reads, such as `DECKOPS_API_KEY`, are fine.
- This repository is public. Keep decisions, launch status, and anything internal out of pages, comments, and commit messages.

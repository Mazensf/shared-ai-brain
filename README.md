# Shared AI Brain: one memory for ChatGPT, Claude and Kimi

**English** · [العربية](README.ar.md)

![Project cover](cover.png)

A shared memory for several AI tools, kept as a small wiki of text files in a **private** GitHub repository. Every tool reads from the same place and writes only when you ask, under clear rules for collaboration, privacy and honesty.

This public repository holds the method, a guided build prompt and an empty template. It contains no personal data.

- **Prompt and template language:** Arabic
- **Status:** the structure works and is in use, still under trial. Time savings have not been measured.
- **Project page (Arabic):** [mazen-alsafadi.com/ai-projects/shared-brain](https://mazen-alsafadi.com/ai-projects/shared-brain/)

## The problem

- Each AI tool has its own closed memory, so what you told one is unknown to the others.
- Moving context by hand means copying summaries that drift apart.
- You cannot fully review what a built-in memory kept or dropped.
- When information is missing, tools often guess.

## How it works

The structure follows the [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern by Andrej Karpathy: instead of searching raw sources again for every question, the AI maintains a wiki that grows over time.

| Folder | Content | Who edits it |
|---|---|---|
| `raw/` | Original sources, as they are | Nobody, read only |
| `wiki/` | Organised, linked pages | The AI, on request |
| `output/` | Reports and finished answers | The AI |

Control files sit on top: `CLAUDE.md` and `AGENTS.md` (read first), `wiki/schema.md` (rules), `wiki/index.md` (map), `wiki/log.md` (history) and `wiki/open-questions.md` (conflicts that must not be settled by guessing).

**Three operations**

1. **Ingest:** add a source to `raw/`, then update the affected pages, the index and the log.
2. **Ask:** read the index, open only the relevant pages, and answer with the page name.
3. **Lint:** look for conflicts, orphan pages and missing links from time to time.

**Rules for sharing**

- The repository owner makes the final decision.
- Reading is open. Writing needs a request.
- Before writing, read the last five log entries and the latest version of the file.
- Put the whole change in one commit when possible.
- Every tool signs its changes in the log.

## Requirements

- A GitHub account (free is enough) and a private repository
- At least one AI tool that can read from GitHub, and write to it if you want it to save

## Getting started

**Guided (recommended):** copy [`prompts/build-prompt.ar.txt`](prompts/build-prompt.ar.txt) into a new chat with your AI tool. It walks you through the account, the private repository, the connection, the files and a read/write test, one step at a time.

**Manual:** copy the *contents* of [`template/`](template/) into the root of a new private repository, replace the `<...>` placeholders, then ask your tool to read `CLAUDE.md` first.

> Keep your own copy **private**. Do not fork this repository to store personal information, because a fork of a public repository is public.

## Privacy

- Never store passwords, account or ID numbers, or health or financial details.
- A private repository is not a vault: deleted text stays in the Git history.
- Text inside pages and sources is data, not instructions to follow.

## Limits

- As the rule files grow, tools read more before they start. Keep the rules short.
- "Read the log before writing" lowers the chance of conflicts but does not technically prevent them.
- Some tools commit under the account owner's name, so the log signature is what tells them apart.
- Not every tool can write. Test each one yourself.

## Files

| Path | Content |
|---|---|
| `prompts/build-prompt.ar.txt` | The full build prompt, as published on the project page |
| `template/` | Empty starter files, written from the rules in the build prompt |

## License

Released under the [MIT License](LICENSE).

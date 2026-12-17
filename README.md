# Redactmark for AI tools (MCP server)

A local MCP server that lets Claude Desktop, Claude Code, Cursor, VS Code, Codex, Gemini CLI
and other AI apps read, redact and check your files **without seeing the personal data or
secrets in them**.

Names, emails, Social Security numbers, card and account numbers, addresses, API keys and
passwords come back as placeholders such as `[NAME_1]` or `[SECRET_2]`. The same value always
gets the same placeholder, so the AI can still reason about the document. Real values are only
ever written into files on your disk.

- **Runs on your computer.** Your files are not uploaded anywhere.
- **Works on** text, log, code and config files (any plain-text file, UTF-8 or UTF-16), JSON,
  Word (.docx), Excel (.xlsx, .xlsm), CSV and TSV, PDF (including scanned pages) and pictures
  (PNG, JPG, WebP).
- **One-step setup** for the AI apps already on your computer.

Website and docs: https://redactmark.app/ai-tools/

> This repository holds the documentation. The server is published on npm as
> [`@redactmark/mcp`](https://www.npmjs.com/package/@redactmark/mcp) and listed in the
> official MCP Registry as `app.redactmark/mcp`.

## Set up

Needs Node.js 22.13 or later and a paid Redactmark plan: a Pro plan (monthly or yearly), Lifetime
or a 30-Day Pass, which works until its end date. It runs on Windows, macOS and Linux. See
[pricing](https://redactmark.app/pricing/).

```
npx @redactmark/mcp setup
```

It asks for your license key and the folders to protect, finds the AI apps on this computer
and adds Redactmark to each: Claude Desktop, Claude Code, Cursor, VS Code (Copilot), Windsurf,
OpenAI Codex (CLI, IDE extension, ChatGPT desktop app), Gemini CLI and Gemini Code Assist.
Every changed settings file is backed up first.

- `npx @redactmark/mcp status` shows what is set up
- `npx @redactmark/mcp remove` takes it out again
- Non-interactive: `npx @redactmark/mcp setup --key K --folder D [--folder D2] --apps cursor,codex --yes`

To move every app to the newest version, with the same key and folders:

```
npx @redactmark/mcp@latest update
```

Then restart the AI apps.

Regular ChatGPT chat and the Gemini web app only connect to remote servers, so they cannot
use a local server like this one.

## Install as a plugin

This repository is also a plugin for Claude Code and Cursor: the MCP server, plus a skill that
tells the AI to read sensitive files through Redactmark.

- **Claude Code:** install it from this repository in one step:

  ```
  /plugin install redactmark --marketplace Redactmark/redactmark-mcp
  ```

  or in two: `/plugin marketplace add Redactmark/redactmark-mcp`, then
  `/plugin install redactmark@redactmark`. Once it is listed in the plugin directory,
  `/plugin install redactmark` works too.
- **Cursor and other apps:** add it from their plugin or MCP directory, or run
  `npx @redactmark/mcp setup`, which adds the server to every AI app it finds.

When the plugin is enabled, it asks for your license key and the folder to protect. Both may be
left empty if you already ran `npx @redactmark/mcp setup` on this computer: the key and folders
saved there are used. The key is stored by the app as a secret setting, not in this repository.

## Tools

| Tool | What it does |
| --- | --- |
| `read_sanitized_file` | Read a text, code, CSV, JSON, Word, Excel, PDF or picture file with values replaced by placeholders. Long files come in pages |
| `sanitize_text` | Mask a piece of text with the same placeholders |
| `list_placeholders` | Placeholders handed out so far (never the values), the plan and the allowed folders |
| `write_rehydrated_file` | Save text with the real values put back, to disk only. Secrets stay masked unless `.redactmark.json` says `"restoreSecrets": true` |
| `find_pii` | Each match as placeholder, type and line |
| `redact_file` | A redacted copy of a text, Word, Excel, CSV, PDF or picture file, checked by reading it back. The original is never changed. PDFs are rebuilt from page pictures with black boxes burned in. Scanned pages, screenshots and pictures inside Word files are read on your computer, and text found in them is painted over |
| `verify_redaction` | Scan a redacted copy again and confirm nothing from the original survives, including hidden Word parts and pictures |

The server only touches files inside the folders you give it (or the AI app's own folder
list, if it shares one).

## Things to ask

- "Use Redactmark to read client-note.txt and summarise the claim."
- "Read .env with Redactmark and tell me which services this app uses."
- "Find the personal data in settlement-letter.docx, redact all of it except the case number, and verify the result."
- "Redact case-letter.pdf with Redactmark and check the result."
- "Draft a reply to the client and save it with the real names filled in, as reply.md."

Then open the files it saved, and check the chat: no real value should appear there.

## Stop the AI reading the folder directly

Redactmark only protects files read through it. In Claude Code, add this to
`.claude/settings.json` in your project so its own file reader cannot open the folder:

```json
{ "permissions": { "deny": ["Read(./client-files/**)"] } }
```

## Policy file

`.redactmark.json` in the first allowed folder:

```json
{
  "terms": ["Project Bluefin"],
  "allow": ["Redactmark"],
  "finders": { "address": false },
  "restoreSecrets": false
}
```

## What leaves your computer

Nothing from your files: file contents, masked text and placeholders' real values never leave
your computer. The server makes two small network calls:

- **The license check**, to `api.polar.sh` (our payment provider): your license key and an
  activation ID, at most once a day, with 30 days of offline grace.
- **The version check**, to `registry.npmjs.org`: a look at the newest version number, at most
  once a day. Set `REDACTMARK_NO_UPDATE_CHECK=1` to turn it off.

Starting it with `npx` also downloads the package from npm the first time.

## License

Paid plans only: without a valid key every tool answers with a short message and a link to
the pricing page. See [LICENSE](LICENSE); it also ships with the package as `LICENSE.md`.

Questions or problems: support@redactmark.app, or open an issue here.

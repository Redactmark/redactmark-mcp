---
name: redactmark
description: Use when a task involves reading, summarizing, sharing or editing files that may hold personal data or secrets (contracts, letters, HR or medical records, bank statements, spreadsheets, logs, .env and config files), or when the user asks to redact, anonymize, mask or check a file. Explains how to use Redactmark's tools, and how to set them up if they aren't connected yet.
---

# Working with sensitive files through Redactmark

Redactmark keeps personal data and secrets out of the conversation. Its tools run on the user's computer, read their files, and hand back text in which names, emails, phone numbers, SSNs and other IDs, card and bank numbers, addresses, dates of birth and API keys are replaced by placeholders such as `[NAME_1]`, `[EMAIL_2]` or `[SECRET_1]`. File contents never leave the computer.

## First, check whether Redactmark is connected

Look for tools named `read_sanitized_file`, `find_pii`, `redact_file` and `verify_redaction` (they may be prefixed with the server name `redactmark`).

### If the tools are missing

Don't read the sensitive file yourself. Tell the user Redactmark isn't connected yet and how to add it:

1. It needs Node.js 22.13 or later (https://nodejs.org) and a Redactmark plan: Pro, Lifetime or a 30-Day Pass (https://redactmark.app/pricing/).
2. In a terminal (PowerShell on Windows, Terminal on Mac, any shell on Linux) they run:

   ```
   npx @redactmark/mcp setup
   ```

   It asks for the license key from the receipt email and the folders to protect, then adds Redactmark to Claude Code, Claude Desktop and the other AI apps it finds.
3. In Claude Code they can instead install the plugin that includes the server: `/plugin install redactmark --marketplace Redactmark/redactmark-mcp`.
4. Then they restart the app and ask: "Use Redactmark to list its placeholders."

Full guide: https://redactmark.app/ai-tools/

Only offer to run the setup command for them if they ask; it changes their app settings and needs their license key.

### If the tools are there

- In the folders Redactmark protects, read files with `read_sanitized_file`, never with a plain file-read tool, shell command or editor view. Reading a file directly puts the real values into the conversation, and that can't be undone.
- Work with the placeholders as if they were the values. Never guess, reconstruct or ask the user to paste the real values.
- To give the user something written with placeholders, such as a reply letter, save it with `write_rehydrated_file`: Redactmark puts the real values back on disk, outside the conversation.
- If a tool says the plan is missing or has ended, tell the user and point them to https://redactmark.app/pricing/.

## Tools

- `list_placeholders`: the plan, allowed folders and placeholders so far.
- `read_sanitized_file`: read a text, code, Word, Excel, CSV, PDF or picture file with values masked. Long files come in pages; follow the note at the end.
- `find_pii`: what was found and where (line, page, or cell such as `Clients!B4`), as placeholders.
- `sanitize_text`: mask a piece of text with the session's placeholders.
- `write_rehydrated_file`: save placeholder text to a new file with the real values put back.
- `redact_file`: make a redacted copy (PDF black boxes with the text removed, Word and Excel values replaced, pictures painted over). The original is never changed. Workbooks also take `drop_tabs`, `remove_hidden` and `style: "standin"`.
- `verify_redaction`: check a redacted copy for hidden text, metadata, comments, macros, invisible characters and anything still readable. Run it after every `redact_file` and report the result.

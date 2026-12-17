---
name: redactmark
description: Use Redactmark's tools whenever a task involves reading, summarizing, sharing or editing files that may hold personal data or secrets (contracts, letters, HR or medical records, bank statements, spreadsheets, logs, .env and config files), and whenever the user asks to redact, anonymize, mask or check a file.
---

# Working with sensitive files through Redactmark

Redactmark keeps personal data and secrets out of this conversation. Its tools read files on the user's computer and hand back text in which names, emails, phone numbers, SSNs and other IDs, card and bank numbers, addresses, dates of birth and API keys are replaced by placeholders such as `[NAME_1]`, `[EMAIL_2]` or `[SECRET_1]`. The same value always gets the same placeholder within a session.

## Rules

- In the folders Redactmark protects, read files with `read_sanitized_file`, never with a plain file-read tool, shell command or editor view. Reading a file directly puts the real values into the conversation, and that can't be undone.
- Work with the placeholders as if they were the values. Never guess, reconstruct or ask the user to paste the real values.
- When you write something meant for the user, such as a reply letter or a summary, write it with placeholders and save it with `write_rehydrated_file`. Redactmark puts the real values back on disk, outside the conversation.
- If a tool says the plan is missing or has ended, tell the user and point them to https://redactmark.app/pricing/. Don't try to work around it.

## Tools

- `list_placeholders`: the plan, the allowed folders and the placeholders handed out so far. Start here if unsure what's set up.
- `read_sanitized_file`: read a text, code, Word, Excel, CSV, PDF or picture file with values masked. Long files come in pages; follow the note at the end to read on.
- `find_pii`: list what was found in a file and where (line, page or cell such as `Clients!B4`), as placeholders, without the text.
- `sanitize_text`: mask a piece of text with the session's placeholders before passing it to another tool.
- `write_rehydrated_file`: save text written with placeholders, with the real values put back, to a new text file.
- `redact_file`: make a redacted copy of a file: PDFs get black boxes with the text removed underneath, Word and Excel files have the values replaced, pictures are painted over. The original is never changed. Workbooks also take `drop_tabs`, `remove_hidden` and `style: "standin"`.
- `verify_redaction`: check a redacted copy: hidden text, metadata, comments, macros, invisible characters and anything still readable. Run it after every `redact_file` and report the result.

## Typical requests

- "Summarize contract.pdf": `read_sanitized_file`, then summarize with placeholders.
- "Draft a reply to this letter": read it, draft with placeholders, save with `write_rehydrated_file`.
- "Redact clients.xlsx for the auditor": `find_pii` to show what will go, `redact_file`, then `verify_redaction`.
- "Is it safe to share export.csv?": `find_pii`, and explain what it found by type and place.

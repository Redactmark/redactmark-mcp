# Redactmark for AI tools

Let Claude, Grok Build (formerly Cursor), VS Code, Codex and Gemini CLI read, redact and check your files without seeing the private details in them. This is an MCP server that runs on your computer, and we never upload your files.

```
npx @redactmark/mcp setup
```

You need Node.js 22.13 or later. Reading files masked, masking text and checking redacted copies are free. [Pro](https://redactmark.app/pricing/) adds redacted copies, files with the real details filled in, the same placeholders in every session, and the file guard.

A placeholder such as `[NAME_1]` takes the place of a real value. The same value always gets the same placeholder, so the AI can still tell who’s who without seeing anyone’s name.

**It can only protect files that the app reads through Redactmark.** If the AI app opens a file itself, the AI sees the real details. The file guard, part of Pro, stops that in Claude Code, Codex and some other apps. [See where it works](https://redactmark.app/docs/ai-tools/direct-access/).

| Tool | Plan | What it does |
| --- | --- | --- |
| `read_sanitized_file` | Free | Reads a file with private details replaced by placeholders |
| `sanitize_text` | Free | Masks a piece of text with the same placeholders |
| `find_pii` | Free | Lists what was found and where, with placeholders in place of the real details |
| `list_placeholders` | Free | Lists the placeholders used so far, your plan and your folders |
| `redact_file` | Pro | Saves a redacted copy and reads it back to check it |
| `verify_redaction` | Free | Checks that nothing from the original is left in a redacted copy |
| `list_clean_files` | Free | Lists the redacted copies in your folders that Redactmark made and checked |
| `use_name_map` | Pro | Keeps the same placeholders between sessions |
| `write_rehydrated_file` | Pro | Saves text to a .txt, .csv or .tsv file with the real values put back |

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

When you turn the plugin on, it asks for a license key and a folder to protect. You only need the key
for Pro. Leave both empty if you already ran `npx @redactmark/mcp setup` on this computer, and it uses
the key and folders you chose there. The app keeps the key as a secret setting.

This plugin doesn’t add the file guard. For that, and to save files with the real details filled in, run
`npx @redactmark/mcp setup` with a Pro key.

**Docs:** [set up](https://redactmark.app/docs/ai-tools/set-up/) · [what to ask](https://redactmark.app/docs/ai-tools/use/) · [settings file](https://redactmark.app/docs/reference/settings-file/) · [limits](https://redactmark.app/docs/reference/limits/)

Need help? Email support@redactmark.app or [open an issue](https://github.com/Redactmark/redactmark-mcp/issues).

This repository holds the documentation and the plugin. The server is on npm as [`@redactmark/mcp`](https://www.npmjs.com/package/@redactmark/mcp). See [LICENSE](LICENSE).

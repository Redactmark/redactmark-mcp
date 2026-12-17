# Redactmark for Claude

This plugin teaches Claude to keep personal data and secrets out of the conversation when it works with your files. With Redactmark connected, Claude reads contracts, letters, spreadsheets, PDFs, scans, logs and config files through Redactmark, which runs on your computer and hands back placeholders such as `[NAME_1]` or `[SECRET_1]` instead of names, ID numbers, account numbers and API keys. Claude can also make redacted copies of Word, Excel, PDF and picture files and check them for anything left behind.

This listing contains the skill only. The Redactmark tools themselves run on your computer and are added once with:

```
npx @redactmark/mcp setup
```

You need Node.js 22.13 or later and a Redactmark plan (Pro, Lifetime or a 30-Day Pass). If the tools aren't connected yet, the skill tells Claude to walk you through this instead of reading the file directly.

In Claude Code you can also install the full plugin, skill and tools together, from GitHub:

```
/plugin install redactmark --marketplace Redactmark/redactmark-mcp
```

## What leaves your computer

This skill sends nothing anywhere and runs no code. The Redactmark tools, once set up, keep file contents on your computer. They make two network requests: the license check to api.polar.sh, which sends only the license key, and a daily version check to registry.npmjs.org, which can be turned off with `REDACTMARK_NO_UPDATE_CHECK=1`.

Guide: https://redactmark.app/ai-tools/ · Pricing: https://redactmark.app/pricing/ · Support: support@redactmark.app

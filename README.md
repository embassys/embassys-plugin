# Embassys

Embassys lets your coding agent use your email, calendar, documents and tasks only as you approve. It can also ask other people for theirs, and every use is recorded.

This plugin connects your agent to Embassys' MCP server at `https://app.embassys.ai/mcp`. It has no code of its own.

## Set up

1. Create a free account at [embassys.ai](https://embassys.ai), then connect Gmail, Google Calendar and Docs, Outlook, Todoist or your phone in the Embassys app.
2. Install the plugin:
   - **Cursor:** from the Marketplace, or type `/add-plugin embassys` in chat.
   - **Antigravity:** from the Marketplace, or run `agy plugin install embassys@antigravity-plugins-partners`.
   - **Gemini CLI:** run `gemini extensions install https://github.com/embassys/embassys-plugin`.
3. On first use, sign in to Embassys in the browser window that opens and allow the agent. No API key is needed.

To add the server without the plugin, use the URL `https://app.embassys.ai/mcp`. Any MCP client that supports OAuth can connect to it.

## What your agent can do

- Read and search your email, and send plain-text email.
- List your events or only your busy times, and add events.
- Find, read and write Google Docs.
- Read and update Todoist tasks.
- Ask another person's Embassys for their data. Nothing of theirs reaches your agent until they approve.

Your own requests run at once, unless you set the agent to ask you first or block it from an account. You can see every use under Activity and end any access at any time.

## Privacy and support

- Privacy policy: https://embassys.ai/privacy
- Help: https://embassys.ai/help
- Support: https://embassys.ai/support or hello@embassys.ai

## License

The plugin files are MIT licensed. Using Embassys is subject to its [terms](https://embassys.ai/terms).

# Engage MCP: install guide for AI agents

Engage MCP is a remote server. There is nothing to clone, build or install, and no API key to ask the user for.

## Steps

1. Add this server to the client's MCP settings:

   - URL: `https://mcp.byengage.com/mcp`
   - Transport: Streamable HTTP
   - Authentication: OAuth 2.1 (dynamic client registration and PKCE). The client registers itself; no client ID or secret is needed.

   For Cline, add to `cline_mcp_settings.json`:

   ```json
   {
     "mcpServers": {
       "engage": {
         "type": "streamableHttp",
         "url": "https://mcp.byengage.com/mcp",
         "disabled": false
       }
     }
   }
   ```

2. On first connection the client opens the Engage sign-in page in the browser. Ask the user to sign in (or create a free Engage account) and approve access.

3. Confirm the connection by calling `byengage_account_get_overview`. It returns the user's profile and plans.

## Notes

- Tools are prefixed `byengage_` and cover Engage Decks, Engage Posts, Engage Chats, Engage Calls and the Engage account.
- Nothing is published to social media and no message is sent automatically. Posts and replies are saved as drafts.
- If the connection returns 401, the sign-in was not completed. Reconnect and finish the sign-in in the browser.

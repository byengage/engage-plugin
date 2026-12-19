<p align="center">
  <img src="assets/logo.svg" width="96" alt="Engage logo">
</p>

<h1 align="center">Engage MCP</h1>

<p align="center">
  Official remote MCP server for the Arabic-first <b>Engage (انجيج)</b> suite:<br>
  <b>Engage Decks · Engage Posts · Engage Chats · Engage Calls</b>
</p>

<p align="center">
  <a href="https://byengage.com/mcp">Docs</a> ·
  <a href="https://byengage.com">Website</a> ·
  <a href="#العربية">العربية</a>
</p>

---

Ask your AI assistant to build an interactive Arabic or English presentation, design a poster or a carousel with real PNG previews, draft a reply to a customer, or open a meeting room. The work is saved in your own Engage account, ready to open, edit and present.

- **Remote, nothing to install.** One URL: `https://mcp.byengage.com/mcp` (Streamable HTTP).
- **Secure sign-in.** OAuth 2.1 with PKCE and dynamic client registration. You approve access on account.byengage.com and can disconnect any assistant at any time.
- **Arabic-first.** Right-to-left layouts, Arabic fonts and natural Arabic copy, with full English support.
- **Safe by default.** Nothing is published to social media and no message is sent on your behalf. Posts and replies are saved as drafts for you to review.

## Connect

Server URL:

```
https://mcp.byengage.com/mcp
```

On first use your client opens the Engage sign-in page. Sign in or create an account, approve access, and you are connected.

### Claude (claude.ai and Claude Desktop)

Settings > Connectors > Add custom connector, then paste the server URL.

### Claude Code

```bash
claude mcp add --transport http engage https://mcp.byengage.com/mcp
```

### ChatGPT

Settings > Apps and Connectors > Advanced settings, turn on Developer mode, then create a connector with the server URL and OAuth authentication.

### Cursor

`~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "engage": {
      "url": "https://mcp.byengage.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`

```json
{
  "servers": {
    "engage": {
      "type": "http",
      "url": "https://mcp.byengage.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/byengage/engage-plugin
```

Or add it to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "engage": {
      "httpUrl": "https://mcp.byengage.com/mcp"
    }
  }
}
```

### Cline

MCP Servers > Remote Servers, name it `engage` and paste the server URL. Or add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "engage": {
      "type": "streamableHttp",
      "url": "https://mcp.byengage.com/mcp"
    }
  }
}
```

### Windsurf and Antigravity

```json
{
  "mcpServers": {
    "engage": {
      "serverUrl": "https://mcp.byengage.com/mcp"
    }
  }
}
```

## Try it

- "Create a 10-slide Arabic presentation in Engage Decks about our quarterly plan, with a live poll at the end."
- "Design a 5-slide Arabic carousel in Engage Posts with tips for small online stores, and show me the previews."
- "Make a poster announcing our weekend offer in my brand colours."
- "Save a reply draft in Engage Chats thanking the customer for their order."
- "Open an Engage Calls room for a meeting now and give me the link."

## Tools

| Tool | Product | What it does | Access |
|---|---|---|---|
| `byengage_decks_list_options` | Engage Decks | List themes, slide kinds and your presentations | read |
| `byengage_decks_create` | Engage Decks | Create a presentation in your library | write |
| `byengage_decks_get` | Engage Decks | Read a presentation you own | read |
| `byengage_decks_edit` | Engage Decks | Edit, add, move or delete slides, change theme or fonts | write |
| `byengage_decks_get_links` | Engage Decks | Get the editor link and a slide summary | read |
| `byengage_decks_search_images` | Engage Decks | Search free, licensed and modest stock photos | read |
| `byengage_posts_list_options` | Engage Posts | List templates, fonts, your saved brand and plan | read |
| `byengage_posts_create_poster` | Engage Posts | Create a poster draft with a PNG preview | write |
| `byengage_posts_create_carousel` | Engage Posts | Create a 2 to 10 slide carousel draft with PNG previews | write |
| `byengage_posts_edit_design` | Engage Posts | Edit a design draft and return the updated preview | write |
| `byengage_posts_preview` | Engage Posts | Render a PNG preview of any slide in a draft | read |
| `byengage_posts_schedule_draft` | Engage Posts | Save post text and a schedule plan as a draft (never auto-publishes) | write |
| `byengage_chats_get_overview` | Engage Chats | Read your Engage Chats status and public page | read |
| `byengage_chats_save_reply_draft` | Engage Chats | Save a reply draft for your review (never auto-sends) | write |
| `byengage_calls_get_status` | Engage Calls | Read your plan status and recent rooms | read |
| `byengage_calls_create_room` | Engage Calls | Create an instant meeting room with a join link | write |
| `byengage_account_get_overview` | Engage Account | Read your profile, plans and business context | read |

Every tool carries MCP safety annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).

## Plugin and skills

This repository is also an Antigravity plugin and a Gemini CLI extension. The `skills/` folder holds guided workflows that call the tools above:

| Skill | Purpose |
|---|---|
| `byengage-decks-create` | Plan and create a presentation, then return the editor link |
| `byengage-decks-edit` | Make targeted edits to an existing presentation |
| `byengage-posts-create-poster` | Design a poster and check the PNG preview |
| `byengage-posts-create-carousel` | Design a carousel and check every slide |
| `byengage-posts-schedule` | Prepare post text and a schedule draft |
| `byengage-chats-overview` | Review Engage Chats and save reply drafts |
| `byengage-calls-create-room` | Create a meeting room and share the link |
| `byengage-account-profile` | Load your Engage account and business context |

## Privacy and plans

Engage MCP only reaches the account you sign in with, using the scopes you approve. Usage follows your Engage plan. See the [privacy policy](https://engagedecks.com/privacy) and [terms](https://engagedecks.com/terms).

---

## العربية

**Engage MCP** هو الخادم الرسمي الذي يربط مساعدك الذكي بمنظومة **انجيج** العربية أولاً: **Engage Decks · Engage Posts · Engage Chats · Engage Calls**.

اطلب من مساعدك أن يصنع عرضاً تفاعلياً بالعربية أو الإنجليزية، أو يصمّم بوستراً أو كاروسيلاً مع معاينة حقيقية، أو يكتب مسودة رد لعميل، أو يفتح غرفة اجتماع. يُحفظ كل شيء في حسابك على انجيج جاهزاً للفتح والتعديل والعرض.

- **بلا تثبيت:** رابط واحد `https://mcp.byengage.com/mcp`.
- **دخول آمن:** توافق على الصلاحيات في account.byengage.com، وتفصل أي مساعد متى شئت.
- **آمن افتراضياً:** لا ينشر شيئاً على حساباتك ولا يرسل رسالة نيابة عنك؛ المنشورات والردود تُحفظ مسودات لمراجعتك.

ألصق الرابط في إعدادات الموصلات (Connectors) في مساعدك، أو استخدم الإعدادات الجاهزة أعلاه، ثم سجّل الدخول بحسابك في انجيج.

## License

[MIT](LICENSE) © Engage

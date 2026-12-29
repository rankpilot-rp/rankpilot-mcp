<img src="logo.png" alt="Rankpilot logo" width="96">

# Rankpilot.dev - SEO Autopilot

Rankpilot: SEO articles on autopilot. Rankpilot plans, writes and publishes them for your website every day. Connect it to Claude to run your content by chatting.

**Articles:** see your content calendar, read and improve articles, swap dates, change keywords, start today's article and publish it to your connected website.

**Results:** ask about your visitors, Google searches, your best articles, keyword ideas, and which language would reach more people.

**Website:** see what is wrong with your site and how to fix it, and check if ChatGPT, Gemini and Claude mention your business.

**Settings:** change your business profile, writing voice, article sections and publishing days. Invite or remove team members, and see your plan, referrals and RSS feed link.

Claude shows you what will happen and asks for your yes before it publishes, replaces your calendar, changes your settings or changes your team. It cannot charge you, add or remove websites and languages, cancel your plan, or change your card or password. For those it gives you the link to your Rankpilot dashboard.

The same rules as in the dashboard apply: one new article a day for each language. You need a Rankpilot account with an active plan or free trial. You can disconnect at any time in Rankpilot under **AI Apps**.

## Server

| | |
|---|---|
| Address | `https://rankpilot.dev/api/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your Rankpilot account. No API key. |

The server is hosted by Rankpilot. This repository holds only the connection files, not the server code.

## Connect

### Claude

1. Open [Rankpilot in the Claude directory](https://claude.ai/directory/rankpilot-dev).
2. Click **Connect to Claude** or **Add**, whichever you see.
3. Sign in to Rankpilot and click **Allow**.
4. In a chat, click **+**, then **Connectors**, and turn Rankpilot on.

### Claude Code

```bash
claude mcp add --transport http rankpilot https://rankpilot.dev/api/mcp
```

Then run `/mcp` in Claude Code, choose **rankpilot** and sign in.

### Other apps

Setup guides: [ChatGPT](https://rankpilot.dev/helpcenter/mcp/chatgpt), [Grok](https://rankpilot.dev/helpcenter/mcp/grok), [Cursor](https://rankpilot.dev/helpcenter/mcp/cursor).

## Try asking

- What articles are planned for this week?
- Make the introduction of today's article shorter.
- Which keywords are on page 2 of Google?
- What is wrong with my website?
- Publish today's article on my website.

## Help

- [Claude MCP page](https://rankpilot.dev/features/claude-mcp)
- [Help article](https://rankpilot.dev/helpcenter/mcp/claude)
- [Privacy policy](https://rankpilot.dev/privacy-policy)
- [Terms of service](https://rankpilot.dev/terms-of-service)
- Support: info@rankpilot.dev

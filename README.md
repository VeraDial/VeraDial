# VeraDial

**AI receptionist for small businesses.**

VeraDial gives small businesses a real US or Canadian business number with Vera, an AI receptionist that answers calls and texts 24/7. Calls, screening summaries, voicemail transcripts, messages, contacts, and receptionist settings stay accessible in one account.

[Website](https://veradial.com) · [Try the live demo](https://veradial.com/demo?start=live) · [Reddit community](https://www.reddit.com/r/VeraDial/)

## Connect VeraDial to your AI assistant

VeraDial's read-only MCP connector lets customers securely read their own business line from Claude, ChatGPT, or any MCP-compatible agent. It uses OAuth 2.1 with the customer's existing VeraDial login—no API keys—and access stays scoped to that customer's account.

- [AI agent connector overview](https://veradial.com/for-agents)
- [Connector setup guide](https://veradial.com/help/connect-ai-assistant)
- [Installable VeraDial agent skill](https://github.com/VeraDial/veradial-agent-skill)

```bash
npx skills add https://github.com/VeraDial/veradial-agent-skill --skill veradial-receptionist
```

## What VeraDial handles

- 24/7 AI call and text reception
- Real US and Canadian business numbers
- Call screening, voicemail, transcripts, and summaries
- Outbound AI calling from verified business caller ID

Built in Toronto by [VeraDial Inc.](https://veradial.com/about) · Founded by [Graham Thomson](https://github.com/gthomson16)

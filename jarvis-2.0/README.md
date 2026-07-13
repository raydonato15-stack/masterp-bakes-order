# 🤖 Jarvis 2.0 — The Ultimate AI Personal Assistant

A voice + Telegram powered AI executive assistant built inside **n8n**. It understands,
remembers, delegates, and gets things done — just like Iron Man's JARVIS.

## How it works

1. **You send a text or voice message** to your bot via Telegram.
2. **Voice is transcribed automatically** with OpenAI Whisper.
3. **Jarvis understands the intent** (GPT-4o brain + conversation memory + a witty,
   subtly British personality).
4. **He selects the right child agent/tool** and delegates.
5. **The task is executed instantly.**
6. **Jarvis replies with text** — and with **voice** (ElevenLabs) if you spoke to him.

## The multi-agent ecosystem (Jarvis delegates, you relax)

| Child agent | Tool node(s) | What it does |
|---|---|---|
| 📧 Email Agent | `send_email`, `read_emails` | Draft, send, search & summarize Gmail |
| 📅 Calendar Agent | `create_calendar_event`, `get_calendar_events` | Schedule meetings, check availability |
| 👤 Contact Agent | `search_contacts` | Resolve names → emails/phone numbers |
| 🌐 Research Agent | `web_search` (SerpAPI), `wikipedia` | Competitor research, topic summaries, live data |
| 💵 Expense Agent | `log_expense` | Append expenses to a Google Sheet |
| 🧮 Calculator Agent | `calculator` | Math, pricing, conversions, logic |

Memory Buffer keeps context per Telegram chat (last 20 exchanges), so Jarvis
remembers names, preferences, and ongoing tasks like a real assistant.

## Setup

### 1. Import the workflow
In n8n: **Workflows → Import from File** → select `Jarvis_2.0_Workflow.json`.

### 2. Create your Telegram bot
1. In Telegram, message **@BotFather** → `/newbot` → follow the prompts.
2. Copy the bot token and create a **Telegram API** credential in n8n.
3. Assign that credential to the **Telegram Trigger**, **Download Voice Message**,
   **Send Text Reply**, and **Send Voice Reply** nodes.

### 3. Connect credentials
| Node(s) | Credential |
|---|---|
| OpenAI Whisper, OpenAI Chat Model | OpenAI API key |
| `send_email`, `read_emails` | Gmail OAuth2 |
| `create_calendar_event`, `get_calendar_events` | Google Calendar OAuth2 |
| `search_contacts` | Google Contacts OAuth2 |
| `log_expense` | Google Sheets OAuth2 |
| `web_search` | SerpAPI key (free tier available) |
| 11Labs Voice Engine (TTS) | Paste your ElevenLabs API key into the `xi-api-key` header |

### 4. Configure the expense sheet
Create a Google Sheet with columns **Date, Category, Amount, Description**, then
select the spreadsheet and tab in the `log_expense` node.

### 5. Pick Jarvis's voice (optional)
The TTS node uses ElevenLabs voice `21m00Tcm4TlvDq8ikWAM` (Rachel) by default.
Swap the voice ID in the URL for any voice from your ElevenLabs voice library —
a posh British one is strongly encouraged.

### 6. Activate
Toggle the workflow **Active**, then message your bot:

> "Jarvis, schedule a meeting with Alex tomorrow at 10 AM."
>
> *"Certainly, Sir. Meeting scheduled with Alex tomorrow at 10:00 AM. Consider it done."*

## Customizing the personality

Open the **Jarvis** agent node → System Message. Tune the humor level, how he
addresses you, response length, or add your own rules. Add more child agents by
attaching additional tool nodes to the agent's Tools input.

## Notes

- Anthropic Claude can be swapped in as the brain: replace the **OpenAI Chat Model**
  node with an **Anthropic Chat Model** node (Whisper is still used for transcription).
- Voice replies are only sent when you sent a voice message; text replies are always sent.
- All actions execute without confirmation by design — Jarvis only asks when
  information is genuinely missing.

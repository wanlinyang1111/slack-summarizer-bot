# Slack AI Summarizer Bot

An AI-powered Slack bot that aggregates scattered messages from threads or channels into structured summaries with action items, decisions, and open questions.

## Problem

Teams use Slack threads for async collaboration, but conversations become scattered. Decision-makers end up with fragmented context across many messages.

## Solution

A Slack bot that lets users invoke `/summarize` to generate a consolidated summary with:
- **Action Items** — who should do what
- **Key Decisions** — what was agreed
- **Context Summary** — background for decision-makers
- **Open Questions** — unresolved items

## Tech Stack

- **Language:** Python 3.13+
- **Slack SDK:** `slack-bolt`
- **AI:** Anthropic Claude API
- **Deployment:** Railway (planned)

## Status

🚧 In active development (Week 1 of 8-week build).

## Setup

```bash
# Clone
git clone https://github.com/wanlinyang1111/slack-summarizer-bot.git
cd slack-summarizer-bot

# Set up environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configure
cp .env.example .env
# Fill in your tokens in .env

# Run
python src/app.py
```

## Roadmap

- [x] Week 1: Project setup & Slack integration
- [ ] Week 2: Message extraction & slash command
- [ ] Week 3: Claude API integration
- [ ] Week 4: Slack formatting & UX
- [ ] Week 5: Error handling & tests
- [ ] Week 6: Deployment
- [ ] Week 7: Testing & refinement
- [ ] Week 8: Documentation

## Author

Wan-Lin Yang ([GitHub](https://github.com/wanlinyang1111) · [LinkedIn](https://linkedin.com/in/wan-lin-yang))
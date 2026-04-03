# Fingerschmaus × Reels Planner

An AI-powered Instagram Reels planning tool built for **Fingerschmaus**, a börek, matcha & coffee café in Augsburg, Germany.

---

## What it does

The tool analyzes current Instagram and TikTok trends and generates a weekly Reels plan tailored to the café's brand. Each plan includes:

- 2 current trends with explanations on why they fit the brand
- 2 ready-to-film Reels concepts with hooks, filming tips and captions
- One-click caption copy for Instagram

## Why I built this

Fingerschmaus has a strong visual identity and an engaged Gen Z audience (18–28), but content ideation was taking too much time each week. I designed this tool as part of a broader AI-assisted social media workflow to reduce planning time from hours to minutes.

## How it works

- Frontend: vanilla HTML, CSS, JavaScript
- AI: Claude API (`claude-sonnet-4-20250514`) with web search enabled for real-time trend research
- The prompt is crafted with the café's brand voice, target audience and content pillars baked in — so every output is on-brand without manual editing

## Context

This project is part of a social media management system I developed for Fingerschmaus, which also includes:

- A brand content brief (tone, audience, content pillars)
- A weekly content calendar template
- Caption and hashtag generation prompts

## Stack

```
HTML · CSS · JavaScript · Claude API · Netlify
```

## Note

The live version requires an Anthropic API key set as an environment variable. The tool was designed to run inside Claude.ai where API access is handled natively.

---

*Built as a real-world AI workflow project for a local Augsburg café.*

# AI Viral Video Script Generator

A modern, dark-themed Next.js web app that generates viral-ready short-form video content for:
- TikTok
- Instagram Reels
- YouTube Shorts

Enter a topic/idea and get:
- A strong 0-3 second **hook**
- A structured **script** (intro/body/CTA)
- An engaging **caption** with hashtags

Built with:
- Next.js 14 (App Router)
- Tailwind CSS
- shadcn/ui-style components
- OpenAI API (`gpt-4o`)

## Features

- Single-page, mobile-friendly UI
- Platform selector that adjusts style + target length
- Copy-to-clipboard for hook, script, and caption
- Loading states and robust error handling
- Viral-oriented prompt engineering (curiosity gap, pattern interrupts, social framing, CTA optimization)
- Vercel-ready deployment (no special config required)

## Quick Start

1. Install dependencies:

```bash
npm install
```

2. Create env file:

```bash
cp .env.example .env.local
```

Then set your key in `.env.local`:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

3. Run dev server:

```bash
npm run dev
```

4. Open:

```text
http://localhost:3000
```

## API

### `POST /api/generate`

Request body:

```json
{
  "idea": "my short video topic",
  "platform": "tiktok"
}
```

`platform` can be one of:
- `tiktok`
- `instagram`
- `youtube`

Response:

```json
{
  "hook": "Stop scrolling if you're still doing this wrong...",
  "script": "Intro line...\nBody line 1...\nBody line 2...\nCTA line...",
  "caption": "This one shift changes everything. #creator #tiktoktips #viral"
}
```

## Deploy on Vercel

1. Push project to GitHub
2. Import into Vercel
3. Add environment variable:
   - `OPENAI_API_KEY`
4. Deploy

No additional configuration required.

## Notes

- The API route uses OpenAI Chat Completions with `gpt-4o` and JSON output mode.
- If you hit API limits/errors, the UI shows actionable error messages.
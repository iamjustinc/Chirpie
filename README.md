# Chirpie

Chirpie is a news companion that turns a headline into a short, chat-style conversation. Instead of reading a full article, you get a friendly opener, the key points, why it matters, and buttons to dig deeper, all in a message thread with a tone you pick.

> **Status: prototype.** The chat digest, AI story rewriting, live Guardian search and theming work. Sign-in/sign-up are simulated (no accounts or database), and preferences are stored only in your browser.

## Who it's for

People who want to stay roughly informed about general news, pop culture, tech and finance but don't read long articles. The product bet is that **format and tone** are as important as summarization: a casual, conversational digest is easier to come back to every day.

## What you can do

- **Onboard** by picking interests, a tone (Gen Z, casual or professional) and a theme.
- **Read a digest** (`/digest`): stories arrive as chat bubbles with a typing indicator, key points, a "why it matters" line and source links.
- **Ask for more** on any story: one-line recap, why it matters, hear more, and other follow-up actions (`/api/story-action`).
- **Search for a topic** in the chat ("anything new with Taylor Swift?"). The app queries The Guardian, can correct the query with OpenAI, and rewrites the top result in Chirpie's voice.
- **Try the demo** (`/demo`): starts with built-in sample stories, then "Try live AI" rewrites real stories one at a time.
- **Change themes** and account preferences (`/account`).

## How it works

1. A raw story (from The Guardian or a small set of curated local stories) is normalized into a fixed input shape.
2. `POST /api/transform` sends it to OpenAI with a strict system prompt and validates the response against a Zod schema (`lib/ai/schemas/chirpie-transform.ts`).
3. A "gravity check" (`lib/ai/gravity-check.ts`) detects serious stories (deaths, disasters, violence) and switches to a measured tone instead of a playful one.
4. Output is sanitized and turned into chat messages in the UI.

If `OPENAI_API_KEY` is missing or the call fails, every AI route falls back to a deterministic rewrite built from the story text, so the app still runs. Responses are tagged `mock` in that case.

## Tech stack

Next.js 14 (App Router) · React · TypeScript · Tailwind CSS · Framer Motion · Radix UI · Zod · OpenAI API · The Guardian Open Platform API

## Run it locally

```bash
npm install
npm run dev
```

Open http://localhost:3000. Optional environment variables, in `.env.local`:

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Enables live AI rewriting and follow-ups. Without it, deterministic fallbacks are used. |
| `OPENAI_TRANSFORM_MODEL` | Model for story rewriting (default `gpt-4o`). |
| `OPENAI_ACTION_MODEL` | Model for follow-up actions (default `gpt-4o-mini`). |
| `GUARDIAN_API_KEY` | Enables live story suggestions and search. Without it, curated local stories are used. |

## What's mocked or unfinished

- **Authentication is simulated.** The sign-in and sign-up forms just navigate to the digest; there are no user accounts.
- **No backend storage.** Preferences and theme live in `localStorage`.
- **Limited live content.** The Guardian is the only live source. A NewsAPI adapter exists in `lib/content/sources/` but isn't wired in, and the offline set contains about ten curated stories.
- **No scheduled daily/weekly digests** yet; the digest is assembled when you open it.
- No automated tests.

## Project layout

```text
app/            pages (landing, onboarding, digest, demo, account, auth) and API routes
components/     digest chat UI, landing sections, onboarding, theme switcher
lib/ai/         prompts, schemas, transform, gravity check, follow-up actions
lib/content/    story sources (Guardian, curated), normalization
fixtures/       sample transform inputs/outputs
```

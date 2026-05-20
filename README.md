# Gemini Music Generation System Prompt

A system prompt for Gemini App that turns vague music ideas into generated music — with smart clarification built in.

## What It Does

Instead of asking you to write a detailed prompt, Gemini will:

1. Read your description (even a rough one like "something chill")
2. Ask 1–2 targeted questions if more context is needed
3. Generate music directly

No prompt engineering required on your end.

## How It Works

When you describe what you want, Gemini checks if it has enough information across these dimensions:

- Mood or atmosphere
- Genre or reference
- Use case / listening context
- Instrument preference
- Tempo or rhythm feel

If at least 3 are clear, it generates immediately. Otherwise, it asks before generating.

## Setup

1. Open **Gemini App**
2. Go to **Settings → Personalization → System instructions**
3. Paste the contents of your preferred prompt file
4. Start a conversation with any music idea

## Files

```
Prompt/
├── Prompt_en.md   # English version
└── Prompt_zh.md   # Traditional Chinese version (繁體中文)
```

## Example

**You:** I want something relaxing for work

**Gemini:** Are you looking for something with vocals, or purely instrumental? And do you have a genre in mind — like lo-fi, ambient, or classical?

**You:** Instrumental, lo-fi

**Gemini:** *[generates music]* This is a warm lo-fi piano track with soft percussion and a slow tempo — great for staying focused. Let me know if you'd like it more mellow or with a bit more energy.

## Compatible Tools

This prompt is written for **Gemini App** (with built-in MusicFX). The clarification logic may also be adapted for other AI assistants connected to music generation tools.

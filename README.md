<p align="center">
  <img src="docs/images/banner.png" alt="Confidence check. Know when your AI is guessing. Three chats asked the same question give three different calorie counts, and the result is labelled Confidence: 1/3 · Guessing." width="100%">
</p>

<p align="center"><i>Ask an AI the same question three times. If it knows, you get the same answer every time.<br>If it's guessing, the answer changes. This makes it check that before it answers you.</i></p>

If you came here from my reel: this is the free skill I mentioned. It's yours to use and change.

It works in **Claude, ChatGPT, Gemini, and any other AI tool** where you can give it standing instructions.

## How it works

<img src="docs/images/how-it-works.png" alt="Three steps: you ask something factual, it answers three times quietly, then it compares the three and scores itself." width="100%">

1. **You ask something factual.** A number, a date, a name, a price, a count, a quote: anything with one right answer.
2. **It answers three times, quietly.** Before you see anything, it drafts three separate answers in its head, as if each were a new chat.
3. **It compares them and scores itself.** Then it tells you how sure it is, in one short line at the end of the reply.

You don't change how you ask. Opinions, writing, code and casual chat are left alone.

## The three scores

<img src="docs/images/scores.png" alt="3/3 Sure: all three drafts land in the same place. 2/3 Fairly sure: two agree, one is off. 1/3 Guessing: all three are different." width="100%">

| Score | What happened | What it does |
|---|---|---|
| **3/3 · Sure** | All three drafts gave the same answer | Answers normally |
| **2/3 · Fairly sure** | Two agreed, one didn't | Gives the majority answer and tells you what to double-check |
| **1/3 · Guessing** | All three were different | Shows all three, gives a best guess marked as a guess, and tells you exactly where to check |

## What it looks like

<img src="docs/images/examples.png" alt="Two example replies. What's the capital of Australia? Canberra, Confidence 3/3 Sure. How many calories are in one cutting chai? Confidence 1/3 Guessing: I got 45, 70 and 110, check a nutrition app or the label." width="100%">

## Install

**Claude** (claude.ai, the Claude app or Claude Code)
- **claude.ai or the app:** zip the `confidence-check` folder and upload it under Skills in your settings.
- **Claude Code:** put the `confidence-check` folder in `~/.claude/skills/`.

**ChatGPT**
- Copy the text from [`chatgpt-custom-instructions.txt`](chatgpt-custom-instructions.txt) into Settings → Personalization → Custom instructions.

**Gemini**
- Create a Gem and paste the same text as its instructions.

**Antigravity, Cursor or any other AI tool**
- Paste the same text into the tool's rules or custom-instructions box. It's plain instructions, so it works anywhere you can give the AI standing instructions.

## What's in here

```
confidence-check/
  SKILL.md                         the skill (Claude, and tools that read skill folders)
chatgpt-custom-instructions.txt    the same idea as paste-in text (ChatGPT, Gemini, anything)
```

## Honest limits

- **It isn't proof.** Three drafts inside one chat aren't fully independent, and a model can be consistently wrong.
- For anything important (health, money, legal), check a real source.
- The cleanest test is still the manual one: **ask again in a new chat**.

## Why agreement, not a percentage

AI models are overconfident when they just state a confidence number. Comparing several of their own answers works better:
- [Xiong et al. 2023](https://arxiv.org/abs/2306.13063)
- [Anthropic, Language Models (Mostly) Know What They Know](https://www.anthropic.com/research/language-models-mostly-know-what-they-know)

---

Made by Kaizar Raja · [@kaizar.now](https://www.instagram.com/kaizar.now/) · MIT license, free to use, change and share.
<sub>The example answers in the images are illustrations of the format.</sub>

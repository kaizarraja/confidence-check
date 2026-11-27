# Confidence check: know when your AI is guessing

Ask an AI the same question three times. If it knows the answer, you get the same answer every time. If it's guessing, the answer changes each time you ask.

This makes your AI (Claude, ChatGPT, Gemini, anything) do that check **before** it answers, and label the reply:
- **Confidence: 3/3 · Sure:** all three of its answers matched.
- **Confidence: 2/3 · Fairly sure:** two matched; it tells you where to double-check.
- **Confidence: 1/3 · Guessing:** none matched; it shows you the spread, its best guess, and where to check.

## Install
**Claude (claude.ai, the Claude app, or Claude Code):** add the `confidence-check` folder as a skill. In claude.ai or the app, zip the folder and upload it under Skills in your settings. In Claude Code, put the folder in `~/.claude/skills/`.

**ChatGPT:** copy the text in `chatgpt-custom-instructions.txt` into Settings → Personalization → Custom instructions.

**Gemini:** create a Gem and paste the same text as its instructions.

**Antigravity, Cursor, or any other AI tool:** paste the same text into the tool's rules or custom-instructions box. It's plain instructions, so it works anywhere you can give the AI standing instructions.

## Honest limits
- **It isn't proof.** Three drafts inside one chat aren't fully independent, and a model can be consistently wrong.
- For anything important (health, money, legal), check a real source.
- The cleanest test is still the manual one: **ask again in a new chat**.

## Why agreement, not a percentage
Research finds AI models are overconfident when they just state a confidence number. Comparing several of their own answers works better:
- [Xiong et al. 2023](https://arxiv.org/abs/2306.13063)
- [Anthropic, Language Models (Mostly) Know What They Know](https://www.anthropic.com/research/language-models-mostly-know-what-they-know)

Made by Kaizar Raja · @kaizar.now · free to use and share.

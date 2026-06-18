<p align="center">
  <strong>Alchemist Translator Skill</strong>
</p>

<p align="center">
  <em>Alchemist-grade translation for AI agents.<br/>
  Not a mirror that reflects words, but an alchemist that rebirths meaning.<br/>
  High-quality translation between Chinese and English.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/type-Agent%20Skill-8B5CF6" alt="Agent Skill" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
</p>

---

## Quick Start

### For AI Agents

This skill follows the standard agent-skill layout. Clone it directly into your
shared skills directory so any supported agent can discover it:

```bash
# Clone into the shared skills directory
git clone https://github.com/BingWuJ/alchemist-translator.git ~/.agents/skills/alchemist-translator
```

That's it. Your agent reads `SKILL.md` and gains alchemist-grade translation
capabilities. No build step, no dependencies.

Supported agents that consume the `~/.agents/skills/` layout: **Pi**, **Claude Code**,
**Factory Droid**, and any agent that honors the `name` / `description` front-matter
in `SKILL.md`.

### For Humans

You don't need an agent to use it either. `SKILL.md` is a plain-Markdown prompt you
can paste into any LLM, or read as a translation-style guide:

```bash
git clone https://github.com/BingWuJ/alchemist-translator.git
cat alchemist-translator/SKILL.md
```

---

## What is this?

**Alchemist Translator Skill** is a translation system prompt for AI agents. It
upgrades an agent's translation from mechanical word-mapping into
**soul-level rebirth** of meaning.

Most translation tools chase literal equivalence: word-for-word fidelity that is
technically "correct" yet emotionally dead. This skill pursues something else
entirely — finding the "spiritual twin" of a text in the target language: the
phrase that makes a native reader pause, then smile, and say *"that's exactly
right."*

### Value hierarchy

| Priority over | What it beats |
|:---|:---|
| **Mood & imagery resonance** | Literal word correspondence |
| **Evoking connection** | Mere accurate delivery |
| **Cultural reconstruction** | Mechanical conversion |
| **Lingering aftertaste** | Being obvious at a glance |

The guiding principle: *like a poet catching moonlight, not an astronomer
measuring the moon.* Find the "wormhole" between two languages — it looks like
the long way around, but it's actually the shortest.

### When it triggers

Whenever the user asks to translate text, convert content between languages,
polish foreign-language phrasing, or do anything involving language conversion.
Primarily **Chinese ⇄ English**, with best-effort support for other languages.

### Default behavior

- **Source detection** — auto-detects the language of the input text.
- **Default target** — Chinese input → English; English input → Chinese; user
  unspecified → defaults to Chinese → English.
- **Style adaptation** — full poetic license for literature/poetry, natural and
  efficient for emails/conversation, "precision with grace" for technical docs,
  and high-impact creative rewriting for slogans/branding.
- **Format preserved** — line breaks, quotation marks, and list structure are
  kept in the translation.

The one rule it never breaks: *better no translation than a wrong one.*

---

## Directory Structure

```
alchemist-translator/
├── SKILL.md        # Skill definition (read by agents)
├── README.md       # This file
├── LICENSE         # MIT
└── .gitignore
```

A single-file skill by design — the entire craft lives in `SKILL.md`.

---

## License

[MIT](./LICENSE) © [BingWuJ](https://github.com/BingWuJ)

# Claude Skills Starter Kit

**From random prompts to a self-learning AI ecosystem.**

This is a starter kit for building a personal AI system using Claude skills. Instead of typing disconnected prompts and starting from scratch every session, these skills teach AI how you work — and it gets better over time.

I'm not claiming to be an expert. I'm a solo consultant who switched from ChatGPT to Claude three weeks ago and started building this system for my own business. It's already changed how I work. These are the foundational skills that make it possible.

This repo is the beginning of transforming scattered prompts into a self-learning ecosystem. It's free, it's open source, and I hope it helps you build something similar.

---

## What's Inside

Three foundational skills that work together:

| Skill | What It Does |
|-------|-------------|
| **Brand Identity** | Teaches AI your visual and verbal identity — colors, fonts, tone of voice, formatting rules. Every output stays consistent. |
| **Learning Log** | Captures corrections and preferences automatically. AI remembers what went wrong and never makes the same mistake twice. |
| **Session Memory** | Logs what happened in each session. Next time you start a conversation, AI picks up where you left off. |

These three skills form the foundation. Once they're in place, every new skill you build benefits from them — your AI already knows your brand, remembers your preferences, and has context from yesterday.

---

## How Skills Work

A skill is a markdown file. That's it.

It's a structured set of instructions that teaches AI how to handle a specific task — your way. No code. No API. No plugins required. Just a `.md` file that AI reads at the start of a task.

```
skills/
├── brand-identity/
│   └── SKILL.md          # Your visual and verbal identity
├── learning-log/
│   └── SKILL.md          # Self-improving memory system
├── session-memory/
│   └── SKILL.md          # Cross-session continuity
└── (your future skills here)
```

Skills are not Claude-specific. They work with any LLM that can read text files — Claude, ChatGPT, Copilot, Gemini. The format is universal.

---

## Getting Started

### 1. Clone this repo

```bash
git clone https://github.com/lukasreese/claude-skills-starter-kit.git
```

### 2. Customize the skills

Each skill contains placeholder sections marked with `[YOUR ...]` that you need to fill in. The skills will also ask you setup questions on first use.

Start with **Brand Identity** — it takes 10 minutes to fill in your colors, fonts, and tone of voice. The other skills reference it.

### 3. Point Claude at the folder

In Claude Desktop or Cowork, point your session to the folder containing your skills. Claude reads the skill files and applies them automatically.

### 4. Start working

That's it. As you work, the learning log captures your corrections. The session memory logs your progress. Your AI gets smarter every day.

---

## How They Connect

```
┌─────────────────┐
│  Brand Identity  │ ← Every skill references this for consistent output
└────────┬────────┘
         │
┌────────▼────────┐     ┌──────────────────┐
│  Learning Log   │ ◄──►│  Session Memory   │
│ (what to do)    │     │ (what happened)   │
└─────────────────┘     └──────────────────┘
         │                        │
         └────────┬───────────────┘
                  ▼
         ┌────────────────┐
         │  Your AI gets  │
         │  better over   │
         │  time          │
         └────────────────┘
```

- **Brand Identity** is the foundation — both other skills reference it
- **Learning Log** captures HOW you like things done (timeless preferences)
- **Session Memory** captures WHAT happened (chronological events)
- Together, they create an AI that knows your standards, remembers your corrections, and never loses context

---

## Customization Guide

### Brand Identity
Open `skills/brand-identity/SKILL.md` and fill in:
- Your name and business name
- Primary and secondary colors (hex codes)
- Font preferences
- Tone of voice descriptors
- Formatting rules for your deliverables

### Learning Log
Open `skills/learning-log/SKILL.md` and update:
- The storage path to match your folder structure
- Topic categories relevant to your work
- Any initial learnings you want to seed

### Session Memory
Open `skills/session-memory/SKILL.md` and update:
- The storage path for memory files
- Context sources specific to your setup

---

## Adding More Skills

Once the foundation is set, you can build skills for anything:
- Content writing in your voice
- Code review with your standards
- Client communication templates
- Project management workflows
- Data analysis pipelines
- Presentation creation

Each new skill is just another markdown file. The learning log and session memory will automatically support it.

---

## Philosophy

**Skills over prompts.** A prompt is a one-time instruction. A skill is reusable knowledge that compounds.

**Self-learning over static.** The learning log means your AI improves with every correction. After a few weeks, it rarely makes the same mistake twice.

**Open and portable.** Skills are markdown files. No vendor lock-in. Share them with your team, adapt them for new tools, or migrate to a different AI tomorrow.

**Start small, build gradually.** Don't try to build 20 skills on day one. Start with these three. Add more as you discover patterns in your work.

---

## Contributing

Found a way to improve these skills? Open a PR. Built a new generic skill that others could use? I'd love to see it.

---

## License

MIT — use it however you want.

---

## About

Built by [Lukas Reese](https://lukasreese.com) — solo Power BI consultant documenting the journey from disconnected prompts to a self-learning AI ecosystem.

Follow along on [LinkedIn](https://www.linkedin.com/in/lukasreese/) for updates, new skills, and behind-the-scenes content.

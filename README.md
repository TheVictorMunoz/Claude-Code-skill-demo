# Claude Code Skill Demo 🎓

A super simple example of a **Claude Code Skill** (slash command).
Built to be easy to understand — even for kids in school!

---

## What is a Skill?

A **skill** is a shortcut you create so Claude always does the same task
in the same way, without you having to re-type instructions every time.

You just type:
```
/explain <any topic>
```

And Claude will explain it in simple words!

---

## The Skill in This Demo: `/explain`

| You type              | What happens                                 |
|-----------------------|----------------------------------------------|
| `/explain volcanoes`  | Claude explains volcanoes simply             |
| `/explain black holes`| Claude explains black holes simply           |
| `/explain DNA`        | Claude explains DNA simply                   |

---

## How to Run This Demo

**Step 1 — Install Claude Code** (only once):
```bash
curl -fsSL https://claude.ai/install.sh | bash
```
for macOS / Linux / WSL, or: 

```bash
irm https://claude.ai/install.ps1 | iex
```
for Windows PowerShell.
___
Note: if you have issues at this stage, check the "Get started" guide https://code.claude.com/docs
___

**Step 2 — Open this folder:**
```bash
cd skill-demo
```

**Step 3 — Start Claude Code:**
```bash
claude
```

**Step 4 — Try the skill:**
```
/explain photosynthesis
```

That's it! 🎉

---

## 💰 Why Is This Cost-Optimized?

Claude has different models. Think of them like cars:

| Model  | Speed  | Cost  | Best for               |
|--------|--------|-------|------------------------|
| Haiku  | Fast   | 💲    | Simple, focused tasks  |
| Sonnet | Medium | 💲💲   | Coding, analysis       |
| Opus   | Smart  | 💲💲💲  | Complex reasoning      |

This demo uses **Haiku** because:
- It costs ~20x less than the most powerful model
- It is MORE than enough for simple explanations
- The skill prompt is kept SHORT to use fewer tokens (= less cost)

Every word sent to Claude costs a tiny amount. Short prompts = cheaper!

---

## File Structure

```
skill-demo/
│
├── README.md                  ← You are here! Start reading here.
│
└── .claude/
    ├── settings.json          ← Tells Claude Code to use the cheap Haiku model
    └── commands/
        └── explain.md         ← The skill definition (the shortcut!)
```

---

## How a Skill Works — Step by Step

```
You type:  /explain black holes
               ↓
Claude Code reads: .claude/commands/explain.md
               ↓
It replaces $ARGUMENTS with "black holes"
               ↓
Sends the final prompt to Claude Haiku (cheap!)
               ↓
Claude replies with a simple explanation ✅
```

---

## Want to Make Your Own Skill?

1. Create a new `.md` file inside `.claude/commands/`
2. Name it whatever you want (e.g., `quiz.md` → `/quiz`)
3. Write your instruction inside, using `$ARGUMENTS` as a placeholder
4. Done! Type `/quiz` in Claude Code to use it.

---

## Questions?

- Claude Code docs: https://docs.anthropic.com/claude-code
- What is a token? A token ≈ 1 word. Every token sent/received costs money.
- Free tier: Anthropic offers free credits to get started.

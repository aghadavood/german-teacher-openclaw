# Setup — Build Herr Klaus

**Prerequisites:** OpenClaw installed, a working Telegram bot, and an AI provider configured.
**Time:** ~1–2 hours for the first chapter, ~15 min per chapter after that.
**Difficulty:** Beginner-friendly — no coding required.

---

## Phase 0 — How files reach the agent

OpenClaw runs your agent in a sandbox. The key idea: the agent reads files from its **sandbox folder**, not from wherever you first created them. When you change files, you either edit them directly in the sandbox or recreate the sandbox so OpenClaw copies them in fresh.

Typical Windows paths:
- Workspace (source): `C:\Users\YOU\.openclaw\workspace\`
- Sandbox (what the agent reads): `C:\Users\YOU\.openclaw\sandboxes\agent-NAME-...\`
- Config: `C:\Users\YOU\.openclaw\openclaw.json`

## Phase 1 — Install the teacher brain

Copy these two files into your agent:
- `agent-files/SOUL.md` — Herr Klaus's personality, correction style, difficulty scaling.
- `agent-files/AGENTS.md` — the three modes, commands, and session flow.

These are the heart of the tutor. Tweak the wording to taste.

## Phase 2 — Fill in your system files

From `templates/`, copy and fill in:
- `USER.md` — your name, native language, level, goals.
- `IDENTITY.md` — display name + emoji.
- `LEHRPLAN.md` — your curriculum index (add a row per chapter).
- `FORTSCHRITT.md` — starts at Kapitel 0; the agent updates it each session.
- `SCHWAECHEN.md` — empty to start; the agent fills it with your recurring mistakes.

## Phase 3 — Add your textbook (your own copy)

Convert chapters from a textbook **you own** into Markdown using `templates/kapitel-template.md`. Start with 1–2 chapters; add more as you go.

To convert, paste a few pages at a time into an AI and ask:
> "Convert this to clean Markdown. Keep all exercises with instructions, vocabulary lists, grammar explanations, and answer keys, following the structure of the page."

**Token budget:** keep each chapter file under ~15,000 tokens (~10–12 pages). Split very long chapters into `kapitel-01a.md` / `kapitel-01b.md`. The agent also loads SOUL/AGENTS/etc. alongside the chapter.

**Copyright:** keep converted textbook content **local**. Don't commit it to a public repo. The included `curriculum/kapitel-00-sample.md` is original content for testing.

## Phase 4 — Deploy to the sandbox

1. Find your sandbox: `docker ps`, then `docker inspect CONTAINER_NAME | findstr -i "source"`.
2. Copy your files (system files + a `curriculum/` folder) into that sandbox folder.
3. If the agent can't see new files, recreate the sandbox: stop & remove the container, then `openclaw gateway` to rebuild it from the workspace.

## Phase 5 — First session

Message your bot on Telegram:
> Lies bitte SOUL.md, AGENTS.md, USER.md, FORTSCHRITT.md, SCHWAECHEN.md und curriculum/kapitel-00-sample.md. Dann starte die Stunde.

Check that the agent:
- greets you in German and says what you're doing today,
- follows the chapter instead of improvising,
- presents one exercise at a time and waits,
- corrects mistakes in the said → better → why format,
- updates FORTSCHRITT.md at the end.

## Phase 6 — Ongoing workflow

- Add a chapter: convert it, drop it in `curriculum/`, add a row to `LEHRPLAN.md`.
- After each session: confirm the agent updated `FORTSCHRITT.md` and `SCHWAECHEN.md`.
- Try the modes: `Reden wir` (free talk), `Abendsession Lektion 1` (speaking drill), `Wo sind wir?` (position), `Schwächen?` (weaknesses).

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent says files don't exist | They're in the workspace but not the sandbox — copy them into the sandbox, recreate the container |
| API rate limit | Chapter file too big — split into part A/B, wait between messages |
| Agent improvises | Make SOUL.md / AGENTS.md instructions more explicit about following the book |
| New chapter not visible | Copy it directly into the sandbox `curriculum/` folder |
| TTS not working | Configure an audio/STT-TTS provider in `openclaw.json` |

---

> Want a model that runs all of this **offline, with no API**? That's the sister project:
> 🔗 https://github.com/aghadavood/local-ai-tutor

# 👨‍🏫 Herr Klaus — a real German teacher on Telegram

Turn any German textbook into a structured AI tutor that **follows the curriculum, tracks your progress, logs your mistakes, and runs a 45-minute speaking drill** — all inside a Telegram bot built with [OpenClaw](https://github.com/steipete/openclaw).

This isn't a chatbot that improvises. It's a teacher with a lesson plan, a memory, and a personality.

---

## The story

I'm a native Persian speaker learning German in Germany. AI chatbots can *speak* German, but they aren't *teachers* — they improvise, skip around, forget what you practiced last week, and never follow a book.

So I built one that does. **Herr Klaus** teaches chapter by chapter from a real B2 textbook, corrects me gently in a fixed format, remembers where we stopped, and tracks the mistakes I keep making so he can drill them.

It works. But it runs on a paid AI API — and that's the problem.

Many of my friends in Iran can't get an API key: sanctions, the dollar/payment barrier, and long stretches without stable internet. The people who'd benefit most from a free, private language tutor are exactly the ones a cloud-dependent tool locks out.

That's why there's a sister project: **[the local-AI benchmark](https://github.com/aghadavood/local-ai-tutor)** — I'm testing which *offline* models could run Herr Klaus with no API, no subscription, and nothing leaving your laptop. This repo is the teacher; that repo is the search for a brain that can run it anywhere.

## What Herr Klaus can do

- **📖 Buchstunde** — works through your textbook chapter by chapter, one exercise at a time.
- **💬 Freies Gespräch** — free conversation on everyday topics, still correcting mistakes.
- **🌙 Abendsession** — a 45-minute speaking drill where *you* talk 80% of the time: 3 vocab words → a real-life situation → you speak → gentle correction → follow-up. Silence is fine. No rushing.
- Corrects mistakes in a fixed, kind format (said → better → why).
- Resumes exactly where you left off, and logs recurring errors to drill later.
- Reads listening texts aloud via TTS and quizzes comprehension.

## How it works (the architecture)

The whole book won't fit in the model's context at once, so the system is **file-based**:

```
agent-files/      ← the teacher's brain (personality + rules)
  SOUL.md         ← who Herr Klaus is, how he corrects, his teaching philosophy
  AGENTS.md       ← the three modes, commands, session flow
templates/        ← fill-in-the-blank system files for your own setup
  USER.md         ← your student profile
  LEHRPLAN.md     ← curriculum index (table of contents)
  FORTSCHRITT.md  ← progress tracker (the agent updates this)
  SCHWAECHEN.md   ← weakness log (drives targeted drills)
  IDENTITY.md     ← display name + emoji
  kapitel-template.md ← template for each chapter you add
curriculum/
  kapitel-00-sample.md ← an ORIGINAL example chapter (no copyrighted text)
docs/
  SETUP.md        ← step-by-step build guide
```

Each session the agent reads the system files plus the **current chapter file**, and continues from where `FORTSCHRITT.md` says you stopped.

## Get started

See **[docs/SETUP.md](docs/SETUP.md)** for the full build. Short version:
1. Install OpenClaw, get a Telegram bot working.
2. Copy `agent-files/SOUL.md` and `AGENTS.md` into your agent.
3. Fill in the `templates/` files with your own profile and book.
4. Add your own textbook chapters to `curriculum/` (see copyright note).
5. Message your bot: *"Lies bitte SOUL.md, AGENTS.md … und curriculum/kapitel-00-sample.md. Dann starte die Stunde."*

## ⚠️ About the textbook (please read)

The `SOUL.md`, `AGENTS.md`, templates, and the sample chapter here are **mine and free to use** (MIT). They do **not** contain any copyrighted textbook material.

The book I personally use (Sicher! B2) is published by Hueber and is **copyrighted** — I do **not** redistribute its pages, and you shouldn't either. **Bring your own textbook**, convert pages *you own* into chapter files locally, and keep that content out of any public repo. The included `kapitel-00-sample.md` is original content I wrote so you can see the format legally.

## Sister project

🔗 **[local-ai-tutor](https://github.com/aghadavood/local-ai-tutor)** — benchmarking offline models to run this teacher with no API, for people who can't get one.

## License

MIT — see [LICENSE](LICENSE). The teaching design (SOUL.md / AGENTS.md) is shared freely; use it, fork it, make your own teacher.

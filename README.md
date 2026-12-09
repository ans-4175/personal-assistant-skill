# personal-assistant

> *“It's all in my head.”* — a perfectly reliable task manager, until Tuesday

An agent skill that turns your coding agent into a personal assistant: it plans your day around the time you actually have, keeps track of your promises, briefs you before things happen, and gets sharper every time you correct it.

**No setup required to start.** Paste your commitments, get a real plan. Connect your calendars and inboxes later only if you want to.

## Install: tell your agent

You don't install this — your agent does. Paste this into Claude Code, pi, or any agent that reads skills:

```text
Install the personal-assistant skill from https://github.com/ans-4175/personal-assistant-skill — run its install.sh, then read the skill and start its onboarding so it learns about me.
```

That's the whole install.

## What happens next

Your agent comes back with four short questions: what should it call you, what language and timezone you live in, what you do for work, and when you actually get things done. Answer them, skip them, or come back to them later — the assistant starts being useful immediately either way, and fills in the blanks as it learns you.

Everything it learns goes into one private profile file on your machine. Never in a repo, never in a cloud.

## Ways to use it

Talk to it like a person:

- *"I have two free hours and a pile of tasks — make a plan."*
- *"What am I waiting on, and what did I promise last week?"*
- *"Brief me before my 3pm call — I'll paste the notes."*
- *"Everything I postponed this week — deal with it."*
- *"My morning got eaten. Rework today."*

It will tell you honestly when your day doesn't fit your list, show you exactly what spills over, and let you decide what moves. It never quietly drops your stuff.

## Connect your stuff (optional, whenever you're ready)

The assistant works fine with nothing attached. But when you want it reading and writing your real calendars and inboxes, just tell your agent:

**On a Mac — Apple Reminders, Calendar and Notes.** Paste this:

```text
Set up the personal-assistant to manage my Apple Reminders, Calendar and Notes — guide me through the macOS permission prompts.
```

macOS will pop up an "allow access" dialog once per app. Click Allow, and the assistant can read your lists and propose changes from then on. No installs — it's built into macOS.

**Living in Gmail, Google Calendar or Drive?** That's [Sela](https://github.com/ans-4175/sela), an optional companion tool. Paste this:

```text
Install Sela from https://github.com/ans-4175/sela and connect my Google account so the personal-assistant can read my Gmail and Calendar.
```

You'll sign in to Google once (standard OAuth), choose what to allow, and done — the assistant can triage your inbox and brief you on your calendar. Anything it sends or changes still goes through a proposal first.

Not on a Mac, or skipping both? Everything above keeps working — paste context, get plans. The assistant always says clearly which sources it can't reach instead of guessing.

## The deal it makes with you

- **It asks before it acts.** Changing calendars, sending email, moving your stuff — always a proposal first, always your yes.
- **It learns, not lectures.** Every correction trains it; your rhythms become its defaults.
- **Your data stays yours.** One profile file on your machine. No accounts, no cloud, no telemetry.
- **It works with nothing attached.** Sources are optional add-ons, never requirements.

## Under the hood

A skill is just a folder of markdown your agent reads — no app, no daemon, no background process. This one ships a handful of files:

- [SKILL.md](skills/personal-assistant/SKILL.md) — the modes (plan, replan, daily brief, weekly look-ahead, meeting brief, shutdown), a seven-step operating procedure for fitting work into real time, and the boundaries: propose first, act only on approval, verify what was actually written.
- [frameworks.md](skills/personal-assistant/references/frameworks.md) — planning principles with named research sources (attention residue, planning fallacy, implementation intentions…), a diagnosis table that maps "my days keep overflowing" to the right principle, and the learning loop that turns your corrections into defaults.
- [scenarios.md](skills/personal-assistant/references/scenarios.md) — concrete decision examples: deadlines vs internal targets, overloaded days, duplicate items, peer reports.
- [integrations.md](skills/personal-assistant/references/integrations.md) — optional sources, setup, limitations and approval rules.
- [personal-profile.example.md](skills/personal-assistant/references/personal-profile.example.md) — the template for your private profile. The profile lives on your machine (by default `~/.agents/skills/personal-assistant-profile.md`); it is context for the assistant, never permission by itself.

[Knowledge notes](knowledge/) document how human executive assistants actually work — adapted from public EA/PA job descriptions and playbooks, with sources listed in [the clipping](knowledge/ea-pa-research-clipping.md). Background reading, not claims of independent testing.

**The Apple side — osascript.** On macOS, the skill reaches Reminders, Calendar and Notes through `osascript`, the AppleScript runtime built into the OS. The skill ships no binary: it instructs your agent to run small, auditable AppleScript snippets (they're all in integrations.md), and macOS shows its standard permission dialog once per app. Deny any of it and the skill says so plainly, then keeps working plan-only.

**The Google side — Sela.** [Sela](https://github.com/ans-4175/sela) is a separate open-source CLI that connects to Gmail, Google Calendar, Drive and Contacts using OAuth scopes you choose. The skill never talks to Google directly: it drafts the action, Sela executes only after your approval — so nothing leaves your inbox or calendar without you having seen it first.

That's the whole machine: markdown, one profile file, and your judgment in the loop.

Removing it later is the same story — ask your agent to run the installer's `--uninstall`.

## License

MIT. See [LICENSE](LICENSE).

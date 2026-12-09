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

## For the technically minded

Install without an agent:

```bash
git clone https://github.com/ans-4175/personal-assistant-skill ~/workspaces/personal-assistant-skill
cd ~/workspaces/personal-assistant-skill
./install.sh             # symlinks (edits in the repo apply immediately)
./install.sh --copy      # independent copies
./install.sh --uninstall # removes installer-owned targets
```

Or one line, no clone:

```bash
curl -fsSL https://raw.githubusercontent.com/ans-4175/personal-assistant-skill/main/install.sh | bash
```

The installer targets `~/.agents/skills`, `~/.claude/skills` and, if set, `$CLAUDE_CONFIG_DIR/skills`. Restart or reload your agent afterwards. The skill is explicit-invocation only by default (`disable-model-invocation: true`); remove that line if you want automatic selection.

**Integrations, all optional.** On macOS, built-in `osascript` connects to Reminders, Calendar and Notes after a one-click permission. [Sela](https://github.com/ans-4175/sela) is an optional bridge to Gmail, Google Calendar, Drive and Contacts; install and configure it separately. Other tools can be bound too — setup, limitations and approval rules in [integrations](skills/personal-assistant/references/integrations.md). If a source is unavailable, the skill says so and keeps working from supplied context.

**Under the hood.** Modes, onboarding, workflow and boundaries live in [SKILL.md](skills/personal-assistant/SKILL.md); planning principles and the learning loop in [frameworks.md](skills/personal-assistant/references/frameworks.md); concrete decision examples in [scenarios.md](skills/personal-assistant/references/scenarios.md); the default profile template in [personal-profile.example.md](skills/personal-assistant/references/personal-profile.example.md). The profile default path is `~/.agents/skills/personal-assistant-profile.md`; keep real profiles private and outside this repository.

[Knowledge notes](knowledge/) are adaptations of a synthesis of public EA/PA job descriptions and playbooks; the source list is in [the clipping](knowledge/ea-pa-research-clipping.md). They are background reading, not a claim that each source or integration has been independently tested.

## License

MIT. See [LICENSE](LICENSE).

# personal-assistant

> *“It's all in my head.”* — a perfectly reliable task manager, until Tuesday

An agent skill that helps you turn a crowded day into a workable plan. It handles personal life and work without assuming either should swallow the other.

**No integrations required.** Paste your commitments and available time; get a proposal. Connect optional sources only when you choose, and keep control over reads and changes.

## What it's for

- **Plan and replan** around real capacity, fixed commitments and rest.
- **Capture and follow up** on next actions, promises and things you're waiting for.
- **Prepare and review** a daily brief, meeting, shutdown or weekly look-ahead.

```text
/skill:personal-assistant plan my day — I have two hours this morning and a deadline tomorrow
/skill:personal-assistant help me decide what to defer
/skill:personal-assistant prepare a meeting brief from the notes I'll paste
```

## Meet your assistant

On first use it offers a short introduction: preferred name, language and timezone, role and projects, working slots and optional tools. Skip any question or the whole thing. With your consent it saves a private profile outside this repo. Everything else can be learned later, with permission.

The default profile path is `~/.agents/skills/personal-assistant-profile.md`; you can specify another path. See the [example](skills/personal-assistant/references/personal-profile.example.md). A profile is context, not permission to access a source or make changes.

## Optional integrations

On macOS, built-in `osascript` can connect to Reminders, Calendar and Notes with the required permissions. [Sela](https://github.com/ans-4175/sela) is an optional bridge to Gmail, Google Calendar, Drive and Contacts; install and configure it separately. Other tools can be bound too. See [integrations](skills/personal-assistant/references/integrations.md) for setup, limitations and approval rules. If a source is unavailable, the skill says so and keeps working from supplied context.

## Install

> The GitHub repository and curl command below are placeholders until published.

```bash
git clone https://github.com/ans-4175/personal-assistant-skill ~/workspaces/personal-assistant-skill
cd ~/workspaces/personal-assistant-skill
./install.sh             # symlinks
./install.sh --copy      # independent copies
./install.sh --uninstall # removes installer-owned targets
```

After publication, install without a clone:

```bash
curl -fsSL https://raw.githubusercontent.com/ans-4175/personal-assistant-skill/main/install.sh | bash
```

The installer targets `~/.agents/skills`, `~/.claude/skills` and, if set, `$CLAUDE_CONFIG_DIR/skills`. Restart or reload your agent. The skill is explicit-invocation only by default (`disable-model-invocation: true`); remove that line if you want automatic selection.

## What's inside

```text
skills/personal-assistant/
  SKILL.md                          modes, onboarding, workflow and boundaries
  references/frameworks.md         planning principles and learning loop
  references/scenarios.md          concrete decision examples
  references/integrations.md       optional sources and setup
  references/personal-profile.example.md
knowledge/                         attributed research notes and concepts
```

Research notes are adaptations of a synthesis of public EA/PA job descriptions and playbooks; the source list is in [the clipping](knowledge/ea-pa-research-clipping.md). They are background reading, not a claim that each source or integration has been independently tested.

## License

MIT. See [LICENSE](LICENSE).

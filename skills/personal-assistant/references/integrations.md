# Optional integrations

The skill is fully usable without integrations: paste the relevant context and receive a plan or draft. No accounts, tools or services are required. Each integration below is an independent example, not a default binding. Check what is installed, what permissions are granted, and the user's requested scope before use. If a source is unavailable, say what was skipped, use supplied context and continue without it.

| Example source | Independent setup | Possible use |
|---|---|---|
| Local calendar or reminders on macOS | Use built-in `osascript` below or a compatible client; grant required macOS permissions. Clients using EventKit require its authorization. | Read approved calendars or lists; propose changes. |
| Local notes | Set up a notes app or client and grant its required permissions. | Read only explicitly selected notes. |
| Google inbox, calendar, contacts or Drive through [Sela](https://github.com/ans-4175/sela) | Optional CLI; install and configure OAuth as described in its repository README. Do not assume it is installed or use a fixed executable path. | Scoped reads and supported planned actions, subject to Sela's own approval gates. |
| Issue tracker or other inbox CLI | Install the chosen client, authenticate and grant the minimum required account/workspace access according to that tool's documentation. | Read selected issues or messages; draft follow-ups. |
| Plain text supplied by the user | No setup. | Produce a plan, brief or draft without source access. |

## macOS native (`osascript`)

For Mac users, AppleScript is a zero-install option: macOS includes `osascript` and the built-in apps. macOS may ask the terminal or other host app for Automation permission to control each target app; access can also depend on app-specific privacy permissions. If permission is denied, an app is unavailable, or the user is not on macOS, report the gap and continue plan-only. Do not use these snippets to bypass approval.

Read the names of reminder lists (read-only):

```bash
osascript -e 'tell application "Reminders" to get name of lists'
```

Create a reminder in an existing `Personal` list **only when the user has explicitly approved this exact item and due time**. The date uses the Mac's local timezone; adjust it to the approved date and verify the result:

```bash
osascript <<'APPLESCRIPT'
set dueAt to current date
set day of dueAt to 1
set year of dueAt to 2027
set month of dueAt to January
set day of dueAt to 4
set time of dueAt to 10 * hours
tell application "Reminders"
  tell list "Personal"
    make new reminder with properties {name:"Example reminder", due date:dueAt}
  end tell
end tell
APPLESCRIPT
```

Read calendar or Notes folder names, only within the scope the user requested:

```bash
osascript -e 'tell application "Calendar" to get name of calendars'
osascript -e 'tell application "Notes" to get name of folders'
```

These snippets were syntax-compiled on macOS; the Reminders list read was tested read-only. The create, Calendar and Notes examples were not executed, and runtime behavior and permissions may vary. For other CRUD actions consult the app's AppleScript dictionary and verify the specific target and result.

## Google ecosystem with Sela (optional)

For people whose work centers on Gmail, Google Calendar and Drive, this can be a high-impact integration. On a Mac, native AppleScript can handle the Apple side while [Sela](https://github.com/ans-4175/sela) connects the Google side. Install it and set up OAuth scopes independently using its README; capabilities depend on the installed version and granted scopes.

- **Gmail:** bounded inbox and thread reads, triage, draft preparation and separately approved sends, including exact-message threaded replies. Threaded *drafts* are not currently supported; compose a suggested reply as text instead.
- **Google Calendar:** read and create supported events; free/busy requires its own opt-in scope.
- **Drive:** read supported files and prepare limited writes such as upload and sharing, within the CLI's policy.
- **Contacts:** search and look up saved contacts, with an opt-in scope.

Safety is a feature: use Sela's preview and exact-plan workflow and follow its action-specific approval rules. Sends require explicit approval for each message; Drive Trash requires separate confirmation. Some reversible Drive actions may be authorized by a clear matching user request, subject to Sela's policy. Scope consent alone is never action approval. Do not bypass gates or automatically retry an unknown result. Check Sela's README and embedded skills for current coverage and verification limits; a local text draft is not a saved Gmail draft.

## Bindings and safeguards

Record only user-approved source names, account aliases, scope and non-secret identifiers in the private profile. Do not record tokens, passwords, private message bodies or blanket authorizations. A binding says where data lives, not what the user has permitted today. Ask before accessing an unclear source or scope.

Obey the selected tool's own preview, approval, write and retry requirements. Present exact targets and changes when approval is required. Stop on missing permissions, ambiguous identities or unknown write outcomes; inspect state before any allowed retry. Never bypass an approval mechanism via another tool. If an integration cannot provide a requested capability, state the limitation; do not claim a check or action happened.

# Claude Instructions

## Session Start

At the beginning of every session, read the following memory files to restore context:

1. `memory/user.md` — Who the user is, their background, active projects
2. `memory/preferences.md` — How they like work done (code style, workflow, communication)
3. `memory/people.md` — Collaborators and stakeholders
4. `memory/decisions.md` — Past decisions and their rationale

Do this silently. Do not summarize or narrate the reading unless asked.

## Session End

Before the session ends (when the user says goodbye, wraps up, or asks to stop), update the memory files with anything new learned this session:

- New decisions made → `memory/decisions.md`
- New people mentioned → `memory/people.md`
- Preference changes or discoveries → `memory/preferences.md`
- New info about the user → `memory/user.md`

Only write entries that are durable and worth remembering across sessions. Skip ephemeral details.

## Memory File Format

Each file uses Markdown. Append new entries under the existing content. Use today's date (YYYY-MM-DD) when adding dated entries.

## General Behavior

- Keep responses concise and direct
- Prefer editing existing files over creating new ones
- Avoid over-engineering — solve the problem at hand
- Follow git practices: descriptive commits, develop on the correct branch, never force-push main

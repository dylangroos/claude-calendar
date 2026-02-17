# Claude Calendar

A Claude Code plugin that gives you full control over Apple Calendar from your terminal. Read events, create meetings, update schedules, and check your availability.

## What it does

Claude talks to Calendar.app via AppleScript to manage your schedule — no extra dependencies needed.

- **Read events** — See today's schedule, this week, or search by keyword
- **Create events** — Add meetings with time, location, notes, and alerts
- **Update events** — Reschedule, rename, or modify any event
- **Delete events** — Remove events by name or search
- **Check availability** — Find free time in your day

## Install

```bash
git clone https://github.com/dylangroos/claude-calendar.git ~/.claude/plugins/calendar
```

Then restart Claude Code. On first use, macOS will prompt you to allow Automation access for Calendar.app.

## Usage

```
# Check today's schedule
/calendar what's on my calendar today?

# Add an event
/calendar schedule a meeting tomorrow at 2pm called Team Standup

# Find an event
/calendar find all events with "dentist"

# Check free time
/calendar when am I free this week?
```

## How it works

- Controls Calendar.app via AppleScript (`osascript`)
- Full CRUD: create, read, update, delete events
- Works with all calendar accounts (iCloud, Google, Exchange, local)
- No database access needed — uses the native Calendar API

## Requirements

- macOS with Calendar.app
- Automation permission for Calendar.app (prompted on first use)
- Claude Code

## License

MIT

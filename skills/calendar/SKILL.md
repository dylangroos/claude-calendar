---
name: calendar
description: This skill should be used when the user asks to "check my calendar", "add an event", "schedule a meeting", "what's on my calendar", "create an appointment", "delete an event", "update an event", "free time", "availability", mentions "Calendar app", or discusses scheduling, events, and appointments.
version: 1.0.0
---

# Apple Calendar Integration Skill

Access and control Apple Calendar directly from Claude Code. Read events, create meetings, update schedules, and manage your calendars on macOS — all via AppleScript.

## Overview

This skill provides full CRUD capabilities:
1. **Read Events** - List events by date range, calendar, or keyword
2. **Create Events** - Add new events with title, time, location, notes, and alerts
3. **Update Events** - Modify existing event details
4. **Delete Events** - Remove events from any calendar
5. **List Calendars** - See all available calendars
6. **Check Availability** - Find free time in your schedule

## Prerequisites

- macOS with Calendar.app
- Calendar.app must be set up (iCloud, Google, Exchange, or local)
- Automation permission for Calendar.app (granted on first use)

## Listing Calendars

Get all available calendars:

```bash
osascript -e 'tell application "Calendar" to get name of every calendar'
```

Get calendars with their account info:

```bash
osascript -e '
tell application "Calendar"
    set output to ""
    repeat with cal in calendars
        set output to output & name of cal & linefeed
    end repeat
    return output
end tell'
```

## Reading Events

### Get Today's Events

```bash
osascript -e '
set today to current date
set time of today to 0
set tomorrow to today + (1 * days)

tell application "Calendar"
    set output to ""
    repeat with cal in calendars
        set evts to (every event of cal whose start date ≥ today and start date < tomorrow)
        repeat with evt in evts
            set output to output & (summary of evt) & " | " & (start date of evt) & " - " & (end date of evt) & " | " & name of cal & linefeed
        end repeat
    end repeat
    return output
end tell'
```

### Get Events for a Specific Date

Replace the date string with the desired date:

```bash
osascript -e '
set targetDate to date "March 1, 2026"
set time of targetDate to 0
set nextDay to targetDate + (1 * days)

tell application "Calendar"
    set output to ""
    repeat with cal in calendars
        set evts to (every event of cal whose start date ≥ targetDate and start date < nextDay)
        repeat with evt in evts
            set output to output & (summary of evt) & " | " & (start date of evt) & " - " & (end date of evt) & " | " & name of cal & linefeed
        end repeat
    end repeat
    return output
end tell'
```

### Get Events for This Week

```bash
osascript -e '
set today to current date
set time of today to 0
set weekEnd to today + (7 * days)

tell application "Calendar"
    set output to ""
    repeat with cal in calendars
        set evts to (every event of cal whose start date ≥ today and start date < weekEnd)
        repeat with evt in evts
            set output to output & (summary of evt) & " | " & (start date of evt) & " - " & (end date of evt) & " | " & name of cal & linefeed
        end repeat
    end repeat
    return output
end tell'
```

### Get Event Details

```bash
osascript -e '
tell application "Calendar"
    set output to ""
    repeat with cal in calendars
        set evts to (every event of cal whose summary contains "SEARCH_TERM")
        repeat with evt in evts
            set output to output & "Title: " & summary of evt & linefeed
            set output to output & "Start: " & (start date of evt) & linefeed
            set output to output & "End: " & (end date of evt) & linefeed
            set output to output & "Location: " & location of evt & linefeed
            set output to output & "Notes: " & description of evt & linefeed
            set output to output & "Calendar: " & name of cal & linefeed
            set output to output & "---" & linefeed
        end repeat
    end repeat
    return output
end tell'
```

Replace `SEARCH_TERM` with the event name or partial match.

## Creating Events

### Create a Basic Event

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        make new event with properties {summary:"EVENT_TITLE", start date:date "DATE at TIME", end date:date "DATE at TIME"}
    end tell
end tell'
```

Replace:
- `CALENDAR_NAME` with the target calendar (e.g., "Work", "Home")
- `EVENT_TITLE` with the event name
- `DATE at TIME` with format like "February 20, 2026 at 2:00:00 PM"

### Create a Detailed Event

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        make new event with properties {summary:"EVENT_TITLE", start date:date "DATE at START_TIME", end date:date "DATE at END_TIME", location:"LOCATION", description:"NOTES", allday event:false}
    end tell
end tell'
```

### Create an All-Day Event

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        make new event with properties {summary:"EVENT_TITLE", start date:date "DATE at 12:00:00 AM", end date:date "DATE at 11:59:59 PM", allday event:true}
    end tell
end tell'
```

### Create an Event with an Alert

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        set newEvent to make new event with properties {summary:"EVENT_TITLE", start date:date "DATE at TIME", end date:date "DATE at TIME"}
        tell newEvent
            make new display alarm at end of display alarms with properties {trigger interval:-15}
        end tell
    end tell
end tell'
```

The `trigger interval` is in minutes before the event (negative value). Use `-15` for 15 minutes before, `-60` for 1 hour before, etc.

## Updating Events

### Update Event Title

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        set evt to (first event whose summary is "OLD_TITLE")
        set summary of evt to "NEW_TITLE"
    end tell
end tell'
```

### Update Event Time

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        set evt to (first event whose summary is "EVENT_TITLE")
        set start date of evt to date "NEW_DATE at NEW_START_TIME"
        set end date of evt to date "NEW_DATE at NEW_END_TIME"
    end tell
end tell'
```

### Update Event Location and Notes

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        set evt to (first event whose summary is "EVENT_TITLE")
        set location of evt to "NEW_LOCATION"
        set description of evt to "NEW_NOTES"
    end tell
end tell'
```

## Deleting Events

### Delete a Specific Event

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        set evt to (first event whose summary is "EVENT_TITLE")
        delete evt
    end tell
end tell'
```

### Delete Events by Search

```bash
osascript -e '
tell application "Calendar"
    tell calendar "CALENDAR_NAME"
        delete (every event whose summary contains "SEARCH_TERM")
    end tell
end tell'
```

**Warning**: This deletes ALL matching events. Use with caution and confirm with the user first.

## Checking Availability

### Find Free Slots Today

Read all events for a day and identify gaps:

```bash
osascript -e '
set today to current date
set time of today to 0
set tomorrow to today + (1 * days)

tell application "Calendar"
    set output to "Events today:" & linefeed
    set eventList to {}
    repeat with cal in calendars
        set evts to (every event of cal whose start date ≥ today and start date < tomorrow and allday event is false)
        repeat with evt in evts
            set output to output & (summary of evt) & ": " & (start date of evt) & " - " & (end date of evt) & linefeed
        end repeat
    end repeat
    return output
end tell'
```

After retrieving events, analyze the gaps between them to find free time.

## Important Notes

### Date Format
AppleScript expects dates in the format: `"Month Day, Year at HH:MM:SS AM/PM"`
Example: `"February 20, 2026 at 2:00:00 PM"`

### Calendar Names
Always list calendars first to get exact names. Calendar names are case-sensitive.

### Event Matching
When searching for events, `summary is "X"` is exact match, `summary contains "X"` is partial match.

### Permissions
On first use, macOS will prompt for Automation permission for Calendar.app. The user must click "OK" to allow access.

### Recurring Events
Modifying a recurring event via AppleScript may affect all instances. Always confirm with the user before modifying recurring events.

## Example Workflows

### Morning Briefing
1. List today's events
2. Summarize the schedule
3. Identify free blocks

### Schedule a Meeting
1. Check availability for the desired time
2. Create the event with details
3. Add an alert reminder
4. Confirm creation

### Reschedule an Event
1. Find the event by name
2. Show current details
3. Update to new time
4. Confirm the change

## Troubleshooting

### "Calendar got an error"
- Verify the calendar name is correct (case-sensitive)
- Make sure Calendar.app is running

### Events Not Showing
- Calendar may need to sync — open Calendar.app to trigger sync
- Check that you're searching the right calendar

### Permission Denied
- Grant Automation access: System Settings > Privacy & Security > Automation
- Allow your terminal app to control Calendar.app

## See Also

- [Apple Calendar AppleScript Reference](https://developer.apple.com/library/archive/documentation/AppleScript/Conceptual/AppleScriptLangGuide/)
- [Calendar.app Scripting Dictionary](x-man-page://1/osascript)

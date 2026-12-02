# Google Calendar Meetings Automation

A Google Apps Script that turns today's meetings on your Google Calendar into ClickUp tasks. It checks every 5 minutes and creates a task for each meeting whose title matches one of your projects. Each task includes the meeting time, attendees, room, link and agenda, and the attendees are assigned to it.

No server or hosting is needed. It runs entirely on Google Apps Script.

## Features

- **Keyword-based routing:** each project has a keyword and its own ClickUp List. A meeting whose title contains the keyword goes to that project's list.
- **Rich task details:** date, time, duration, attendees, meeting room, meeting link (Google Meet, Zoom or Teams) and the agenda as clean text.
- **Auto-assignment:** attendees are matched to members of the ClickUp List by email. You can map people whose calendar and ClickUp emails differ.
- **Due date and time estimate:** taken from the meeting's start time and length.
- **No duplicates:** each meeting is cached per project, title and date. If you delete a task in ClickUp, it is created again on the next run.
- **Filters:** only meetings you organized are synced. All-day events and meetings with excluded keywords (such as stand-ups) are skipped.
- **Debug helpers:** `testAllProjects()` and `debugMatching()` help you check your setup.

## How it works

```
Google Calendar (today's events)
        │  every 5 min (time-based trigger)
        ▼
  Filter: organized by me · not all-day · not excluded
        │
        ▼
  Match title → project keyword → ClickUp List
        │
        ▼
  Already processed? ──yes──▶ skip
        │ no
        ▼
  Create ClickUp task (details + assignees) → cache task ID
```

## Setup

### 1. Create the script

1. Go to [script.google.com](https://script.google.com) and create a **New project**.
2. Paste the contents of `google-calendar-meetings-automation.gs`, then save.

### 2. Add your ClickUp API key

1. In ClickUp, go to **Settings → Apps → API Token** and copy your personal token (`pk_...`).
2. In Apps Script, go to **Project Settings → Script Properties → Add property**:
   - Property: `CLICKUP_API_KEY`
   - Value: your token

> Never paste the API key into the code itself.

### 3. Configure

Edit `CONFIG` and `PROJECTS` at the top of `google-calendar-meetings-automation.gs`:

| Field | What to put |
|---|---|
| `MY_EMAIL` | The Google account whose calendar to read |
| `MY_CLICKUP_USER_ID` | Your numeric ClickUp user ID (call `GET https://api.clickup.com/api/v2/user` with your token) |
| `TAGS` | Tags added to every task |
| `TASK_STATUS` | Optional status name. Leave empty to use the list's default. |
| `EMAIL_MAPPING` | Calendar email → ClickUp email, for people whose emails differ |
| `EXCLUDED_KEYWORDS` | Meeting titles containing these are skipped |
| `PROJECTS[].listId` | The ClickUp List ID: the number after `/li/` in the list URL |
| `PROJECTS[].keyword` | Text that must appear in the meeting title |

### 4. Run

Run these functions from the editor, approving the permissions when asked:

1. `testAllProjects()` checks that every ClickUp List is reachable.
2. `setup()` registers the 5-minute trigger.
3. `syncTodayMeetings()` runs a sync right away (optional).

## Utility functions

| Function | Purpose |
|---|---|
| `syncTodayMeetings()` | Manual sync with a summary of how many tasks were created and skipped |
| `debugMatching()` | Logs every event today and why it was or wasn't matched |
| `testAllProjects()` | Checks the API key and list IDs |
| `clearProcessedEvents()` | Clears the duplicate-check cache (keeps your API key) |

## Permissions used

- Google Calendar (read events)
- External requests (ClickUp API)
- Script triggers and properties

## Limitations

- Only **today's** meetings are checked. Future meetings are synced on the day they happen.
- Two meetings with the **same title on the same day** for the same project are treated as one.
- Only meetings **you organized** are synced.
- The cache in Script Properties grows over time. Run `clearProcessedEvents()` now and then.

## Tech stack

Google Apps Script (V8) · CalendarApp · UrlFetchApp · PropertiesService · Time-based triggers · ClickUp REST API v2

## License

MIT. Free to use, modify and share.

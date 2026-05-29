---
name: daily-agenda-brief
description: Combine today's TickTick tasks and Google Calendar events into one practical daily agenda brief. Use when the user asks what tasks and meetings/events they have today, requests a daily plan, asks for "сегодняшние задачи и мероприятия", "что у меня сегодня", "план на день", or wants a same-day overview grounded in the connected TickTick and Google Calendar plugins.
---

# Daily Agenda Brief

## Overview

Use this skill to produce a same-day brief that combines undone TickTick tasks with Google Calendar events. Ground the answer in connector data, not memory or guesses.

## Workflow

1. Resolve "today" using the user's locale timezone. State the exact date in the final answer when useful, especially for Russian-language requests.
2. Use the TickTick plugin/skill to list undone tasks for the local day only. Prefer `mcp__ticktick__.list_undone_tasks_by_date` with explicit start and end dates; keep the range within one day.
3. Use the Google Calendar plugin/skill to list events for the same local day. Prefer the daily-brief workflow when available; otherwise use a bounded event search with explicit `time_min`, `time_max`, and timezone.
4. Combine the results into a concise agenda:
   - Calendar events in chronological order.
   - TickTick tasks grouped by due time if available, then by project/list or priority when returned by the connector.
   - A short "needs attention" section for overlaps, overdue tasks due today, dense stretches, or tasks that likely need scheduling.
5. If one connector is unavailable or returns an error, say which source could not be read and still summarize the other source.

## Tool Guidance

- For TickTick, follow `$ticktick-mcp` behavior: do not invent task IDs, project names, due times, priorities, or completion states.
- For Google Calendar, follow `$google-calendar` and `$google-calendar-daily-brief` behavior: preserve event titles as returned, use exact day boundaries, and treat transparent all-day events as context rather than meetings.
- Use live connector results. Do not use web search for personal agenda data.
- Do not update, complete, move, create, or delete tasks/events unless the user explicitly asks for a write action after seeing the brief.

## Output Shape

Match the user's language. For Russian prompts, answer in Russian.

Default structure:

```markdown
**Сегодня, <weekday date>**

**Календарь**
- <time> — <event title>

**Задачи TickTick**
- <task title> (<project/list or due detail if useful>)

**Обратить внимание**
- <conflict, tight block, empty source, or scheduling suggestion>
```

Keep the brief readable rather than exhaustive. If there are many items, show the most actionable grouping and mention the total count.

## Empty Results

- If there are no calendar events, say the calendar looks clear for the day.
- If there are no TickTick tasks due/undone for the day, say no undone TickTick tasks were found for that date.
- If both are empty, answer that the day appears open based on the connected sources.

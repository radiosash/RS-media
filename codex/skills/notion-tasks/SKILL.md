---
name: notion-tasks
description: Work with Alexandra's Notion task database through the Notion plugin. Use when the user asks to add, create, list, inspect, update, complete, archive, reschedule, or otherwise manage personal tasks in Notion, especially requests phrased in Russian like "добавь задачу", "создай задачу", "поставь дедлайн", "что у меня в задачах", or "отметь задачу выполненной".
---

# Notion Tasks

## Overview

Use the Notion plugin to work with the user's task database:

- Database: `Задачи`
- Database URL: `https://www.notion.so/3467eb32fba6800b95efc0da6078c73d`
- Default view URL: `https://www.notion.so/3467eb32fba6800b95efc0da6078c73d?v=3467eb32fba680518d66000c63d86865`
- Data source ID: `3467eb32-fba6-80c7-a55d-000b669eccda`
- Data source URL: `collection://3467eb32-fba6-80c7-a55d-000b669eccda`
- Default assignee: `Александра Крысанова`
- Default assignee user ID: `11123d3c-e5ac-4c57-a987-da43ba86b231`

Always prefer this database over `My Tasks` and over the older custom `Таск-менеджер` database unless the user explicitly names another database.

## Schema

Use these exact property names:

- `Task name` title: task title.
- `Status` status: one of `Not started`, `In progress`, `Done`, `Archived`.
- `Assignee` people: assign to `11123d3c-e5ac-4c57-a987-da43ba86b231` by default.
- `Due` date: use expanded properties `date:Due:start`, `date:Due:end`, and `date:Due:is_datetime`.

For new tasks, default `Status` to `Not started` and default `Assignee` to the user ID above.

## Create Tasks

When the user asks to add a task:

1. Extract a concise title for `Task name`.
2. Parse any due date/time relative to the user's current date and timezone from the environment context.
3. If a time is supplied, set `date:Due:is_datetime` to `1` and include an ISO datetime with timezone offset, for example `2026-04-19T18:00:00+03:00`.
4. If only a date is supplied, set `date:Due:is_datetime` to `0` and use `YYYY-MM-DD`.
5. If no due date is supplied, omit all `Due` fields.
6. Use `_notion_create_pages` with parent `{"type":"data_source_id","data_source_id":"3467eb32-fba6-80c7-a55d-000b669eccda"}`.

Example tool payload:

```json
{
  "parent": {
    "type": "data_source_id",
    "data_source_id": "3467eb32-fba6-80c7-a55d-000b669eccda"
  },
  "pages": [
    {
      "properties": {
        "Task name": "Позвонить маме",
        "Status": "Not started",
        "Assignee": "11123d3c-e5ac-4c57-a987-da43ba86b231",
        "date:Due:start": "2026-04-19T18:00:00+03:00",
        "date:Due:is_datetime": 1
      }
    }
  ]
}
```

## Update Tasks

When updating an existing task, fetch or search first to identify the page ID, then use `_notion_update_page` with exact property names.

Common status mappings:

- "начать", "в работу", "делаю" -> `In progress`
- "готово", "выполнено", "сделано", "закрой" -> `Done`
- "архив", "убери из активных" -> `Archived`
- "верни", "не начато", "открыть" -> `Not started`

For ambiguous matches, show the candidate task titles and ask the user which one they mean.

## Query Tasks

To inspect tasks, fetch the database URL first if schema confirmation is needed. Query/list support can depend on connector availability; if SQL query tooling is unavailable, use Notion search scoped to the task database/data source when possible, or explain the limitation briefly.

When summarizing tasks, prioritize:

- overdue and due today,
- upcoming dated tasks,
- active statuses `Not started` and `In progress`,
- unassigned or missing due dates only when relevant.

## Safety

Do not create test tasks in this database unless the user asks for a test. If a test is necessary, clearly name it as a test and delete/archive it afterward when possible.

---
name: create-notion-ticket
description: Use when the user asks to create a ticket or task in Notion.
---

# Create a Notion ticket

A ticket is one page in the Tasks database. Use Notion MCP to create the page with its properties and checklist in one call.

## Find the Tasks database

If the user supplies a database URL, use it. Otherwise, call `notion-search` with these arguments:

```json
{"query":"Tasks"}
```

1. Select the database with the exact title `Tasks`. If there is no unique match, ask for the database URL.
2. Call `notion-fetch` with the database URL as `id`.
3. Copy the `collection://` URL from the `<data-source>` tag for Tasks. If several sources match, ask which one to use.
4. Call `notion-fetch` with that `collection://` URL as `id`.

Check the schema for `Title` (title), `Project` (select), `Priority` (select with one to five stars), and `Deadline` (date).
If the schema does not match, ask the user which database or properties to use before creating a ticket.

## List the available projects

Read `schema.Project.options` in `<data-source-state>`. List the `name` of each option. Each ticket accepts one project.

If the user names one project, use the matching option name exactly as Notion returns it. If the project is missing, unknown, or ambiguous, show the list and ask the user to choose one. Do the same if the user names several projects.

## Collect the ticket details

Use the details from the request. Ask for all missing or invalid values in one message. Include the project choices when necessary.

| Field | What to use | Where to put it |
| --- | --- | --- |
| Title | A short action that describes the work | `Title` |
| Description | What the user wants and why, if known | Page body |
| Project | One option from Notion | `Project` |
| Definition of Done | One or more conditions from the user that someone can check | One unchecked box per condition |
| Priority | An integer from 1 to 5 from the user | `Priority`: one `★` per point |
| Deadline (optional) | A date or date and time from the user | `Deadline` |

Do not invent completion criteria or priority. If the user omits the deadline, omit it from the ticket. If the deadline is ambiguous, ask for clarification before you create the ticket.

## Create the ticket

Wait until all required values are valid. Call `notion-fetch` with `id` set to `notion://docs/notion-flavored-markdown-spec`. Use the returned Markdown rules for the page body.

Set `parent.data_source_id` to the full `collection://` URL from the Tasks database. Replace the example values with the ticket details. Call `notion-create-pages` once with one page:

```json
{
  "parent": {
    "data_source_id": "collection://<data-source-id>"
  },
  "pages": [{
    "properties": {
      "Title": "Add CSV export",
      "Project": "Example project",
      "Priority": "★★★",
      "date:Deadline:start": "2027-01-15",
      "date:Deadline:is_datetime": 0
    },
    "content": "## Description\nLet users export the filtered task list as CSV.\n## Definition of Done\n- [ ] The CSV contains only matching tasks.\n- [ ] The first row contains the column names."
  }]
}
```

Omit both deadline keys if the user gives no deadline. For a deadline with a time, use an ISO 8601 timestamp with the UTC offset. Set `date:Deadline:is_datetime` to `1`.

Return the ticket title as a link to the new page. Report any warnings. If the result is uncertain, check Tasks for the ticket before you retry.

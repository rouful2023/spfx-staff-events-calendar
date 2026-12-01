# SharePoint and Power Automate configuration

This folder holds the parts of the staff calendar that live in SharePoint Online and Power Automate rather than in the web part code. They were exported from the test site in December 2026 so the setup can be rebuilt on another site.

These files are a reference, not an install package. SharePoint and Power Automate can't import them directly. Use them alongside [`docs/SETUP.md`](../docs/SETUP.md) to recreate each list, view and flow, and copy the formulas, JSON formatters and flow expressions from here.

## What's here

| Folder | Contents |
|---|---|
| [`lists/`](lists) | One file per list: settings, columns (with choices and calculated formulas), views (with CAML queries) and JSON column/view formatters |
| [`pages/`](pages) | The layout of the Staff Events and Bulk import pages: each section, its column width and the web parts in it with their settings |
| [`flows/`](flows) | The definition of each Power Automate flow (trigger and actions, including every expression) |

### Lists

| File | List | Purpose |
|---|---|---|
| `staff-events-calendar.json` | Staff Events Calendar | The main Events list. Content approval is on, so new events stay hidden until approved |
| `staff-events-feed.json` | Staff Events Feed | A flat copy of approved events, kept in sync by flows. The page's cards, the Key dates board and the category views read from this list. It holds the calculated columns `QuickView`, `EvWhen`, `EvMon`, `EvDay` and `EvDow`, and the tile formatters for the **Event cards** and **Key dates board** views |
| `key-date-categories.json` | Key date categories | One row per category with its label, hint, colour and icon (the rows are included as `items`). Its default view has the row formatter that draws the category buttons |
| `bulk-event-import.json` | Bulk Event Import | Rows read from an uploaded Excel file, with their import status and message |
| `event-import-files.json` | Event Import Files | The document library people upload the filled-in Excel template to |

### Flows

| File | Trigger | What it does |
|---|---|---|
| `approval-image-and-notifications.json` | Calendar item created or modified | Gives the event a category image if it has none, sends an approval request to the reviewers, then approves or rejects the item. When an approved item still has **Approval sent** set to Yes (for example, a bulk-imported event approved by hand), it resets the flag so the next edit gets a new approval request |
| `sync-event-cards-list.json` | Calendar item created or modified | Copies approved events into Staff Events Feed, and removes them if they are no longer approved |
| `remove-deleted-events-from-cards-list.json` | Calendar item deleted | Deletes the matching Staff Events Feed item |
| `copy-group-calendar-events-to-list.json` | New event in the Microsoft 365 group calendar | Adds Outlook and Teams meetings to the calendar list as Staff events and meetings |
| `import-events-from-uploaded-excel-file.json` | File added to Event Import Files | Reads the `Events` table in the Excel file and adds each row to Bulk Event Import |
| `bulk-import-rows-to-calendar.json` | Item added to Bulk Event Import | Creates the calendar event and writes back the import status |
| `bulk-import-approval-summary-email.json` | Every hour | Emails the reviewers a count of newly imported events waiting for approval |
| `update-next-event-countdown.json` | Every 15 minutes | Points the page's countdown, "Next up" and "Where" text at the next approved event, then republishes the page. All-day events count down to midnight Darwin time |

## Placeholders

Site-specific values were replaced before publishing. Swap these for your own when rebuilding:

| Placeholder | Replace with |
|---|---|
| `https://<tenant>.sharepoint.com/sites/<site>` | Your site URL (the original was a `/teams/` site) |
| `<STAFF_EVENTS_CALENDAR_LIST_ID>`, `<STAFF_EVENTS_FEED_LIST_ID>`, `<BULK_EVENT_IMPORT_LIST_ID>`, `<EVENT_IMPORT_FILES_LIBRARY_ID>`, `<KEY_DATE_CATEGORIES_LIST_ID>` | The GUID of each list (List settings, or `_api/web/lists/getbytitle('<name>')/Id`) |
| `<VIEW_ID:...>` | The GUID of the named view |
| `<SITE_ID>`, `<WEB_ID>`, `<SITE_PAGES_LIST_ID>`, `<PAGE_UNIQUE_ID>` | Your site's IDs (used by the Events and Image web parts) |
| `<M365_GROUP_ID>` | The Microsoft 365 group whose calendar is copied |
| `<EVENT_IMPORT_FILES_DRIVE_ID>` | The Graph drive ID of the Event Import Files library |
| `<reviewer-1-email>`, `<reviewer-2-email>` | The people who approve events |

The other GUIDs are Microsoft's own web part IDs, stock image IDs and page control IDs, and can stay as they are. The countdown flow looks for three page controls by ID (`a0d5c766-...` for the countdown, `7a1c0e01-...a001` for "Next up" and `7a1c0e01-...a002` for "Where"). On a new page, change these to the IDs of your own controls.

## Things to know

- **Calculated columns use the site's time zone.** All-day events store a start of 9:30 AM and an end of 9:29 AM local time (Darwin is UTC+9:30), so `EvWhen` treats an item as all-day when its start is 570 minutes past midnight and its end is 569.
- **The JSON formatters use calculated columns for dates.** `getMonth()`, `getYear()` and `addMinutes()` stopped the formatter from rendering, so the month, day and weekday come from `EvMon`, `EvDay` and `EvDow` instead.
- **The Key dates dashboard uses dynamic filtering.** The Key date categories list web part sends the selected row's `Title`, and the Key dates board list web part filters `EvCategory` on it. So each category row's `Title` must exactly match a Category choice.
- **Excel cells that are empty come back as `""`.** The import flow uses `if(empty(...))` rather than `coalesce()` for the Start and End dates for this reason.
- **Edited events need approving again.** Editing an approved event sends it back to Pending, and it disappears from the cards, the Key dates board and the countdown until a reviewer approves it.
- **Saving a flow can re-run its polling trigger.** If a test event reappears after you edit the group calendar flow, delete the duplicate.

# Setting up the staff calendar in SharePoint

These are the steps used to build the test site. A site owner can follow them on any team or communication site.

The exported list settings, views, JSON formatters, page layouts and Power Automate flow definitions are in [`sharepoint/`](../sharepoint). Copy formulas, formatters and flow expressions from there rather than retyping them.

## 1. Theme

Apply a custom theme with a CDU red primary colour (`#A71930`) and set the site header background to **Strong** (Settings → Change the look).

## 2. Events list

Create an **Events** list called *Staff Events Calendar*. Rename these built-in columns:

| Built-in column | New display name |
|---|---|
| Title | Event title (maximum length 80) |
| EventDate / EndDate | Start date and time / End date and time |
| Description | Short description (required) |
| Location | Room or location |
| BannerUrl | Image |

Set the **Category** choices to:

- Academic and key dates
- Student events
- Staff events and meetings
- Professional development
- Social and wellbeing
- Public holidays
- Operational
- Community and external

Make Category required.

Add these columns:

| Internal name | Display name | Type | Required |
|---|---|---|---|
| DeliveryMode | Delivery mode | Choice: In person, Online, Hybrid | Yes |
| Campus | Campus | Choice (fill-in allowed) | Yes |
| Audience | Audience | Multi-choice: All staff, Academic staff, Professional staff, Students, External | Yes |
| OrganisingUnit | Organising unit | Choice (fill-in allowed) | Yes |
| OrganiserContact | Organiser or contact | Person | Yes |
| RegistrationRequired | Registration required | Yes/No | No |
| RegistrationLink | Registration link | Hyperlink | No |
| RegistrationCloses | Registration closes | Date only | No |
| OnlineMeetingLink | Online meeting link | Hyperlink | No |
| EventCost | Cost | Single line | No |
| AccessibilityInfo | Accessibility information | Multiple lines | No |
| MoreInfo | More information | Hyperlink | No |
| RepeatsNote | Repeats | Single line | No |
| ApprovalSent | Approval sent | Yes/No (hidden from forms, used by the approval flow) | No |

Hide the unused built-in columns from the new and edit forms: Geolocation, ParticipantsPicker, Facilities, FreeBusy, Overbook and BannerImageUrl.

The hover card reads columns by these internal names. If you use different names, update `loadSharePointDetails` in `src/components/EventHoverCard/EventHoverCard.tsx`.

## 3. Approval

Go to List settings → Versioning settings and set:

- **Require content approval for submitted items:** Yes
- **Create a version each time you edit an item:** Yes
- **Who should see draft items:** Only users who can approve items, and the author

SharePoint then adds the **My submissions** and **Approve/reject Items** views.

## 4. Views

- **Calendar:** the default month view.
- **Upcoming (agenda):** filter End date ≥ [Today], sort by Start date. Show Category, Delivery mode, Campus, Location, Audience, Organising unit and Approval status.
- **By category:** the same filter, grouped by Category.

## 5. Page

Create a page and add:

- a banner, with a gradient section background
- **Events Feed** (this web part) in the agenda layout, pointed at the list (Data source → select calendar)
- in the right column: a **Button** ("Submit an event", linking to the list's `NewForm.aspx`), a **Text** web part with links to the views, **World clock** and **Countdown timer**
- a second section with Events Feed in the carousel, grid (drag to reorder) and compact list layouts

Until the `.sppkg` is deployed to the app catalog, the Events Feed web part only loads while `npm run start` is running and the page is opened with `?debugManifestsFile=...&loadSPFX=true`.

## 6. Approval flow

Create the **approval, image and notifications** flow ([`sharepoint/flows/approval-image-and-notifications.json`](../sharepoint/flows/approval-image-and-notifications.json)). It runs when a calendar item is created or modified and the item is pending and hasn't already been sent for approval. It:

1. gives the event a category image from `SiteAssets/EventImages` if it has none
2. sets **Approval sent** to Yes, so editing the item doesn't start a second approval
3. sends a **Start and wait for an approval** request to the reviewers
4. approves or rejects the item with `ValidateUpdateListItem`, passing the reviewer's comment, and sets **Approval sent** back to No

If an item is approved some other way (for example in the Approve/reject Items view) while **Approval sent** is still Yes, the flow sets it back to No. Otherwise the next edit would go back to Pending without anyone being asked to approve it.

## 7. Event cards and Key dates dashboard

Create a custom list called *Staff Events Feed* with the columns in [`sharepoint/lists/staff-events-feed.json`](../sharepoint/lists/staff-events-feed.json). It holds a plain copy of each approved event, which is easier for list views and formatters to work with than the Events list.

Add two flows to keep it in sync:

- **sync event cards list**: on each calendar change, adds or updates the feed item when the event is approved, and deletes it when it isn't
- **remove deleted events from cards list**: deletes the feed item when the calendar event is deleted

Add the calculated columns `QuickView`, `EvWhen`, `EvMon`, `EvDay` and `EvDow` with the formulas in the list file. Then create the views, including **Event cards** and **Key dates board** (gallery views), and paste their formatter JSON in **Format current view → Advanced mode**.

For the dashboard, create a list called *Key date categories* with one row per category ([`sharepoint/lists/key-date-categories.json`](../sharepoint/lists/key-date-categories.json) has the rows and the row formatter). Each row's Title must match a Category choice exactly. On the page, put the Key date categories list web part on the left and the Staff Events Feed list web part (Key dates board view) on the right. In the right web part, turn on **Dynamic filtering**, filtering *EvCategory* by the left web part's *Title*.

## 8. Bulk import from Excel

1. Create a document library called *Event Import Files* and a list called *Bulk Event Import* (columns in [`sharepoint/lists/`](../sharepoint/lists)).
2. Upload the Excel template to Site Assets. Its `Events` sheet has a table named `Events` with these columns: Event name, Start, End, All day, Location, Category, Format, Campus, Audience, Organising unit, Description, Registration link, More info link.
3. Create the **import events from uploaded Excel file** flow. It reads every table row when a file is added to the library and adds it to Bulk Event Import. Turn on pagination (2,000 rows) and set the Apply to each concurrency to 20.
4. Create the **bulk import rows to calendar** flow. It turns each row into a pending calendar event and writes back **Imported** or **Error** with a message.
5. Optionally, create the **bulk import approval summary email** flow, which sends reviewers one email an hour instead of one per event.

The *Bulk import events* page layout is in [`sharepoint/pages/bulk-import-events.json`](../sharepoint/pages/bulk-import-events.json).

## 9. Meetings from Outlook and Teams

The **copy group calendar events to list** flow adds each new event in the Microsoft 365 group's calendar to the calendar list as *Staff events and meetings*, with the organiser, location, all-day flag and Teams link. It reads the full event through Microsoft Graph to get the organiser and the Teams link.

## 10. Next-event countdown

The **update next-event countdown** flow runs every 15 minutes. It finds the next approved event (counting all-day events from midnight Darwin time) and, if it has changed, updates the Countdown timer web part and the "Next up" and "Where" text on the page, then checks out, saves, publishes and approves the page. It finds those web parts by their control IDs, so update the IDs in the flow if you rebuild the page.

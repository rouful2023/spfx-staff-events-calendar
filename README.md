# Shared Staff Events Calendar (SharePoint Framework)

A shared internal staff calendar concept built on SharePoint Online for a work-experience placement project at Charles Darwin University (CDU). Staff submit events through a form, reviewers approve them, and approved events appear on a branded SharePoint page in several layouts.

The page is built around an extended version of the PnP **Events Feed** web part (`react-events` sample). I added a **hover details card**: rest the pointer on an event and a card opens with the full event details.

## Screenshots

**Staff Events page.** The banner, the upcoming events strip, the Submit an event and Bulk import buttons, and a world clock for the CDU campuses.

![Staff Events page](docs/screenshots/01-staff-events-page.png)

**Key dates dashboard.** Pick a category on the left and the upcoming key dates on the right filter to match. Each tile shows the date, the category and how many days are left.

![Key dates dashboard](docs/screenshots/02-key-dates-dashboard.png)

**Events feed and countdown.** Event cards with photos, plus a live countdown to the next event.

![Events feed and countdown](docs/screenshots/03-events-feed-and-countdown.png)

**Hover details card.** Rest the pointer on an event and the full details open beside it.

![Hover details card](sample3.jpg)

**Agenda with a date filter.** Filter the agenda by this week, the next two weeks, this month, this quarter or a custom range.

![Agenda with date filter](sample2.jpg)

**More layouts.** The same events in a carousel, a drag-to-reorder grid and a compact list.

![More layouts](sample4.jpg)

**Calendar month view.** The SharePoint list calendar that every approved event lands in.

![Calendar month view](docs/screenshots/04-calendar-month-view.png)

## What I built

### 1. Hover details card (new web part feature)

- Rest the pointer on an event card, or tab to it with the keyboard, and a details card opens beside it. **Esc** or scrolling closes it.
- The card shows the event image, category, title, date and time, location and campus, delivery mode, audience, organiser and organising unit, cost, accessibility notes, registration status and the full description.
- It also shows **Register**, **Join online**, **More information** and **Open event** links when the event has them.
- It works in every layout: agenda, grid, list, filmstrip, carousel, feature, masonry, marquee and compact list.
- For SharePoint list calendars, the extra submission fields are loaded the first time you hover over an event, then cached.
- The web part setting **Show event details on hover** (on by default) turns it on or off.

Code: [`src/components/EventHoverCard/EventHoverCard.tsx`](src/components/EventHoverCard/EventHoverCard.tsx), wired up in [`EventFeedWebPartRoot.tsx`](src/components/EventFeedWebPartRoot.tsx) and [`EventsFeedWebPart.tsx`](src/webparts/eventsFeed/EventsFeedWebPart.tsx).

### 2. Event submission and approval (SharePoint list)

An Events list with the submission fields defined in the project brief:

| Field | Type | Required |
|---|---|---|
| Event title (80 characters max) | Text | Yes |
| Start / end date and time | Date and time | Yes |
| Short description | Multiple lines | Yes |
| Category | Choice (8 categories) | Yes |
| Delivery mode | In person / Online / Hybrid | Yes |
| Campus | Choice | Yes |
| Audience | Multi-choice | Yes |
| Organising unit | Choice | Yes |
| Organiser or contact | Person | Yes |
| Registration required, link and closing date | Yes/No, link, date | No |
| Online meeting link, cost, accessibility information, more information, repeats | Various | No |
| Image | Link | No |

The categories are Academic and key dates, Student events, Staff events and meetings, Professional development, Social and wellbeing, Public holidays, Operational, and Community and external.

**Content approval** is turned on. A new submission stays hidden from staff until a reviewer approves it, and reviewers can reject it with a comment. The list has these views:

- Calendar (month view)
- Upcoming (agenda)
- By category
- My submissions
- Approve/reject items

See [`docs/SETUP.md`](docs/SETUP.md) for how the list and page are set up.

### 3. Staff Events page

A SharePoint communication-style page with:

- a site theme in CDU colours
- a banner
- an agenda feed with event photos and a date-range filter
- a world clock for the CDU campuses
- a countdown to the next major event
- a **Submit an event** button and links to the calendar views
- a "More ways to see what's on" section with carousel, drag-to-reorder grid and compact list layouts

### 4. Automations and the Key dates dashboard

Eight Power Automate flows run the calendar behind the scenes: approvals, keeping the event cards list in sync, bulk import from an Excel template, copying Outlook and Teams meetings from the group calendar, an hourly summary email and the next-event countdown. The Key dates dashboard lets staff pick a category and see its upcoming dates.

The list settings, calculated columns, view formatters, page layouts and flow definitions are exported in [`sharepoint/`](sharepoint), with site-specific values replaced by placeholders. [`docs/SETUP.md`](docs/SETUP.md) walks through rebuilding them.

## Running it locally

Requirements: Node.js 22.14 or later (but below 23), and a SharePoint Online tenant.

```bash
npm install
npm run start
```

Then open the hosted workbench:

```
https://<your-tenant>.sharepoint.com/_layouts/15/workbench.aspx?debugManifestsFile=https%3A%2F%2Flocalhost%3A4321%2Ftemp%2Fbuild%2Fmanifests.js&debug=true&noredir=true
```

You can also add `?debugManifestsFile=https%3A%2F%2Flocalhost%3A4321%2Ftemp%2Fbuild%2Fmanifests.js&loadSPFX=true` to any modern page.

To build a package for the tenant app catalog:

```bash
npm run build   # produces sharepoint/solution/*.sppkg
```

The web part needs these Microsoft Graph permissions, approved in the SharePoint admin centre: `Calendars.Read`, `GroupMember.Read.All`, `Sites.Read.All` and `MailboxSettings.Read`.

## Findings from testing

- **SharePoint list events show the correct local time.** In testing, events read from a Microsoft 365 group calendar appeared several hours early. The likely cause is the `MailboxSettings.Read` permission (used to read the user's time zone) not being approved.
- **Card photos come only from SharePoint list events** (the list's banner image field). Photos on Outlook group events are not shown.
- **Events lists open in SharePoint's classic interface.** So the month view is the classic calendar, and the image is set by editing the event rather than in the new-event form.

## Credits

This project extends the [PnP `react-events` sample](https://github.com/pnp/sp-dev-fx-webparts/tree/main/samples/react-events) by [João Mendes](https://github.com/joaojmendes), licensed under MIT. The original sample README is kept in [`docs/PNP-SAMPLE-README.md`](docs/PNP-SAMPLE-README.md).

My additions are the hover details card, the web part setting, and the SharePoint lists, approval, Power Automate flows, Key dates dashboard and page design for the staff calendar concept.

**Author:** MD Rouful Alam Majumder, Master of Cyber Security student at Charles Darwin University. Work-experience placement project, November 2026.

## License

[MIT](LICENSE)

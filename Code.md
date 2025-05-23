# Code

This is only relevant if you're interested in the inner workings of the application or want to make your own changes.

Yes the code is kind of bad and disorganized and I don't know what I'm doing with styling or data fetching either. There are also a lot of debugging logs left in because they don't bother me and are useful sometimes.

Most types are stored in `src/app/global.d.ts` (link) and are helpful for looking at how the database objects are handled. Enums are duplicated in `src/app/types.ts` (link) and should be imported from there when being used in the code.

To add/remove statuses (for permission or for podfics & chapters), both enums (`global.d.ts` and `types.ts`) should be altered, as well as code and styling for `StatusBadge` in `src/app/ui`, the relevant CSS file being `ui.module.css` (links)

## Tech stack

TODO: fill out

Helpful links:

- NextJS docs
- MUI docs
- SWR docs
- module css docs?
- tanstack table docs

Tech stack:

- NodeJS/TypeScript/React
- NextJS
- PostgreSQL for database, just using pg for database connection - may upgrade to something fancier at some point
- Material UI for most UI components
- TanStack Table for most of the data tables
- Handsontable for the Voiceteam tables
- Reactgrid still installed atm but not using it, was using for Voiceteam but was not full-featured enough. Will be removed at a future point. Works well for less full-featured tables
- SWR for most data fetching

## Other notes

If you're messing around with Voiceteams, be careful not to mix up an `event` and `event_id` with a `voiceteam_event` and `voiceteam_event_id`; Voiceteam events are not always clearly delineated from "regular" events in the code and routes.

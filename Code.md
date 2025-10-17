# Code

This is only relevant if you're interested in the inner workings of the application or want to make your own changes. Please feel free to get in contact with me if that's the case! I am happy to tell you more about how the application works, brainstorm ideas for your use case, or anything.

Yes the code is kind of bad and disorganized and I don't know what I'm doing with styling or data fetching either. There are also a lot of debugging logs left in because they don't bother me and are useful sometimes.

Most types are stored in `src/app/global.d.ts` (link) and are helpful for looking at how the database objects are handled. Enums are duplicated in `src/app/types.ts` (link) and should be imported from there when being used in the code.

To add/remove statuses (for permission or for podfics & chapters), both enums (`global.d.ts` and `types.ts`) should be altered, as well as code and styling for `StatusBadge` in `src/app/ui`, the relevant CSS file being `ui.module.css` (links)

## Tech stack and links to docs

- NodeJS/TypeScript/React
- [NextJS](https://nextjs.org/docs)
- PostgreSQL for database, just using pg for database connection and writing all my SQL queries myself - may upgrade to something fancier at some point
- [Material UI](https://mui.com/material-ui/) for most prebuilt UI components
- [SWR](https://swr.vercel.app/docs/getting-started) for most data fetching
- [CSS modules](https://github.com/css-modules/css-modules) for styling, also some inline styling when it's not working right or I'm lazy
- [TanStack Table](https://tanstack.com/table/latest/docs/introduction) for most of the data tables
- [Handsontable](https://handsontable.com/docs/react-data-grid/) for the Voiceteam tables since I wanted something more spreadsheet-like
- [Reactgrid](https://reactgrid.com/docs/4.0/0-introduction/) still installed atm but not using it, was using for Voiceteam but was not full-featured enough. Will be removed at a future point. Works well for less full-featured tables

## Development

`npm run dev` runs the application in development mode.

## Building

The config is currently set to ignore TS errors since there's a lot of them. This should be fixed at a future point.

If hosting on a server rather than serving from localhost, you may need to add this section to `nextConfig` in `next.config.mjs`:

```
experimental: {
  serverActions: {
    allowedOrigins: ['server hostname/IP'],
  }
}
```

## Other notes

If you're messing around with Voiceteams, be careful not to mix up an `event` and `event_id` with a `voiceteam_event` and `voiceteam_event_id`; Voiceteam events are not always clearly delineated from "regular" events in the code and routes.

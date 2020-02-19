# Time Calculator (toy)

A small React app that turns a free-form text “recipe” of clock times and offsets into a single computed moment, using [dayjs](https://day.js.org/) under the hood. It is meant for quick “when do I need to …?” sketches, not production scheduling.

## What it does

You write plain text that includes:

- **Clock times** — e.g. `4pm`, `4:30pm`, or 24-hour `16:30`
- **Offsets** — add or subtract durations with units: `ms`, `s`, `m`, `h`, `d`, `w`, `mo`, `y`

The app parses those fragments in order, builds a chain of dayjs calls starting from “now”, evaluates it, and shows:

- Relative time (“from now”)
- A friendly calendar line (today / tomorrow / etc.)
- The raw serialized dayjs value

Your **expression** and the **generated code** string are saved in the browser (`localStorage`) so they survive reloads.

## Run locally

Requires Node.js (npm).

```bash
npm install
npm start
```

Opens the dev server (Create React App). For a production build:

```bash
npm run build
```

## Example

The default text demonstrates the idea:

```text
meeting starts at 4pm,
but I want to get there -30m early,
but it takes -16m to drive there
and I need -45m to get ready.

So, when should I eat -1h lunch?
```

Edit the top textarea; the lower box shows the generated `dayjs(...)` expression. If parsing or evaluation fails, an error appears at the bottom.

## Stack

- React 16, TypeScript, Create React App
- [dayjs](https://github.com/iamkun/dayjs) with calendar and relative-time plugins
- [XRegExp](https://xregexp.com/) for named capture groups in the parsers
- [use-persisted-state](https://github.com/donavon/use-persisted-state) for persistence

## Caveats

This is a **toy**: expression evaluation uses `new Function` with a fixed `dayjs` binding. Do not paste untrusted text into it in sensitive environments. Time zones follow the browser; there is no explicit TZ picker.

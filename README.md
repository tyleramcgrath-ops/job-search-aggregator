# Job Search Aggregator

Searches multiple free, no-API-key job boards at once — Remotive, Arbeitnow, and
RemoteOK — and sorts the results by pay so the highest-paying matches show up
first. Filter by keyword, location, or a minimum salary bar to only see roles
that would be a raise over your current pay.

## Getting started

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## How it works

- `lib/jobs/sources.ts` — fetches Remotive, Arbeitnow, and RemoteOK in parallel;
  one dead source doesn't take down the others.
- `lib/jobs/salary.ts` — best-effort parser that turns each board's wildly
  inconsistent salary text/fields ("$120k-$150k", hourly rates, raw numbers)
  into a rough annual figure for sorting/filtering.
- `app/api/jobs/search/route.ts` — merges, filters, and sorts results by pay.
- `app/page.tsx` — the search UI.

## Tech stack

- [Next.js](https://nextjs.org) App Router
- [Tailwind CSS v4](https://tailwindcss.com)
- Minimal shadcn/ui-style primitives (`components/ui/`)

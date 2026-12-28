# karenloya.com

A lifestyle blog for a real client. **It is live: treat everything here as production.**
This repo is public, so keep private client and account details out of it.

Next.js 16 (App Router), React 19, TypeScript, Tailwind 4, Sanity CMS, hosted on Vercel.

## Where things live
- `app/(site)/` pages: home, about, `blog/`, `since-last-time/`
- `app/studio/[[...tool]]/` Sanity Studio, served at `/studio`
- `app/api/revalidate/` webhook for on-demand revalidation (`SANITY_WEBHOOK_SECRET`)
- `src/components/`, `src/data/constants.tsx` (nav, site metadata)
- `src/sanity/` client, GROQ queries, schemas; config in `sanity.config.ts`
- Posts live in Sanity, not in git. See [README.md](README.md) for the overview.

## Run and test
```sh
npm ci
cp .env.local.example .env.local   # fill in; never commit it
npm run dev                        # http://localhost:3000
npm run build                      # the only real check
```
The build fails without `NEXT_PUBLIC_SANITY_PROJECT_ID`, and it fetches content from Sanity.
There are no tests (`npm test` only echoes), and `npm run lint` is broken: `next lint` no longer
exists in Next 16.

## Deploy
Vercel is connected to the GitHub repo:
- **Merging or pushing to `main` deploys production**, docs-only changes included.
- Pushing another branch or opening a PR makes a preview deployment.
- `main` has no branch protection.
- `make deploy` runs `npx vercel --prod`, which ships your local folder to production. Don't.

## Domain: read before any AWS or DNS work
- DNS for karenloya.com is in **AWS Route 53**.
- The domain is **registered through Amazon**.
- Hosting is on Vercel: the apex redirects to `www`.

**Nothing in AWS may be torn down or closed until both DNS and the registration have been moved**
and the site is verified working.

## Traps
- The dataset defaults to `production`: a local Studio edits the live content.
- Pages revalidate every 60 seconds, so content changes go live without a deploy. Schema and
  query changes must stay compatible with content already published.
- The README lags the code in places (Next version, page paths).

## Never without the user
- Merge or push to `main`, or deploy any other way.
- Change DNS, nameservers, the domain registration, or Vercel and Sanity project settings.
- Create, edit, publish or delete content in Sanity. It belongs to the client.
- Delete or change anything in AWS.

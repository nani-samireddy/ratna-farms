# Ratna Farms: recovery context

Recorded 23 December 2026 for restoring work after a laptop reset. Read this first in a new assistant session, then consult the current repository and linked documents. Historical chat statements can be stale; repository state and dated validation take precedence.

## Project and checkout

Farm storefront with individual/multi-item checkout and a server-side Frappe FMS order intake integration.

- Repository: https://github.com/nani-samireddy/ratna-farms
- Restore branch: `main`
- Original checkout: `/Users/samireddynani/projects/ratna-farms`
- Starting point before the recovery commit: `ef4d919`
- Stack: Next.js App Router, standalone Node server, Docker Compose; Node 24.

## Current work and decisions

The recorded deployed hostname is ratnafarms-v2.samireddy.com, running on the home server (default port 8092). Latest code before recovery is ef4d919, FMS checkout integration.
The last project chat says ordering is unavailable until the FMS endpoint/credentials are configured. Admin WhatsApp/email notifications also await FMS setup; a successful website deployment does not complete that backend integration.
The storefront currently has sample catalogue data. Confirm orders only after a real saved FMS order reference. FMS must validate price/availability, deduplicate request_id and handle notification retries independently.

## Development and verification

```sh
npm ci
npm run dev
# Development URL: http://localhost:3000
npm run build
```

23 December 2026: source was clean before this recovery note. No FMS setup, public order submission or server deployment was performed.

## Read next

- [README.md](README.md)
- [AGENTS.md](AGENTS.md)
- [lib/catalogue.js](lib/catalogue.js)
- [lib/sample-products.json](lib/sample-products.json)

## Next steps

Implement/configure and test FMS order intake, credentials, rate limiting, catalogue integration and admin notification delivery before enabling public checkout. A local FMS app with no remote was found in the Frappe bench and is separately bundled in the recovery pack.

## Data outside Git

FMS_ORDER_URL, FMS_API_KEY, FMS_API_SECRET and Docker .env configuration stay outside Git. Farm application/database data is separate from storefront source.

## Resume prompt

> Read PROJECT_CONTEXT.md, README.md and the linked status/architecture documents. Inspect git status and the current branch. Use the private recovery pack's matching chat transcripts for earlier user decisions. Report what is preserved and what remains unverified before continuing the next requested change. Preserve existing user data and distinguish local development from production.

# NyumbaLoop 2.0 — development starter
Find. View. Move in.

A clean-room upgrade of the supplied static prototype, retaining its logo, rental-first scope and palette. This is a connected development starter, not a production-ready marketplace. Keep the original repository intact. No real listings or identity evidence are included.

## Quick start
1. Create a fresh Supabase development project with appropriate adult oversight and review the provider terms. In SQL Editor run `backend/schema.sql` once. Do not run against an existing database.
2. Enable email/password authentication and email confirmation. Configure allowed redirect URLs for localhost and the eventual development site. Set password minimum to 12 and configure CAPTCHA and rate limits before public exposure.
3. Copy the project URL and publishable key into `web/config.js`. Never use a service-role key there.
4. From this directory run `python -m http.server 8000 --directory web`. Open http://localhost:8000. The client imports a version-pinned Supabase SDK from esm.sh, requiring network access. For release, vendor a reviewed SDK with a lockfile and appropriate CSP.
5. Register two synthetic accounts and confirm their emails. In Supabase Auth > Users copy the intended advertiser UUID. In SQL Editor run `insert into public.advertisers(user_id,approved) values ('REPLACE-WITH-UUID',true);` using a real test UUID. This manual approval is for testing only.
6. Sign in as the advertiser and submit a sample listing. In SQL Editor inspect `select id,title,status from public.properties;`. Approve the chosen test listing using `select public.moderate_property('REPLACE-WITH-LISTING-UUID','published');`.
7. Open a different browser profile and search for the listing. Sign in as the second account. Save the listing, send an enquiry, request a viewing, and refresh the first account's activity. Reports remain visible to their author and database operator, not the advertiser.
8. Execute the manual acceptance checklist in docs/TESTING.md before exposing the test site.

## Deployment
Push the entire directory (including .github) to a new private development repository. Enable Pages using GitHub Actions if repository plan and terms permit. Workflow deploys only `web/`. Set the actual development URL in Supabase allowed redirects. GitHub Pages has usage restrictions; use a suitable commercial static host for the live marketplace. Do not publish this starter for real transactions. Keep staging gated or local.

## Files
- web/: responsive frontend, auth, listing search and submission, requests, saved homes, PWA manifest/offline fallback.
- backend/schema.sql: PostgreSQL schema, constrained column grants, RLS, owner actions and SQL-operator moderation.
- docs/: architecture, API, security, launch gates, research and testing.

## Current limitations
No image uploads, private evidence store, full listing editor, structured appointment responses, password reset screen, SMS, email notifications, public moderator UI, aliases, county hierarchy, independent property verification, durable rate limiting, moderation appeals or native apps. Public rows contain advertiser UUIDs but no contact fields. Email signup confirmation is provider-dependent. Search uses bounded offset pagination; stable cursor pagination remains future work. Requests are limited to one of each type per account/property. The 14-day strict visibility window is an intentional change from the original 21-day grace period. No automated database execution or live browser integration has been performed. Do not use real personal data until production gates pass.

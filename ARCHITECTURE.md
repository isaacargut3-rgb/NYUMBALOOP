# Architecture and API contract
The static frontend uses Supabase Auth and PostgREST through the JS SDK. Database RLS is the authority boundary. Frontend controls are not authorization. The supplied prototype role switcher is removed. Email accounts begin without advertiser approval. The SQL operator performs advertiser approval and moderation. Never share database dashboard access with ordinary users.

| Data object | Read | Write |
|---|---|---|
| properties | current public rows; owner sees own | approved advertiser inserts allowed fields; owner RPC pauses/reconfirms; operator publishes |
| advertisers | own approval only | operator |
| requests | sender; property owner except reports | signed-in non-owner on fresh published listing |
| favorites | own | own insert/delete |
| audit_log | operator | owner action and moderation routines |

## Client contract
- Search: `properties.select`, status published, confirmed_at within 14 days, estate/kind/rent filters, 12 rows per page.
- Submit: `properties.insert` with title, estate, kind, rent, deposit, charges, description. Server defaults determine owner and pending status.
- Requests: `requests.insert` property_id, kind (enquiry/viewing/report), message. Unique per sender/property/kind. Viewings are unstructured requests only.
- Owner actions: `rpc('owner_action',{p_id,p_action})` with pause or reconfirm.
- Moderation: SQL-only `moderate_property(uuid,text)`. No browser access granted.
- Saved homes: `favorites.insert`, `favorites.delete`, scoped by RLS.

## Next migration sequence
1. Add county/town/estate reference table and data validation, material-edit workflow with re-review, stable cursor search.
2. Add photo upload quarantine, binary validation, EXIF removal and approved derivative publishing. Separate evidence bucket and strictly scoped signed URLs. Do not store national ID numbers in public tables.
3. Add dedicated verification checks, dates, scope, expiry, reviewer and evidence references. No blanket verified badge.
4. Add restricted staff roles with MFA, case queue, append-only actor audit, suspension and appeals. Add an atomic revoke/suspend advertiser procedure that hides all listings.
5. Structured viewing slots in EAT, replies, notification outbox and retry handling, password reset and contact verification.
6. Move to SSR/Next.js when crawlable property pages and richer server workflows justify it. Preserve database/API boundary for eventual Expo client.

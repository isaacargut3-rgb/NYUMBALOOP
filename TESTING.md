# Acceptance test plan (not yet executed against Supabase)
Use two test users A (approved advertiser) and B (renter), plus anonymous session and SQL operator. Use separate browser profiles.

| Test | Expected outcome |
|---|---|
| Anonymous search | Only published listings confirmed in last 14 days |
| Anonymous insert | Denied |
| B inserts property | Denied unless explicitly approved |
| A inserts allowed fields | Pending, owner=A |
| A attempts insert with status or owner | Denied by column grant |
| B attempts direct update or moderation RPC | Denied |
| A attempts to read another pending listing | Denied |
| Operator approves A listing | Public listing visible on B device |
| B sends enquiry/viewing | A and B can read; others cannot |
| B reports listing | A cannot read report; operator and B can |
| B saves/unsaves | Only B sees saved record |
| A pauses listing | Hidden from public |
| Operator backdates confirmation >14 days | Hidden from public, even via direct API |
| A reconfirms own published listing | Fresh timestamp and audit event |
| B calls owner action on A listing | Denied |
| HTML in description | Rendered as text, not executable |
| Offline navigation | Fallback page, no cached rental availability |
| Small screen / keyboard | All controls visible and usable; check focus order and contrast |

Also verify email delivery, redirects, race conditions, error states, rate limiting, audit identity, replay and session isolation before launch. Current local checks are JavaScript syntax and manifest parsing only; do not infer backend correctness from these checks.

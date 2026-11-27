# Research and design decisions — 27 November 2026
Project sources: uploaded NyumbaLoop Brand and Implementation Proposal v2, original SRS and prototype architecture, security, roadmap and requirements traceability documents. Prototype uses localStorage and simulated roles. Proposal pages 5–9 specify listings, verification, moderation, privacy and modular architecture. Pages 10–13 specify no escrow, controlled pilot and acceptance criteria.

External references consulted:
- https://supabase.com/docs/guides/database/postgres/row-level-security — database-level authorization, grants plus RLS, separate allow/deny tests.
- https://supabase.com/docs/guides/database/secure-data — use public publishable key with RLS; never expose privileged keys.
- https://supabase.com/docs/guides/storage/security/access-control — separate object policies and private buckets for evidence.
- https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html — file validation, authorization and size limits; upload feature intentionally deferred.
- https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable — manifest, icons and HTTPS installation.
- https://www.odpc.go.ke/data-protection-compliance/index.html — data protection oversight and registration.
- https://www.odpc.go.ke/wp-content/uploads/2024/02/ODPC-Guidance-Note-on-Registration-of-Data-Controllers-and-Data-Processors.pdf — assess registration thresholds and categories.

Decisions: static web + Supabase rather than Next.js for this starter to preserve GitHub Pages compatibility. Strict 14-day expiration rather than a 21-day grace period. SQL operator moderation until a secured administrator interface exists. No real data, image uploads or identity evidence during this phase. The choices require founder review; they do not replace the original SRS. No competitor market survey or live pricing verification was performed.

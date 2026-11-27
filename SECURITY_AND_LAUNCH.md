# Security and launch gates
Development only. Use synthetic listings and accounts. Before accepting real users, appoint responsible adult operators and obtain Kenyan legal and security review.

- Review all database grants and RLS using Supabase test db/pgTAP and real independent sessions. Test default-deny and role escalation. Enforce MFA for staff. Add rate limits and abuse monitoring on every write path, including direct Data API calls.
- Add secure email configuration, redirect allowlist, password reset, account deletion and incident response. Do not log JWTs or personal messages. Review SDK supply chain and use CSP on commercial host.
- Public listing information must not include precise private addresses, identity evidence or personal contact details. Review free-text submissions. Build a private evidence retention/deletion process only after professional approval. Photos require controlled upload processing before publication.
- Establish privacy notice, terms, advertiser agreement, complaint/appeal process, lawful basis register, data retention schedule, rights request procedure, processor contracts, cross-border transfer assessment and DPIA where required. Assess ODPC registration obligations, Estate Agents Act scope, consumer protection and trademark clearance. These documents require actual entity details and professional review; no fictional legal policy is supplied.
- Configure backups and verify restoration in separate environment. Record recovery objectives and incident contacts. Protect main branch and require review.
- Do not collect rent, deposits or escrow. No biometrics or automated title checks. No paid verification.
- Launch gate: all mandatory SRS requirements implemented or explicitly waived; independent authorization tests pass; no high/critical unresolved findings; accessibility and mobile testing; approved support SOP and real inventory review. See supplied proposal pages 9–13.

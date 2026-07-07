# sealdrop — Agent Handoff Spec (E2E File-Request Product)

**Author**: Emmanuel Joliet (`ejoliet`) + Claude (retiring instance)
**Date**: 2026-07-07
**Status**: Type A spec — validation-first, no code until Gate 0 passes
**Working name**: `sealdrop` (placeholder — rename freely)

> 💡 This document is the full context transfer. The next agent should be able to act from this file alone. Resolve Open Questions and pass Gate 0 before writing product code.

---

## Purpose

**Problem**: Professionals (accountants, immigration lawyers, mortgage brokers, HR) must collect sensitive documents (IDs, W-2s, bank statements) from non-technical clients. Today they use email or client portals (Content Snare, FileInvite, Collect, SmartVault, Foyer). All incumbents hold server-side encryption keys — the vendor can read the client's passport.

**Solution**: E2E-encrypted **file-request links**. The paying host creates a link with a document checklist. The client opens it in a browser — no account, no install — drags files, which encrypt in-browser with the host's public key and land in the host's encrypted inbox. Auto-reminders chase the client until the checklist is complete. Server is zero-knowledge.

**Who pays**: The host (per-seat). Sender never pays or registers.

**Wedge**: True E2E / zero-knowledge is the differentiator no incumbent has. Workflow features (checklists, reminders, audit trail) are what buyers actually purchase — E2E is the marketing hook, not the whole product.

## Market Evidence (verified 2026-07)

| Competitor | Price point | E2E? |
|-----------|-------------|------|
| Collect (usecollect.com) | $129/mo Pro, $349/mo Business | No — server-side encryption |
| Foyer (usefoyer.com) | $19/mo per internal user | No — at rest/in transit only |
| Content Snare | ISO 27001, per-company keys | No — vendor holds keys |
| FileInvite | SOC 2, lender-focused | No |
| e2ecp (schollz) | Free, MIT | Yes — but transfer tool, no request/collect workflow |

**Structural insight**: live P2P transfer (croc, wormhole, e2ecp rooms) is commoditized and free. Money is in **async inbound collection with workflow**. e2ecp v3.x already has accounts + encrypted storage but no request mode, no checklists, no reminders, no branding.

## Strategic Decisions Already Made

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | **Do not compete on transfer** | Free tools own it; nobody pays to send a file |
| 2 | **Position as document-collection product, not "premium e2ecp"** | schollz ships fast and gives everything away; avoid roadmap collision. Compete with Content Snare on the E2E axis instead |
| 3 | **Thin product layer over a self-hosted e2ecp relay OR greenfield Go service** — do not hard-fork | MIT allows forking, but tracking upstream is churn. Open Question Q1 |
| 4 | **Concierge validation before any code** | Same lesson as the PQC Readiness Lab pivot: confirm buyers exist before building |
| 5 | **Monetization**: hosted SaaS per host seat (Lemon Squeezy or Polar as merchant of record) + self-host pro unlocked by Ed25519 offline license key | Matches Emmanuel's established pattern across P2P tools |
| 6 | Say **"zero-knowledge"**, never "HIPAA compliant" | HIPAA claims require a BAA and controls we don't have |

## Gate 0 — Validation (must pass before Phase 1)

1. Pick one niche: immigration lawyers **or** solo tax preparers.
2. Manually run 3 real document collections using e2ecp's existing account/share features (concierge MVP).
3. Landing page: "Zero-knowledge client document collection. Your clients' files, unreadable to us." Price anchored against Content Snare / Collect.
4. **Pass criteria**: ≥ 5 professionals say they would pay, or ≥ 2 pre-orders / LOIs.

> ⚠️ If Gate 0 fails, stop. Write a burn-log entry and re-scope. Do not build the product on hope.

## Product Spec (v1)

### Core flow

1. Host registers → keypair generated client-side; private key encrypted with host password (never leaves browser in plaintext).
2. Host creates a **request**: title, checklist items ("W-2", "Photo ID", "Bank statement"), optional due date, optional note. Gets a link.
3. Client opens link: sees checklist, drags files per item. Browser encrypts each file with an ephemeral key wrapped to the host's public key. Uploads ciphertext.
4. Server stores ciphertext + metadata (filename optionally encrypted too — see Q3), sends host a notification.
5. Reminder engine emails the client at configurable intervals until checklist complete.
6. Host opens inbox, decrypts in-browser, downloads or previews.

### Tier gating

| Feature | Free | Pro (per seat) | Team |
|---------|------|----------------|------|
| Active requests | 1 | Unlimited | Unlimited |
| Storage quota | 200 MB | 20 GB | 100 GB+ |
| Retention | 7 days | 90 days | Configurable |
| Checklists + auto-reminders | — | ✅ | ✅ |
| Branding + custom subdomain | — | ✅ | ✅ |
| Delivery receipts / audit log | — | ✅ | ✅ |
| Seats, roles | 1 | 1 | N + SSO (v2) |
| Self-host pro (offline Ed25519 license) | — | ✅ | ✅ |

### Non-Goals (v1)

- Live P2P transfer UI (exists free everywhere; e2ecp covers it)
- eSignatures, forms, CRM integrations (incumbent moats — later)
- HIPAA/BAA offering
- Mobile apps (responsive web only)
- Full ASL of features from Content Snare — win on E2E + simplicity

## Architecture

```
Browser (host)  ── WebCrypto: keygen, decrypt ──┐
Browser (client) ─ WebCrypto: encrypt+upload ──┤
                                               ▼
                     Go API server (auth, requests, reminders, quotas)
                                               │
                     Postgres (users, requests, checklist state, audit)
                                               │
                     Object storage (S3-compatible) — ciphertext blobs only
                                               │
                     Email provider (Mailjet or Resend) — reminders/receipts
```

> 💡 File requests are async → this is a relay+storage product, **not** Emmanuel's PeerJS star-topology stack (online-only). e2ecp's Go + Postgres shape is the right base pattern.

### Crypto contract

- Per-file: AES-256-GCM with random key; key wrapped via ECDH P-256 (or X25519 — Q2) to host public key. Mirrors e2ecp's proven scheme.
- Host private key: encrypted client-side with key derived from password (Argon2id). Server stores only the encrypted blob.
- **Recovery**: 12/24-word recovery phrase generated at signup. Lost password + lost phrase = lost files. This must be explicit in UX copy — it is the price of zero-knowledge and the honest counter to incumbents' recovery story.
- License keys (self-host pro): Ed25519 offline verification, embedded public key, per Emmanuel's existing pattern. **Never commit private signing key** (burned item: cullroom committed an Ed25519 private key — rotate-and-never-again rule applies).

## Recommended Stack (confirm one round with Emmanuel)

| Layer | Chosen | Why | Rejected |
|-------|--------|-----|----------|
| API | Go (stdlib + chi or echo) | Matches e2ecp pattern; single binary; Emmanuel-adjacent | Node (heavier ops), FastAPI (fine, but Go relay reuse) |
| DB | Postgres + sqlc | e2ecp precedent; typed queries | SQLite (fine for self-host tier — offer both) |
| Blob store | S3-compatible (MinIO self-host / S3 hosted) | Ciphertext only; cheap | DB blobs (bloat) |
| Frontend | Vanilla JS + WebCrypto, no build step | Emmanuel's locked convention; sender page must be dead simple | React (unneeded weight for sender page) |
| Email | Mailjet or Resend | e2ecp uses Mailjet; Resend simpler API | — |
| Payments | Lemon Squeezy or Polar (MoR) | Established pattern; handles VAT | Stripe direct (tax burden) |

## Agent Build Instructions

> Implement only after Gate 0 passes. Follow RDD: update this spec first when scope changes. Maintain `implementation-notes.md` and a burn log. Produce `EXPLAINER.md` post-implementation. Run the `/quiz` merge gate.

### Build Order

| Phase | Deliverable | Done when |
|-------|-------------|-----------|
| 0 | Gate 0 evidence + landing page | Pass criteria met, documented |
| 1 | Scaffold: Go API, Postgres migrations, CI, `make lint`/`make test` | Green pipeline |
| 2 | Crypto core: keygen, wrap/unwrap, browser encrypt/decrypt round-trip | Playwright test: encrypt→upload→decrypt byte-identical |
| 3 | Request flow: create link, checklist, sender upload page | Two-browser E2E test passes |
| 4 | Reminders + notifications | Email fires on schedule in test harness |
| 5 | Billing: seats, quotas, Lemon Squeezy/Polar webhooks | Test-mode purchase unlocks Pro |
| 6 | Self-host: Docker Compose (API+Postgres+MinIO), Ed25519 license check | `docker compose up` → working instance; license gates branding |
| 7 | Audit log, receipts, branding | Acceptance checklist below |

### Constraints

- Secrets via env vars only; `.env` git-ignored; no account IDs or tokens in committed files.
- Server must never receive plaintext file bytes or unwrapped keys — enforce with a test that greps upload payloads.
- `AIDEV-` grep-friendly comments for non-obvious decisions.
- Sender page: works with JS on any evergreen browser, zero dependencies beyond WebCrypto, loads < 100 KB.
- Coverage ≥ 80%; tests never hit real email/payment APIs (mocks).

### Acceptance Criteria

- [ ] Gate 0 evidence documented in `docs/validation.md`
- [ ] Encrypt/decrypt round-trip test passes cross-browser (Playwright)
- [ ] Server-side plaintext-leak test passes
- [ ] Reminder engine idempotent (no double-send on restart)
- [ ] Free/Pro gating enforced server-side, not just UI
- [ ] Self-host compose verified from clean machine
- [ ] Recovery-phrase flow tested including intentional loss path
- [ ] Pricing page live, anchored vs Content Snare/Collect
- [ ] No "HIPAA" claims anywhere in copy

## Risks & Burned Items to Respect

| Risk | Mitigation |
|------|-----------|
| schollz adds request mode to e2ecp | Ship workflow depth (reminders, branding, audit) fast; niche marketing he won't do |
| Buyers don't care about E2E | Gate 0 tests exactly this; lead with time-saved, E2E as trust closer |
| Key-loss support burden | Recovery phrase mandatory at signup; explicit copy; export-keys feature |
| Committed private keys (cullroom incident) | License signing key in offline storage only; pre-commit secret scan in CI |
| Scope creep toward full portal suite | Non-Goals list is binding for v1 |

## Open Questions

- [ ] **Q1**: Greenfield Go service vs thin layer calling self-hosted e2ecp relay? (Lean: greenfield, reuse e2ecp's crypto pattern only — avoids upstream coupling.)
- [ ] **Q2**: P-256 (WebCrypto native, e2ecp parity) vs X25519 (needs libsodium.js)? Lean: P-256 for zero-dependency sender page.
- [ ] **Q3**: Encrypt filenames/metadata too? (Better privacy, worse host UX for search.) Decide at Phase 2.
- [ ] **Q4**: Niche for Gate 0 — immigration lawyers or tax preparers? Emmanuel picks.
- [ ] **Q5**: Product name + domain.

## Next Steps

1. Emmanuel: answer Q1–Q5 (one message).
2. Run Gate 0 concierge test (2 weeks max).
3. If pass: Phase 1 scaffold; if fail: burn-log entry + rescope.

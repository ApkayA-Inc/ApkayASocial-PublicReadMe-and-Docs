# ApkayASocial

**A commercially licensed, extensible social platform — engineered from the ground up in TypeScript, designed to be deployed and operated by customers.**

ApkayASocial is ApkayA Inc.'s greenfield social-platform product: identity, social graph, content, messaging, realtime, media, stories, and communities — built as a modular monorepo with a commercial licensing control plane, not as a monolithic app. An inherited legacy codebase serves strictly as a *functional reference* for feature surface; no legacy source is used.

- **What it is:** a deployable social-platform product **and** the reusable platform foundation beneath it
- **Direction:** greenfield rebuild (ADR-009) · commercial, licensed, customer-deployable distribution (ADR-011)
- **Owner / maintainer:** Albert Camings, ApkayA Inc.
- **Status:** feature-complete across core domains at the API (+ web) layer, verified by **1,867 tests across five suites** — **pre-deployment** (no live database or production host yet; see [Project status](#project-status))

> **Deeper brief:** [`docs/INVESTOR_MVP_AND_PRODUCT_OVERVIEW.md`](docs/INVESTOR_MVP_AND_PRODUCT_OVERVIEW.md) — the MVP definition, capability matrix, and investment narrative.

## Executive overview

Social platforms are usually built one of two ways: as a consumer network (billions of dollars, winner-take-most) or by patching a legacy PHP script (fast to buy, expensive to own — insecure by inheritance, three API generations deep in debt). ApkayASocial takes a third position: **social platform infrastructure + product** — a modern, TypeScript-first platform a customer can license, deploy, and extend, with an architecture designed from day one for commercial distribution.

- **For customers (platform operators):** own your audience, data, brand, and monetization without platform fees or lock-in. The licensing control plane (Ed25519 signed licenses, activation, entitlements) is designed in — not bolted on.
- **For developers:** one shared Zod contract layer between API and web, repository ports with swappable implementations, authorization centralized in policy boundaries rather than scattered across route handlers.
- **For the business:** every future surface — creator economy, marketplace, plugins, live, podcast — lands on the same foundation: entitlement registries, provider ports, and a ledger-first money model.

The platform is substantially built: its core domains — identity, social graph, content and feed, messaging, notifications, media, stories, communities, forums, blogs, jobs, crowdfunding, movies & games, and account/plans — are implemented and tested at the API and web layers. Store & commerce remains a shared contract (`packages/shared/src/commerce.ts`) without a shipped surface. What remains before first revenue is deployment plumbing (live database, hosting, payment provider) — an execution step, not a design risk.

## The product

ApkayASocial is a full social platform: users register and establish a verified identity, build a profile, and connect through a follow/approval-based social graph. They publish posts with media, discover content through feeds, hashtags, trending, and an explore grid, share ephemeral stories with audience control, message privately or in groups with realtime delivery and presence, and organize into communities (groups and business pages) with roles, moderation, events, and announcements. A plans/entitlements subsystem and a verification workflow provide the first commercial layer, and a browser-native camera with effect packs sits on a media pipeline that handles image processing, video transcoding, signed delivery, and CDN configuration.

Behind the product sits the platform: a licensing control plane (code-complete, deployment pending), an extensibility contract for plugins/themes/effect packs with a capability registry and Ed25519-signed distribution, and honest-degradation seams throughout — every unbuilt dependency (payments, live streaming, podcast distribution) is a typed provider port that reports "unavailable" rather than faking capability.

## What exists today

Everything below is implemented in this repository and verified by hermetic tests (2026-10-21). "API layer" means the REST surface is complete; web coverage is noted per row.

| Capability | Status | Notes |
|---|---|---|
| Identity & auth | Implemented (API + web) | Register/login/refresh/logout, Argon2id, 15-min JWTs + hashed one-time refresh tokens, email verification, password reset & change, session list/revoke, TOTP 2FA + recovery codes, account deactivation/deletion, GDPR JSON export |
| Profile & social graph | Implemented (API + web) | Profiles with visibility ladder, follow (incl. approval-gated requests), block/mute, user search, extended profile fields, close friends |
| Pokes | Implemented (API + web) | Phase 27 slice 1 (ADR-111): received-poke list with the legacy's **consumed** semantic (poking back clears theirs), one outstanding per direction as a schema rule, the shipped block ladder (uniform 404), `poked` notification; **no kill switch claimed** |
| Gifts | Implemented (API + web) | Phase 27 slice 2 (ADR-112): an operator-authored catalog and a **free** send — no price, balance or ledger anywhere; the sender is session-derived and the image catalog-resolved (the legacy's `api/v2` rules), the shipped block ladder (uniform 404), `gifted` notification, received-only `/gifts` history; catalog images are external https references, not platform media |
| Reels | Implemented (API + web) | Phase 27 slice 3 (ADR-113): a **presentation mode over posts** — no new table, no migration; a reel is a live post carrying a server-sniffed video asset, served with **one server-resolved `videoUrl`**; the legacy `watched_reels` cookie became a bounded client-held `seen` set (≤200 ids, over the bound a 400); discovery posture with blocks excluded before the limit; `/reels` vertical feed; **no view counting, no ads** |
| Albums | Implemented (API + web) | Phase 27 slice 4 (ADR-114): an album is a **named post** — one nullable column (`posts.albumName VARCHAR(52)`), **no albums entity, no child posts**; `albumName` rides the shipped post create/edit routes (the community route rejects it with a 400), `GET /v1/users/:username/albums` serves the posts ladder with a first-media signed cover, and `/u/[username]/albums` renders the grid; **the 4-photo bound is a reduction**, a body is required, and no index is added |
| Custom profile fields | Implemented (API + web) | Phase 27 slice 5 (ADR-115): operator-authored profile questions as **rows** in two new tables (migration `42_profile_fields`) — no runtime DDL, the type is immutable, a bound shrink that would orphan an answer is a 409, `required` is enforced on value writes; the catalogue is public in placement order, members write one atomic batch, and answers appear on the FULL public profile only; the legacy's per-member `ALTER TABLE` is deliberately not inherited |
| Page ratings | Implemented (API) | Phase 27 slice 6 (ADR-116): one **insert-once** rating per (page, member) on the legacy **1–4** scale (a five-star habit is a 400), with an optional 2000-character plain-text review; the aggregate is **counts per level + total**, never an average; duplicate writes are a 409 (the native unique key makes the legacy's application-only check race-free); the shipped community ladder gates both routes behind a **uniform 404**, and blocked pairs are filtered before the limit. **API-only** — pages have no web UI yet; migration `43_page_ratings` is authored offline and never executed. No update/withdraw path, no money |
| Memories | Implemented (API + web) | Phase 27 slice 7 (ADR-117): "one year ago today" is a **read-only UTC calendar-day predicate** over the member's own live, non-community posts — **no table, no migration**; February 29 answers an empty list (never March 1); `GET /v1/me/memories` is newest-first and paged, with no operator gate; `/memories` reuses `PostList`; the follower friendversary query and the legacy's client-triggered notification are **recorded gaps** |
| Family | Implemented (API + web) | Phase 27 slice 8 (ADR-118): a **directed, labelled kinship pair** in a dedicated `family_relations` table (migration `44_family`, authored offline) with request→accept; **one label per pair** (a second add either direction is a 409); only the **11 genuinely reciprocal terms** mirror — `nephew`/`grandson` are one-way claims with a recipient **"Claims about you"** surface; six routes behind the shipped ladder; blocked pairs filtered before paging; `family_requested`/`family_accepted` are silenceable; web `/family` + `/u/[username]/family` |
| Content & feed | Implemented (API + web) | Posts, comments/replies, reactions, saved/hidden, hashtags, windowed trending, explore grid, author-declared sensitivity axis (display policy, never access control) |
| Messaging | Implemented (API + web) | 1:1 + group chats, read state, message reactions & replies, DM privacy scopes, block-aware delivery |
| Notifications & realtime | Implemented (API + web) | In-app notifications with per-type opt-outs, live delivery, typing indicators, presence (Socket.IO; API-owned audiences) |
| Media pipeline | Implemented (API + web) | Magic-byte-validated uploads with caps/quotas, sharp image processing + thumbnails, local + S3 storage (verified against MinIO), viewer-bound signed URLs, ffmpeg video transcode worker (BullMQ), CDN config layer, server-side effect rendering |
| Stories | Implemented (API + web) | Create/tray/view, audiences (followers/close friends), polls, viewer lists, story mute, 24h expiry |
| Camera & effects | Implemented (web) | Browser-native getUserMedia photo camera, first-party effect packs, Ed25519-verified pack distribution envelope; video capture not yet supported |
| Communities (groups + pages) | **API layer** | Full REST surface: membership ladder, moderation actions, rules, events + RSVP, announcements, community chat, page business profiles + visitor posting — **no web UI yet** |
| Forums | Implemented (API + web) | Native re-implementation (Phase 21, ADR-063): sections → forums → threads → quoted replies, all four slices landed |
| Blogs & publishing | Implemented (API + web) | Phase 22 (ADR-064): blogs, categories/tags, the platform's **one** sanitized-rich-HTML surface (server-side allowlist at write), all four slices landed |
| Jobs | Implemented (API + web) | Phase 23 (ADR-065/066): job board, salary ranges, screening questions, structured applications, all four slices landed |
| Crowdfunding | Implemented (API + web) | Phase 24 (ADR-070): campaigns + raised ledger; the money rails that *exist* are ledger-first, and release/refund remains blocked on a payout destination |
| Movies & games | Implemented (API + web) | Phase 26 (ADR-078/089/090/091/092), all five slices landed — **the one big-seven phase with no money surface at all** |
| Plans & verification | Implemented (API + web) | Subscription plans with entitlement registry, integer-minor-unit money shapes, ledger-first purchase seam (no payment gateway wired — honest 503), verification requests + admin queue, first admin web surface (`/admin`) |
| Admin console | Implemented (web + API) | Phase 11 slices 1–7 landed (ADR-083…088/093/094, **slice plan exhausted**): append-only audit spine + browser, reports/moderation queue, capability mechanism, account + content moderation, announcements, the effective-config panel, and a one-section-registry console with sticky anchor nav |
| Extensibility | Contract + architecture | Extension manifests, 16-capability registry, entitlement namespaces, signed effect-pack distribution; plugin runtime, theme loader, marketplace deferred |
| License server | Code complete (20/20 tests) | Ed25519 signed licenses, activation/validation/revocation — separate control-plane service, **not deployed** |
| Live streaming, podcasts | Architecture only | Design-of-record docs + provider ports; zero implementation |
| Advertising | **Inert slices landed** | Design of record (ADR-017) + **slices 1–4 of nine** of the ad-serving architecture (ADR-107/108/109/110): the port chain, the capping/continuity engine, the operator ad config, and placement/provider + per-placement pricing. All of it is **inert and ships no advertising feature** — no adapter, no provider credential, no ad-request route, no player, no creative, no impression event, and **no money** (the `creatorShareBps` field denominates a creator share of gross but has **no reader**). `ADS.*` is `Phase 15-adjacent / owner-gated (slices 1–4 LANDED)` |
| Creator economy, marketplace, AI, mobile, Web3 | Planned | Roadmap phases 10, 13, 15, 19, 17–18 |

**Honest limits (pre-deployment):** all **44 database migrations (00–43)** are hand-written, and **no migration has ever been applied to a database that matters** — there is no live `DATABASE_URL` anywhere. CI **applies every one of them, in order, to a real `postgres:16`, and then proves the migrated database realizes `schema.prisma` exactly** (`prisma migrate diff --exit-code`) — with one current exception, stated honestly: **`41_albums` (ADR-114), `42_profile_fields` (ADR-115) and `43_page_ratings` (ADR-116) were authored after the last green migration gate (`39654526388`, 2026-10-21) and no push after it triggered a CI run, so none has been executed anywhere.** Getting that gate green took two real defects, both invisible to review: the *filenames* were wrong first (Prisma sorts migration directories lexicographically, so `2_messaging` sorted after `10_communities`; the ten single-digit prefixes are now zero-padded, ADR-080), and then the *column types* were (60 columns across 25 tables declared `TEXT` where the schema declares `@db.VarChar(N)` — a genuinely more permissive database than the schema describes; ADR-081). **The gate is green, most recently in CI run `39654526388` (2026-10-21), which applied all 41 then-ledger migrations; run `38241154480` (2026-10-12) was the first to execute `38_ad_placements` anywhere — greenfield, in a throwaway container.** The three container images **do** build (proven in CI); none has yet been booted against a live database. There is no production host; a Coolify/Vercel deployment path is written down ([`docs/DEPLOYMENT_RUNBOOK.md`](docs/DEPLOYMENT_RUNBOOK.md)) but unexercised. No payment gateway is wired; notifications are in-app only (no email/push); no feature consumes plan entitlements yet; `/healthz/ready` reports readiness honestly, but nothing in front of the API consumes it yet.

## MVP

The initial commercial product is **a licensed, single-tenant social platform a customer deploys for their own community** — the built core, deployed:

1. **Create an account** — register, verify email, optionally enable TOTP 2FA
2. **Establish identity** — profile with privacy controls (visibility ladder, follow approval, DM scope, online-status opt-out)
3. **Discover** — search users, trending hashtags, explore grid
4. **Connect** — follow (with approval), block/mute, close friends
5. **Publish** — posts with media, sensitive-content declaration, stories with audience control
6. **Communicate** — DMs and group chats with realtime delivery, typing, presence
7. **Stay informed** — live notifications with per-type preferences
8. **Build community** — groups and pages with roles, moderation, events, announcements, chat *(API surface today; web UI is MVP-closing work)*
9. **Operate & monetize** — admin verification queue, subscription plans with entitlement grants, license activation *(license-server deployment + app wiring is MVP-closing work)*

**What the MVP is not:** everything in the roadmap. Creator payouts, marketplace, live streaming, podcasts, AI, native mobile, and Web3 are future expansion — architecture and research exist for some, implementation does not.

## Why ApkayASocial

- **Greenfield, not a fork.** The legacy PHP reference informed the feature surface (what a social product must do), while every line of the shipping code is new TypeScript on a modern stack. Legacy structural debt — three coexisting API generations, database-reading realtime services, PHP theme injection surfaces — is documented and deliberately not inherited.
- **Contracts everywhere.** One shared Zod schema layer validates on both the web client and the API. Repository, storage, mailer, payment, presence, and provider seams are typed ports with swappable implementations and in-memory test doubles.
- **Authorization as a boundary, not a scatter.** Graph and content visibility rules live in `social/policy.ts` + `auth/rbac.ts`; every route composes them instead of re-deriving rules. Block denials are indistinguishable 404s — no oracles.
- **Money modeled before money exists.** Integer minor units, ledger-first immutable purchase rows, operator-set prices, and a Noop payment provider that fails honestly. No invented rates, no copied gateways.
- **Honest degradation as a design rule.** Unwired capability is a typed "unavailable" — never a fake livestream, fake checkout, or fabricated offline status.
- **Distribution built into the architecture.** The customer application holds only public keys; the license server is the sole holder of signing keys. Extensions distribute through signed, integrity-checked envelopes.

## Platform architecture

```
apps/web (Next.js 15)  ──HTTP──▶  apps/api (Fastify 5, /v1)
       │                              │  │
       │ Socket.IO (authenticated)    │  └─ worker entrypoint (ffmpeg transcode,
       ▼                              │     sharp effect jobs — BullMQ + Redis)
apps/realtime ◀── internal emit ─────┘
                    │
packages/shared (Zod DTOs + domain logic — single contract for API & web)
packages/db (Prisma 6 schema + 43 migrations, 00–42 — Postgres/Neon)
packages/ui (design tokens + .aui-* component styles)
license-server (separate control plane — Ed25519 signing, activation, entitlements)
```

- **Realtime holds no authorization data.** The API decides every audience; the realtime service is a stateless delivery layer with per-user rooms.
- **Media is a pipeline, not a route.** Sniffed-type uploads → caps/quotas → processing → rendition ladder → viewer-bound signed URLs → CDN-configurable origin. An asset's visibility is the visibility of what it's attached to.
- **Extensibility is a contract.** Extension manifests with a closed capability registry (least-privilege by default), lifecycle states, entitlement namespaces (`ext:`, `plan:`, `ai:`, `core:`), and signed distribution envelopes.

## Security & trust

Implemented and test-verified foundations (not a guarantee — a list of controls):

- **Credentials:** Argon2id password hashing (hash-wasm); passwords never logged or exported
- **Sessions:** 15-minute access JWTs (`sid`+`jti`), hashed one-time refresh tokens, replay → session revocation, per-session sign-out, password change revokes all other sessions
- **2FA:** RFC 6238 TOTP with AES-256-GCM-sealed secrets (fail-closed without env key), one-time hashed recovery codes, throttling with lockout
- **Rate limiting:** global + per-route limits on auth, mutation, and sensitive surfaces
- **Privacy:** profile visibility ladder, follow approval, DM scopes, last-seen opt-out, per-type notification opt-outs, indistinguishable-404 block semantics, GDPR account export
- **Media safety:** magic-byte content sniffing (client MIME ignored), size caps, quotas before write, viewer-bound HMAC-signed TTL URLs, path-traversal-proof storage keys
- **Supply chain & secrets:** `.env` never committed, gitleaks in CI, no private signing keys in the customer application
- **Testing:** **1,707 tests across five suites** (executed 2026-10-12: api 992 — 987 pass / 5 env-gated skips / 0 fail; shared 466; web 219; realtime 10; license-server 20 — the last of these is a standalone service and is **not** covered by `pnpm -r test`)

## Commercial architecture

ApkayASocial is designed to be **sold as a licensed, customer-deployed platform** (ADR-011):

| Component | State |
|---|---|
| Customer application (this monorepo) | Under active build — core domains implemented |
| License server (control plane) | **Code complete** (20/20 tests): Ed25519 signing, activation/validation/refresh/revoke, key rotation, entitlements — **not deployed** |
| Release/distribution service (signed manifests) | Architecture only |
| Web installer | Deferred (owner decision) |

Deployment, editions, and pricing are pending owner decisions; the product license is **undecided** (no `LICENSE` file — see [Provenance & legal](#provenance--legal)).

## Roadmap

### Now (feature completion — deployment is PARKED by the owner's direction)
- **Phase 11 — Admin Platform: slices 1–7 are LANDED (2026-09-16/17/20/26/30, ADR-084/085/086/087/088/093/094) — the phase's slice plan is EXHAUSTED.**
  Slice 1 built the append-only audit spine and the reports/moderation queue on it (ADR-084);
  slice 2 the centralized capability mechanism (ADR-085); slice 3 the account-level moderation
  routes (ADR-086); slice 4 the account console they needed (ADR-087); slice 5 the
  **audit browser** — `GET /v1/admin/audit`, the platform-wide operator trail (ADR-088);
  slice 6 site-wide announcements plus the read-only effective-config panel (ADR-093); and
  slice 7 the console consolidation — one section registry with sticky anchor nav (ADR-094).
  Researched and designed 2026-09-14 (ADR-083) — see
  [`docs/APKAYA_ADMIN_ARCHITECTURE.md`](docs/APKAYA_ADMIN_ARCHITECTURE.md). This is the phase
  that made the `moderator` rung real: it has been reserved in `ROLE_RANK` since Phase 2, and
  nothing could grant it until `admin:grant --role moderator` was added here.
  **Two follow-ups are filed and NOT built:** the two no-caller port methods the slice-5 sweep
  found (`isFollowing`, `findPollByStoryId`), and filters on the audit list (which need the
  port widened across both twins first).
- **Phase 27 — Legacy Parity Sweep: slices 1 (Poke), 2 (Gifts), 3 (Reels), 4 (Albums), 5 (Custom profile fields), 6 (Page ratings), 7 (Memories) and 8 (Family) are LANDED (2026-10-21/22 and 2026-12-02/03/04, ADR-111 through ADR-118); slices 9+ are NOT AUTHORIZED.**
  A dedicated `pokes` table (migration `39_pokes`), the legacy's **consumed** semantic promoted to a
  schema rule (`@@unique(senderId, recipientId)`), the shipped block ladder as the only gate (uniform
  404), the `poked` notification, and `/pokes` plus a profile action. **No kill switch is claimed** —
  the legacy's `poke_system` gates only its list page and neither send path, and architecture §8
  permits either a switch that works or none. Registry: `PARITY.POKE`, `PARITY.GIFT`. **Slice 2 (Gifts)** adds `gifts` + `user_gifts` (migration `40_gifts`) — a **free** catalog whose sender is session-derived and whose image is catalog-resolved, with the same uniform-404 ladder, a `gifted` notification, a received-only `/gifts` history and an audited operator create/retire surface. **Slice 3 (Reels)** is the sweep's **first slice that mints nothing at all** — no table, no column, no migration (the ledger stays 41, 00–40): a live post carrying a server-sniffed `kind='video'` media asset (a choice, not parity — the legacy's predicate is unread), the discovery posture with blocked pairs excluded before the limit, newest-first, paging as a **bounded client-held `seen` set** standing in for the legacy `watched_reels` cookie, one `videoUrl` resolved by media-key match and signed for the viewer, and the `/reels` feed. The video predicate is hand-written SQL because attachments carry no post foreign key, and it **has never been executed against a database — there is no `DATABASE_URL` anywhere**. **No view counting, no ads, no upload path, no kill switch claimed.** **Slice 4 (Albums)** adds `posts.albumName VARCHAR(52)` (migration `41_albums`, ledger 42, 00–41 — **authored offline, never executed**) and nothing else: the legacy has no albums table, only a name on a post, and its per-photo child posts belong to a single-media model the native post does not share. The write path is the shipped post routes, and the community create route **rejects** `albumName` with a 400 rather than discarding it; `GET /v1/users/:username/albums` runs the posts ladder with a narrow DTO and the first media URL signed per viewer; the web adds `/u/[username]/albums`, the profile link and the Composer field. **The 4-photo bound is a REDUCTION**, a body is required (a departure), and **no index is added** (asserted-but-unmeasured was refused). Registry: `PARITY.ALBUM`. **Slice 5 (Custom profile fields)** adds `profile_field_definitions` + `profile_field_values` (migration `42_profile_fields`, ledger 43 (00–42) — **authored offline, never executed**): operator-authored questions stored as ROWS, never runtime DDL, with an immutable type, `required` enforced on value writes, a 409 where a bound shrink would orphan an answer, the catalogue served in placement order, one atomic member write, answers on the FULL public profile only, and an audited admin console section; the legacy's per-member `ALTER TABLE Wo_UserFields` is deliberately not inherited. Registry: `PARITY.PROFILE_FIELD`. **[PUSHED 2026-12-02 (`74dd16fb..9aa98991`, clean fast-forward, no force; no CI run created). The authorization is CONSUMED and the hold is RE-ARMED.]** **Slice 6 (Page ratings)** adds one table, `page_ratings` (migration `43_page_ratings`, ledger 44 (00–43) — **authored offline, never executed**), with **one insert-once row per (page, member)** on the **legacy 1–4 scale carried exactly**, an optional 2000-character plain-text review, and an aggregate that is **counts per level + total — never an average**. **Slice 7 (Memories)** adds **no table and no migration**: "one year ago today" is a read-only **UTC half-open calendar-day predicate** over the member's own live, non-community posts; February 29 answers empty (never March 1), `GET /v1/me/memories` is newest-first and **paged** (1..50, default 20 — a stated departure from the legacy's unpaged query) with no operator gate, and `/memories` reuses `PostList`; the follower friendversary query and the legacy's client-triggered notification are recorded gaps. Registry: `PARITY.MEMORIES`. **Pushed 2026-12-03 (`f60b1fec..ee955f06`); no push-triggered CI run; the hold is RE-ARMED; slices 8+ remain unauthorized.** Both routes ride the shipped `canViewCommunity` ladder to the **uniform 404**; a duplicate write is a **409**; blocked pairs are filtered before the limit; and there is **no update or delete path** (the legacy has neither). The native unique key corrects the legacy's application-only, TOCTOU-racy existence check. **API-only** — communities/pages have no web UI in this repository, so no ratings screen is built (recorded, not silent). Registry: `PARITY.PAGE_RATING`. **Slices 7+ are not authorized.** **[PUSHED 2026-12-02 — the owner said *"push it"* after this slice landed.** Range **`401c4982..26c4219e  main -> main`**, a clean fast-forward (**no force**), carrying `9b45c5aa` + `cced4a32`, after merging ten license-server Dependabot commits (`ccce0a48..401c4982`); PR #24 was then merged on the remote as `eed76d19`, with our commit as its first parent. **No push-triggered CI run was created for `26c4219e` or `eed76d19`** (0 runs by `head_sha`; the repository's last push-triggered run is `40497155384` at `31a9ff3e`, 2026-10-27), so **no CI result exists for this slice** and `41_albums` remains unexecuted. The authorization is **CONSUMED** and the hold is **RE-ARMED**.]**
  Design of record: [`docs/APKAYA_LEGACY_PARITY_ARCHITECTURE.md`](docs/APKAYA_LEGACY_PARITY_ARCHITECTURE.md).
- **Advertising (ad-serving architecture, ADR-017/107/108/109/110): slices 1–4 of nine are LANDED, all of them inert** (three by construction, slice 4 by default).
  Slice 1 built the port chain (`Surface → AdOrchestrator → AdvertisingService → AdvertisingProvider`,
  `NoopProvider` default) on the shipped feed (ADR-107); slice 2 the capping/continuity engine in the
  orchestrator (ADR-108); slice 3 the operator ad config — caps + UX policy — behind an audited admin
  surface *and* the console panel (ADR-109); and slice 4 provider/placement selection plus per-placement
  pricing (ADR-110). **It ships no advertising feature**: no adapter, no provider credential, no ad-request
  route, no player, no creative, no impression or view event, and **no money** — an installation that
  configures nothing serves a byte-identical feed. Slices 5–9 are **not authorized**, and `ADS.*` keeps
  `owner-gated` in the feature registry's phase column — now annotated `Phase 15-adjacent / owner-gated
  (slices 1–4 LANDED — ADR-110)`, the act ADR-107/108/109 each refused and slice 4 could take honestly.
- Everything below this line is **parked, not cancelled** — the owner's directive (2026-09-14):
  *"lets just leave all deployment related thing because this project is not even complete with
  features and functionalities yet so lets complete it."* **The money-gated phases (10 Creator,
  16 Economy, 17 Web3) are parked until everything else is done.**

### Next — parked by that same directive (not cancelled)
- Live database provisioning (Neon) — first real migration run; **all 43 migrations (00–42) remain unrun live**
- Production hosting (API, web, realtime, worker, license server)
- Communities web UI (the API surface is complete)
- Payment provider selection + purchase seam wiring
- End-to-end verification against a live deployment

### After that
- Email/push notification delivery; account-recovery flows; passkeys/OAuth login
- Entitlement consumption at feature seams (upload caps, durations)
- License-server deployment + app-side entitlement wiring (Phase 14)
- Production hardening (Phase 20): observability, multi-instance realtime, load validation

### Platform expansion
- Creator platform & economy (Phase 10/16): subscriptions, tips, paid content, payouts — ledger-first
- Marketplace & developer ecosystem (Phase 13): plugin/theme/effect-pack distribution, `ext:` entitlements
- Live streaming (Phase 10b, architecture landed) · Podcasting (Phase 15b, architecture landed) · Advertising (slices 1–4 of nine landed and inert — see [Now](#now-feature-completion--deployment-is-parked-by-the-owners-direction))
- AI platform (Phase 15) behind provider abstractions

### Long-term vision
- Native mobile clients (Phase 19) · Web3 / token economy (Phases 17–18, all decisions TBD — nothing invented without explicit owner authorization)
- Legacy-surface acquisition (Phases 21–27, ADR-037): forums, blogs, jobs, crowdfunding, store & commerce, movies & games, long-tail parity — re-implemented natively

Full roadmap: [`docs/PRIORITY_06_MASTER_PRODUCT_ROADMAP.md`](docs/PRIORITY_06_MASTER_PRODUCT_ROADMAP.md)

## Technology

| Layer | Choice |
|---|---|
| Language & runtime | TypeScript on Node.js ≥ 22 (native type stripping) |
| Monorepo | pnpm 11 workspace |
| API | Fastify 5 |
| Web | Next.js 15 (App Router) + React 19 |
| Realtime | Socket.IO 4 |
| Database | PostgreSQL via Prisma 6 (Neon-compatible); 43 migrations (00–42; **zero-padded prefixes are load-bearing** — Prisma sorts the directories lexicographically, so `2_messaging` would otherwise sort *after* `10_communities`. See ADR-080.) |
| Contracts | Zod schemas in `packages/shared` (single source of truth, API + web) |
| Media | sharp (image processing), ffmpeg (transcode, args-array spawn, no shell), BullMQ + ioredis (queues) |
| Storage | Provider port — local disk default, S3-compatible (verified against MinIO), CDN config layer |
| Auth crypto | Argon2id (hash-wasm), jose (JWT), Ed25519 (license signing, effect-pack distribution) |

## Repository structure

| Path | What it is |
|---|---|
| `apps/api` | Fastify 5 REST API (`/v1`) + the media worker entrypoint |
| `apps/web` | Next.js 15 web client — includes the first admin surface (`/admin`) |
| `apps/realtime` | Socket.IO 4 realtime service (authenticated, API-owned audiences) |
| `apps/admin` | Reserved placeholder (admin console package name parked) |
| `packages/shared` | Zod DTOs + domain logic shared by API and web |
| `packages/db` | Prisma 6 schema + migrations |
| `packages/ui` | Design system — CSS tokens + `.aui-*` classes + React wrappers |
| `license-server/` | ApkayA License Server (control plane, separate deployment) |
| `docs/` | Engineering knowledge base + product/feature/research registers |
| `infra/` | `docker-compose.dev.yml` (Postgres 16 + Redis 7 for local dev), `docker/{api,realtime,worker}.Dockerfile`, `README.md` |

## Development / quick start

```bash
pnpm install
pnpm -r test                    # workspace tests (api + shared + realtime + web)
pnpm --filter @apkaya/web build # web production build
```

To actually run the stack, bring up the local database first:

```bash
docker compose -f infra/docker-compose.dev.yml up -d   # Postgres :5432, Redis :6379
pnpm --filter @apkaya/db db:generate
pnpm --filter @apkaya/db db:deploy                     # applies all 43 migrations (00-42)
pnpm --filter @apkaya/api admin:grant --email you@example.com   # your first admin
```

Then start the processes (each in its own terminal):

```bash
pnpm dev:api        # Fastify on :3000
pnpm dev:realtime   # Socket.IO on :4001
pnpm dev:web        # Next.js on :3001
pnpm --filter @apkaya/api worker   # media worker (needs Redis)
```

`admin:grant` exists because **`User.role` has no other writer anywhere in the codebase** — without it a fresh install can never reach the admin-gated routes. The complete walkthrough, including every required secret and the production deploy order, is [`docs/DEPLOYMENT_RUNBOOK.md`](docs/DEPLOYMENT_RUNBOOK.md).

Environment: each app reads its **own** directory's `.env` — copy `apps/api/.env.example` → `apps/api/.env`, `apps/web/.env.example` → `apps/web/.env.local`, and `apps/realtime/.env.example` → `apps/realtime/.env`. Bring up Postgres and Redis with `docker compose -f infra/docker-compose.dev.yml up -d`. **No live `DATABASE_URL` exists yet in any hosted environment** — Neon provisioning is an owner action item; until then the Prisma repositories are exercised by hermetic tests with in-memory doubles. The full path from a fresh clone to a running stack, and the production deployment order, are in [`docs/DEPLOYMENT_RUNBOOK.md`](docs/DEPLOYMENT_RUNBOOK.md).

## Testing & CI

- **Hermetic by default:** repository ports have in-memory doubles; no test touches a live database. Real-infrastructure tests (S3/MinIO round-trip, ffmpeg transcode, BullMQ/Redis round-trip) are env-gated and run in CI.
- **Verified 2026-12-04 (ADR-118, current):** api 1087 tests (1082 pass, 5 env-gated skips, 0 fail) · shared 511/511 · web 261/261 · realtime 10/10 · license-server 20/20 — **1,889 tests total (1,884 passing)**, `next build` green (`/u/[username]/family` 2.1 kB / 135 kB First Load; **50 `page.tsx` files**, +2), typecheck 59+6+4+2 with no drift. Migration ledger **45 (00–44)** — `44_family` is authored offline and has never been executed; `41_albums`, `42_profile_fields` and `43_page_ratings` remain unexecuted too. **Local commits only 2026-12-04; the push hold is ARMED; slices 9+ remain unauthorized.**
- **Verified 2026-12-03 (ADR-117):** api 1076 tests (1071 pass, 5 env-gated skips, 0 fail) · shared 507/507 · web 254/254 · realtime 10/10 · license-server 20/20 — **1,867 tests total**, `next build` green (`/memories` 4.27 kB / 110 kB First Load; route count 48 `page.tsx` / 25 top-level), typecheck 59+6+4+2 with no drift. Migration ledger **unchanged at 44 (00–43)** — this slice minted no migration; `41_albums`, `42_profile_fields` and `43_page_ratings` remain authored and unexecuted anywhere. **Pushed 2026-12-03 (`f60b1fec..ee955f06`, clean fast-forward, no force; no push-triggered CI run); the hold is RE-ARMED; slices 8+ remain unauthorized.**
- **Verified 2026-12-03 (ADR-116):** api 1068 tests (1063 pass, 5 env-gated skips, 0 fail) · shared 499/499 · web 250/250 · realtime 10/10 · license-server 20/20 — **1,847 tests total**, `next build` green (route count unchanged at 24 top-level routes / 47 `page.tsx`), typecheck 59+6+4+2 with no drift. Migration ledger **44 (00–43)**: `43_page_ratings`, `42_profile_fields` and `41_albums` are authored and none has ever been executed anywhere. **Pushed 2026-12-03 — the hold is RE-ARMED; slices 7+ remain unauthorized.** **[PUSHED 2026-12-03 — the owner said "push it": range `a89c5f3f..e3be0136`, clean fast-forward, no force; NO push-triggered CI run was created (0 by `head_sha`), so `43_page_ratings` remains unexecuted anywhere. The authorization is CONSUMED; the hold is RE-ARMED; slices 7+ remain unauthorized.]** **[THEN PUSHED 2026-12-03 — the owner said *"push all local commits"*; this docs-sync commit was pushed under a second, separate authorization (clean fast-forward, no force; no CI run created). Both authorizations CONSUMED; the hold is RE-ARMED; slices 7+ remain unauthorized.]** **[Verified 2026-12-02 (ADR-115):** api 1055 tests (1050 pass, 5 env-gated skips, 0 fail) · shared 495/495 · web 250/250 · realtime 10/10 · license-server 20/20 — **1,830 tests total**, with the `next build` production gate green (`/settings` 15.5 kB / 144 kB First Load; route count unchanged at 24 top-level routes / 47 `page.tsx`). Migration ledger **43 (00–42)**: `42_profile_fields` and `41_albums` are authored and neither has ever been executed anywhere. Measured by re-running every suite on its own. A first parallel run flaked once in `apps/realtime` (websocket timing) and passed standalone twice. **PUSHED 2026-12-02 — the owner said *"push it"* after this entry was written: range `74dd16fb..9aa98991`, clean fast-forward, no force; no push-triggered CI run was created (`head_sha=9aa98991` → 0), so these remain local measurements. The hold is RE-ARMED.** **[THEN PUSHED 2026-12-02 — the owner said *"push all local commit"*; the docs-sync commit was pushed as `9aa98991..a89c5f3f` (clean fast-forward, no force; no push-triggered CI run was created) under a second, separate authorization, which is CONSUMED. The hold is RE-ARMED; slices 6+ remain unauthorized. This follow-up note is a LOCAL commit.]**
- **Verified 2026-10-21 (ADR-113):** api 1025 tests (1020 pass, 5 env-gated skips, 0 fail) · shared 480/480 · web 233/233 · realtime 10/10 · license-server 20/20 — **1,768 tests total**, with the `next build` production gate green (`/reels` 2.08 kB). Measured by re-running every suite on its own, not carried forward.
- **CI (`.github/workflows/ci.yml`):** gitleaks secret scan (HEAD-scoped) → license-server tests → workspace tests (with Redis + ffmpeg services) → web production build → **migrations against a real `postgres:16`** (they must apply in order *and* fully realize `schema.prisma`, checked with `prisma migrate diff --exit-code`) → **container images** (all three Dockerfiles built, then the API image booted and polled on `/healthz`). The last two jobs are new as of ADR-079. **They ran for the first time on 2026-09-13, and their failures have been the most useful thing that has happened to this repo's deployability.** The `images` job first proved the containerization assumption correct and then exposed a fatal env var missing from the test itself — **it is now GREEN: the API image builds, boots and answers `/healthz`.** The `migrations` job has found two real defects in sequence: first that the 34 migrations had **never been applicable in order in any environment, including a fresh PC** (Prisma sorts migration directories lexicographically — `2_messaging` after `10_communities`; fixed by zero-padding, ADR-080), and then that **60 columns disagreed with `schema.prisma`** even though every migration applied cleanly and `migrate status` agreed (ADR-081). Applying in order and being *recorded* as applied are both blind to a column whose type is wrong while every insert still succeeds — which is why the third gate exists. **All five jobs are GREEN as of CI run `38241154480` (2026-10-12, `36d213e7`)** — all **39** migrations apply in order to a real `postgres:16`, fully realize `schema.prisma`, and that run is the first ever to execute `38_ad_placements` anywhere. **[CORRECTED 2026-10-21 (the ADR-113 push): the latest green run is `39654526388` at `08d9f0be`** — all five jobs, **41** migrations (00–40) applied in order, *"Database schema is up to date!"*, *"No difference detected."* `38_ad_placements`, `39_pokes` and `40_gifts` each had their first execution there-in-sequence, **greenfield only**; **none of the 41 has ever run LIVE**, and there is still no `DATABASE_URL` anywhere.]** **[CORRECTED 2026-12-02 (the ADR-114 push): no push-triggered CI run was created for `26c4219e` or `eed76d19`** (0 runs and 0 check-runs by `head_sha`; the last push-triggered run is `40497155384` at `31a9ff3e`, 2026-10-27). The latest green run therefore remains `39654526388` at `08d9f0be`, which applied **41** migrations (00–40); **the 42nd, `41_albums`, has still never been executed anywhere.** The PR #24 branch (`e8ce4463`, license-server only) passed CI run `45904608230`, but it did not exercise the merged tree. **No migration has run LIVE and there is still no `DATABASE_URL` anywhere.** The ADR-115 push also created no CI run (`head_sha=9aa98991` → 0).]** **[CORRECTED 2026-12-02 (ADR-115): the ledger is now 43 (00–42)** — `42_profile_fields` was authored offline after ADR-115 and has never been executed anywhere, and no CI run has been triggered since `39654526388`; the latest green migration run still applied only the then-ledger **41** migrations (00–40). **No migration has run LIVE and there is still no `DATABASE_URL` anywhere.**]**
- Node runs TypeScript natively; relative imports need explicit `.ts` extensions.

## Documentation

1. [`docs/INVESTOR_MVP_AND_PRODUCT_OVERVIEW.md`](docs/INVESTOR_MVP_AND_PRODUCT_OVERVIEW.md) — MVP & product overview (investor brief)
2. [`docs/AI_CURRENT_STATE.md`](docs/AI_CURRENT_STATE.md) — **evidence-backed status register (engineering authority)**
3. [`docs/SESSION_HANDOFF.md`](docs/SESSION_HANDOFF.md) — latest session handoff
4. [`docs/TASKS.md`](docs/TASKS.md) · [`docs/CHANGELOG.md`](docs/CHANGELOG.md) · [`docs/CHECKPOINTS.md`](docs/CHECKPOINTS.md) — task register, history, checkpoints
5. [`docs/AI_DECISIONS.md`](docs/AI_DECISIONS.md) — ADRs through ADR-111 (architecture is decision-driven)
6. [`docs/PRIORITY_05`](docs/PRIORITY_05_IMPLEMENTATION_STATUS_MATRIX.md) / [`PRIORITY_06`](docs/PRIORITY_06_MASTER_PRODUCT_ROADMAP.md) / [`PRIORITY_07`](docs/PRIORITY_07_FEATURE_REQUIREMENTS.md) — status ledger, roadmap, requirements
7. [`docs/APKAYA_MASTER_PROJECT_SPECIFICATION.md`](docs/APKAYA_MASTER_PROJECT_SPECIFICATION.md) — the single vision entry point
8. [`AI_DOCUMENTATION_INDEX.md`](AI_DOCUMENTATION_INDEX.md) → [`AI_CONTEXT.md`](AI_CONTEXT.md) — full documentation map

## Provenance & legal

ApkayASocial is a **greenfield rebuild**. An inherited legacy (PHP) codebase — licensed via a code marketplace — is used strictly as a functional reference for feature surface and behavior; it exists only on a separate branch (`legacy-source-reference`) and phone-storage copy, is never merged to `main`, and no legacy source is copied into the product. Third-party copyright and license notices are preserved; ApkayA Inc. does not claim authorship of inherited material. The project's own product license is **undecided** (no `LICENSE` file; owner decision pending). Details: [`docs/PROJECT_PROVENANCE.md`](docs/PROJECT_PROVENANCE.md) · [`LEGAL_AND_ATTRIBUTION.md`](LEGAL_AND_ATTRIBUTION.md) · [`docs/APKAYA_COMMERCIAL_ARCHITECTURE.md`](docs/APKAYA_COMMERCIAL_ARCHITECTURE.md)

## Project status

**Last verified 2026-10-12** — this README describes the repository as directly inspected and tested on that date. Core platform domains are implemented and tested; the project is **pre-deployment** (no live database, no production host, no payment provider). The deployment-readiness work landed in September — a first-admin CLI, container definitions, a local compose stack, and CI jobs that prove the migrations and build the images — and **all five CI jobs are now green** at the pushed tree, with the migration job applying all **39** migrations (00–38) to a real `postgres:16` and proving the result realizes `schema.prisma` exactly. **None of them has ever been applied to a database that matters** — there is still no live `DATABASE_URL`. This file is a summary — `docs/AI_CURRENT_STATE.md` remains the evidence-backed engineering status authority.

## Contact / partnership

For partnership, investment, licensing, or strategic inquiries, contact ApkayA Inc.

## Closing

ApkayASocial's bet is that the next wave of social products is built, not joined — operators who want to own their platform the way they own their infrastructure. The foundation for that is already standing: a tested, contract-driven, license-ready platform with every major social domain implemented and every future surface — creator economy, marketplace, plugins, live, podcast, AI — designed to land on it. What remains is deployment, not invention.

---

> **README maintenance rule:** update this file (and sub-package READMEs) in the same change as the code it describes — replace stale details rather than appending history. **README.md is an investor/public-facing summary; `docs/AI_CURRENT_STATE.md` remains the evidence-backed engineering status authority.** Never treat this file as the sole source of truth for implementation state.

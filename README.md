# NeoTube Platform Design & Plan

## 1) Platform Overview
NeoTube is a clean, human-driven social video network focused on communities, creativity, and trust. It is dark-mode by default with a neon cyber aesthetic, and **never** includes monetization or AI features. The platform is empty by default—content only appears after real users upload it—and all feeds are strictly chronological with no hidden algorithms or shadow moderation.

**Non‑negotiables**
- **No monetization**: no ads, payments, or premium tiers.
- **No AI features**: no AI recommendations, auto-moderation, or AI content creation.
- **Empty by default**: no seed content, no demo posts, no auto-posts.
- **Chronological only**: feeds show newest-first without ranking.
- **No shadow bans**: all enforcement is visible, reasoned, and logged.

**Core principles**
- **Human-first**: user intent and community trust above growth hacks.
- **Transparency**: public rules, changelog, and visible enforcement.
- **Security-first**: immutable audit logs and strict admin controls.
- **Community-led**: hubs, events, and watch parties centered on people.
- **Secure ownership**: bootstrap flow assigns a single Owner in a locked transaction.

**Platforms**
- Web (desktop & mobile) — responsive PWA
- Android native app
- iOS native app
- Dark mode by default (light mode optional only if explicitly added later)

**Content types**
- **NeoClips** (short-form)
- **NeoVideos** (long-form)
- **Live streams**
- **Stories** (temporary)
- **Community posts** (text / media)

**Empty-by-default behavior**
- Home, Search, Profile, Hubs show clear empty-state CTAs (Upload / Create Hub).
- No demo content, no seed data, no auto-posts.
- No trending or suggestions.

## 2) Role & Permission Matrix

| Action / Permission | Owner | Super Admin | Admin | Moderator | User |
|---|---:|---:|---:|---:|---:|
| Global settings dashboard | ✅ | ✅ | ❌ | ❌ | ❌ |
| Enable/disable features | ✅ | ✅ | ❌ | ❌ | ❌ |
| Maintenance / read-only mode | ✅ | ✅ | ❌ | ❌ | ❌ |
| Content visibility rules (global) | ✅ | ✅ | ❌ | ❌ | ❌ |
| Platform announcements (global posts) | ✅ | ✅ | ✅ | ❌ | ❌ |
| Force logout / force update | ✅ | ✅ | ❌ | ❌ | ❌ |
| Platform statistics | ✅ | ✅ | ✅ (limited) | ❌ | ❌ |
| Database maintenance (safe actions only) | ✅ | ✅ | ❌ | ❌ | ❌ |
| Grant/revoke admin roles | ✅ | ❌ | ❌ | ❌ | ❌ |
| View any user profile (admin view) | ✅ | ✅ | ✅ | ✅ | ❌ |
| Ban / unban users | ✅ | ✅ | ✅ | ✅ (limited) | ❌ |
| Mute users (comments/chat/uploads) | ✅ | ✅ | ✅ | ✅ | ❌ |
| View strike history | ✅ | ✅ | ✅ | ✅ | ❌ |
| Reset strikes (logged) | ✅ | ✅ | ❌ | ❌ | ❌ |
| Force username change | ✅ | ✅ | ✅ | ❌ | ❌ |
| Account deletion (GDPR safe) | ✅ | ✅ | ✅ | ❌ | ❌ |
| View any content | ✅ | ✅ | ✅ | ✅ | ❌ |
| Remove content (reason required) | ✅ | ✅ | ✅ | ✅ | ❌ |
| Lock comments | ✅ | ✅ | ✅ | ✅ | ❌ |
| Age-restrict content | ✅ | ✅ | ✅ | ✅ | ❌ |
| Restore deleted content | ✅ | ✅ | ✅ | ❌ | ❌ |
| Create / delete hubs | ✅ | ✅ | ✅ | ❌ | ✅ (create) |
| Assign / transfer hub ownership | ✅ | ✅ | ✅ | ❌ | ❌ |
| Lock / archive hubs | ✅ | ✅ | ✅ | ✅ (lock only) | ❌ |
| View hub reports | ✅ | ✅ | ✅ | ✅ | ❌ |
| Access moderation inbox | ✅ | ✅ | ✅ | ✅ | ❌ |
| Review appeals | ✅ | ✅ | ✅ | ✅ | ❌ |

**Notes**
- Owner is singular and created only through Bootstrap Mode or a secure server-only change.
- No shadow bans; any restriction must be visible to the user with reason and logs.

## 3) Admin Dashboard UX
**Global layout**
- Left nav: Overview, Users, Content, Hubs, Reports, Appeals, Logs, Settings, System
- Header: environment status (live / maintenance / read-only), quick actions, alerts
- Visual language: neon purple + cyan accents, glassmorphism cards, high contrast

**Key sections**
- **Overview**: platform KPIs (users, uploads, storage, traffic) + alerts
- **Users**: search, filter, admin-view, strike history, ban/mute controls
- **Content**: media browser, reports integration, delete/restore/age-restrict
- **Hubs**: manage hubs, ownership transfer, lock/archive, hub reports
- **Reports**: unified report inbox with priority queue
- **Appeals**: case detail, evidence timeline, decision log
- **Logs**: immutable audit log (filter by actor, target, action)
- **Settings**: feature flags, rules page editor, announcements, visibility policies
- **System**: maintenance mode, read-only, force logout/update, emergency lockdown

## 4) Admin User Flows

**A) Ban user flow**
1. Search user → open admin view
2. Review profile, strikes, content, and reports
3. Select ban (temp/permanent)
4. Provide required reason & duration
5. Confirm and log action
6. User receives clear ban notice + appeal link

**B) Content removal flow**
1. View content (direct or from report)
2. Select remove
3. Required reason + optional notes
4. Confirm → content removed, audit log written
5. User sees removal reason

**C) Appeal review flow**
1. Open appeal from inbox
2. View evidence (content + history)
3. Choose uphold/reverse/modify
4. Write decision rationale
5. Audit log + user notification

**D) Hub ownership transfer**
1. Open hub → manage ownership
2. Select new owner
3. Confirm transfer + log
4. Notify hub stakeholders

**E) Maintenance mode flow**
1. Settings → System → Maintenance
2. Choose mode (maintenance/read-only)
3. Provide notice message + start time
4. Confirm → action logged + users notified

## 5) Database Schema (users, roles, logs)

**Users**
- `users(id, email, username, display_name, password_hash, status, created_at)`
- `user_profiles(user_id, bio, avatar_url, banner_url, links_json)`
- `user_sessions(id, user_id, ip, device, last_seen_at)`

**Roles & permissions**
- `roles(id, name)` → Owner, SuperAdmin, Admin, Moderator, User
- `user_roles(user_id, role_id, granted_by, created_at)`
- `permissions(id, key, description)`
- `role_permissions(role_id, permission_id)`

**Platform settings & transparency**
- `platform_settings(id, maintenance_mode, read_only, visibility_policy, updated_at)`
- `feature_flags(id, key, enabled, updated_by, updated_at)`
- `announcements(id, title, body, published_at, created_by)`
- `public_changelog(id, version, summary, published_at)`

**Audit logs (immutable)**
- `audit_logs(id, actor_id, action, target_type, target_id, reason, metadata_json, created_at)`

**Moderation**
- `reports(id, reporter_id, target_type, target_id, reason, status, priority, created_at)`
- `appeals(id, report_id, appellant_id, message, status, decision, decided_by, decided_at)`
- `strikes(id, user_id, reason, created_at, expires_at, created_by)`

**Content**
- `videos(id, owner_id, type, title, description, status, age_restricted, created_at)`
- `video_files(id, video_id, storage_key, duration, resolution, size_bytes)`
- `subtitles(id, video_id, language, body, created_by)`
- `comments(id, video_id, user_id, body, status, created_at)`
- `community_posts(id, hub_id, user_id, body, status, created_at)`
- `stories(id, user_id, media_key, expires_at, created_at)`
- `streams(id, user_id, status, started_at, ended_at)`
- `watch_parties(id, host_id, video_id, status, created_at)`

**Hubs**
- `hubs(id, name, description, owner_id, status, created_at)`
- `hub_members(hub_id, user_id, role, joined_at)`
- `hub_events(id, hub_id, title, starts_at, created_by)`

## 6) API Structure (Admin + Public)

**Public API (v1)**
- `POST /auth/register`
- `POST /auth/login`
- `GET /feed` (chronological, no algorithm)
- `POST /videos` (upload)
- `GET /videos/:id`
- `POST /videos/:id/comments`
- `POST /videos/:id/like`
- `POST /videos/:id/repost`
- `POST /videos/:id/subtitles`
- `POST /watch-parties` (watch together)
- `POST /stories`
- `POST /streams` (create live stream)
- `GET /hubs`
- `POST /hubs` (create)
- `GET /hubs/:id`
- `POST /hubs/:id/events`

**Admin API (v1/admin)**
- `GET /admin/overview`
- `GET /admin/users?query=...`
- `POST /admin/users/:id/ban`
- `POST /admin/users/:id/mute`
- `POST /admin/users/:id/force-username`
- `POST /admin/content/:id/remove`
- `POST /admin/content/:id/restore`
- `POST /admin/content/:id/age-restrict`
- `GET /admin/reports`
- `POST /admin/reports/:id/resolve`
- `GET /admin/appeals`
- `POST /admin/appeals/:id/decision`
- `POST /admin/settings/feature-flags`
- `POST /admin/settings/maintenance`
- `POST /admin/announcements`
- `GET /admin/logs`

## 7) Security Model
- **Auth**: JWT + refresh tokens, rotating on use
- **RBAC**: Role-based access control with permissions table
- **Bootstrap Owner**: enforced in DB transaction with lock
- **2FA**: mandatory for admin roles
- **Immutable audit log**: append-only table with external log streaming
- **Rate limits**: admin actions and login
- **Session monitoring**: IP and device history
- **Emergency lockdown**: disable uploads & comments quickly
- **Visibility transparency**: user-facing strike history and ban reasons

## 8) Moderation & Appeal Flow
- Unified report inbox with priority
- Evidence timeline (content + user history)
- Decision options: remove / warn / ban / no action
- Appeals: user can appeal all enforcement actions
- All moderation actions logged and visible to users

## 9) Empty-State UX Texts
- **Home:** “No videos yet. Be the first to upload a NeoClip.”
- **Search:** “Nothing here yet. Try a different query or upload a video.”
- **Profile:** “This profile is empty. Upload your first NeoVideo.”
- **Hubs:** “No hubs found. Create your first NeoHub.”
- **Comments:** “No comments yet. Start the conversation.”

## 10) MVP Scope + Roadmap

**MVP (Phase 1)**
- Auth + profiles
- Video upload (NeoClips + NeoVideos)
- Chronological feed
- Comments, likes, reposts
- Manual subtitles
- Watch together
- Hubs (basic create/join)
- Reports + moderation inbox
- Owner bootstrap flow

**Phase 2**
- Live streams
- Stories
- Events & watch parties
- Appeals panel

**Phase 3**
- Platform analytics dashboards
- Advanced moderation tooling
- Public platform changelog

## Secure Bootstrap Owner (Auto-Owner)

**Recommended: Option A — Deployment Secret**
- Env var: `NEOTUBE_OWNER_SECRET`
- First registration submits secret (one-time) while Bootstrap Mode is active
- Server verifies secret in a DB transaction with lock
- On success: assigns Owner role and disables Bootstrap Mode permanently
- All attempts logged in immutable audit log

**Option B — Allowed Email / Domain**
- Env var: `NEOTUBE_OWNER_EMAIL` (exact email) or allowed domain list
- Only that email can become Owner during Bootstrap Mode

**Option C — Server Console Only**
- Owner created by a one-time CLI command
- Bootstrap Mode turns off immediately after creation

**Bootstrap Mode rules**
- If active, show public message: “Platform is not initialized yet. Owner setup required.”
- Never store or return secret to client
- Owner can only change via secure server-only procedure + audit log

## Tech Stack (Suggested & Justified)

**Frontend**
- Web: React + TypeScript + Vite (fast, modern, PWA-ready)
- Mobile: React Native or native Swift/Kotlin if performance needs demand it

**Backend**
- Node.js + NestJS (structured, scalable, RBAC-friendly)

**Database**
- PostgreSQL (relational, transactional, audit log friendly)

**Video Storage & CDN**
- S3-compatible object storage + CDN (Cloudflare or similar)

**Auth & Roles**
- JWT + refresh + RBAC (role/permission tables)

**Logging & Audit**
- Append-only audit log table, streamed to SIEM for immutability

**Scalability**
- Stateless API with horizontal scaling
- Background jobs for encoding & moderation queues
- Object storage for media
- CDN edge delivery

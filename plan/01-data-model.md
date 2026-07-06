# 01 — Data Model (Supabase)

## Principles

- **One latest-location row per user** (`locations`, PK = user_id, upserted) — cheap to subscribe to, cheap to query. Append-only history lives in a separate table (`location_history`) that nothing reads in MVP but which feeds place detection in v2.
- **RLS is the privacy layer.** The client never filters friends' data itself; if a row is returned, the viewer is allowed to see it.
- **All tables in `public`**, all access through RLS. Service-role key only in Edge Functions and the bot simulator.

## Tables

### `profiles`
Created by trigger on `auth.users` insert; completed during onboarding.

```sql
create table profiles (
  id           uuid primary key references auth.users(id) on delete cascade,
  username     text unique check (username ~ '^[a-z0-9_]{3,20}$'),
  display_name text not null default '',
  avatar_color text not null default '#7C5CFF',   -- avatar bubble bg
  avatar_emoji text not null default '😎',         -- MVP avatars = emoji + color (no image upload)
  is_bot       boolean not null default false,
  onboarded    boolean not null default false,
  created_at   timestamptz not null default now()
);
```

### `friendships`
One row per edge, normalized so `user_lo < user_hi` (enforced by check) — prevents duplicate A→B / B→A rows.

```sql
create type friendship_status as enum ('pending', 'accepted');

create table friendships (
  user_lo      uuid not null references profiles(id) on delete cascade,
  user_hi      uuid not null references profiles(id) on delete cascade,
  status       friendship_status not null default 'pending',
  requested_by uuid not null references profiles(id),
  created_at   timestamptz not null default now(),
  accepted_at  timestamptz,
  primary key (user_lo, user_hi),
  check (user_lo < user_hi),
  check (requested_by in (user_lo, user_hi))
);
```

Helper: `create function are_friends(a uuid, b uuid) returns boolean` — `security definer`, checks an accepted row for `(least(a,b), greatest(a,b))`. Used by every friend-gated RLS policy.

### `locations` (latest position, one row per user)

```sql
create table locations (
  user_id    uuid primary key references profiles(id) on delete cascade,
  lat        double precision not null,
  lng        double precision not null,
  accuracy   real,          -- meters
  heading    real,          -- degrees, for avatar orientation
  speed      real,          -- m/s, drives "moving" status
  battery    real,          -- 0..1, shown on friend sheet (Zenly signature)
  is_paused  boolean not null default false,  -- MVP privacy toggle; when true, friends' reads are blocked
  updated_at timestamptz not null default now()
);
alter publication supabase_realtime add table locations;
```

### `location_history` (append-only; v2 place detection fuel)

```sql
create table location_history (
  id         bigint generated always as identity primary key,
  user_id    uuid not null references profiles(id) on delete cascade,
  lat        double precision not null,
  lng        double precision not null,
  accuracy   real,
  recorded_at timestamptz not null default now()
);
create index on location_history (user_id, recorded_at desc);
```
Written on every upsert to `locations` via trigger (throttled: skip if last history row for user is <60s old). Retention: pg_cron deletes rows >30 days (v2 tunes this).

### `invites` (deep-link / QR friend adds)

```sql
create table invites (
  code       text primary key default encode(gen_random_bytes(6), 'base64url'),
  inviter_id uuid not null references profiles(id) on delete cascade,
  created_at timestamptz not null default now(),
  expires_at timestamptz not null default now() + interval '7 days'
);
```
Redemption goes through an RPC (`redeem_invite(code)`) that creates a pending-or-accepted friendship — see `05-friends.md`.

### `conversations`, `conversation_members`, `messages`
Modeled for groups; MVP only ever creates 1:1.

```sql
create table conversations (
  id         uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now()
);

create table conversation_members (
  conversation_id uuid references conversations(id) on delete cascade,
  user_id         uuid references profiles(id) on delete cascade,
  last_read_at    timestamptz not null default now(),   -- drives unread badges
  primary key (conversation_id, user_id)
);

create table messages (
  id              bigint generated always as identity primary key,
  conversation_id uuid not null references conversations(id) on delete cascade,
  sender_id       uuid not null references profiles(id),
  content         text not null check (char_length(content) between 1 and 2000),
  created_at      timestamptz not null default now()
);
create index on messages (conversation_id, created_at desc);
alter publication supabase_realtime add table messages;
```

RPC `get_or_create_dm(other uuid)` — `security definer`; verifies friendship, returns existing 1:1 conversation or creates one atomically.

### `push_tokens` (built in MVP schema; used in v2 notifications)

```sql
create table push_tokens (
  user_id    uuid references profiles(id) on delete cascade,
  token      text,
  platform   text not null default 'ios',
  updated_at timestamptz not null default now(),
  primary key (user_id, token)
);
```

### v2 tables (schema drafted now, migrated later)
- `places` — id, user_id, kind (`home|work|custom|detected`), name, lat, lng, radius_m, confidence, detected_at. See `04-location-tracking.md`.
- `circles` + `circle_members` — see `05-friends.md`.
- `privacy_settings` — per-user + per-friend precision overrides. See `08-privacy.md`.

## RLS policies (the important ones)

| Table | Operation | Policy |
|---|---|---|
| profiles | select | self, OR accepted friend, OR **row is a pending-request counterpart**, OR looked up via username search RPC (search uses a `security definer` RPC returning only `username/display_name/avatar_*` so strangers can't scrape full profiles) |
| profiles | update | `id = auth.uid()` |
| friendships | select | `auth.uid() in (user_lo, user_hi)` |
| friendships | insert | `auth.uid() = requested_by` AND `status = 'pending'` AND not blocked (blocklist is v2) |
| friendships | update | counterpart only (accept), via RPC `respond_to_request` |
| friendships | delete | either party (unfriend / cancel / decline) |
| locations | select | `user_id = auth.uid()` OR (`are_friends(auth.uid(), user_id)` AND `not is_paused`) |
| locations | insert/update | `user_id = auth.uid()` |
| location_history | all | `user_id = auth.uid()` only (friends never read raw history) |
| conversations / members / messages | select | member of conversation |
| messages | insert | `sender_id = auth.uid()` AND member of conversation |
| push_tokens | all | `user_id = auth.uid()` |

**Realtime caveat:** `postgres_changes` respects RLS, so the friend-gated `locations` policy is what makes realtime private. Verify this explicitly (test below).

## Migrations & workflow

- Migrations live in `supabase/migrations/` via Supabase CLI; local dev against `supabase start` (Docker), pushed with `supabase db push`.
- Generated types: `supabase gen types typescript` → `src/types/database.ts`, run in CI so drift fails the build.
- Seed script `supabase/seed.sql`: your test user + 5 bot profiles + friendships + starting locations (details in `05-friends.md`).

## Implementation steps

1. Init Supabase project + CLI; local stack running.
2. Migration 1: `profiles` + auth trigger + username RPC. RLS on.
3. Migration 2: `friendships` + `are_friends()` + request RPCs.
4. Migration 3: `locations` + `location_history` + history trigger + realtime publication.
5. Migration 4: `invites` + `redeem_invite` RPC.
6. Migration 5: chat tables + `get_or_create_dm` + realtime publication.
7. Migration 6: `push_tokens`.
8. Seed script; typegen wired into `package.json` script.

## Verification criteria

- [ ] `supabase db reset` runs clean end-to-end (all migrations + seed).
- [ ] As user A (anon key), `select * from locations` returns only self + accepted friends' rows.
- [ ] Setting `is_paused = true` on B hides B's row from A immediately (fresh select AND no further realtime events delivered to A).
- [ ] A cannot insert a friendship where `requested_by != A`, cannot update another user's location, cannot read messages of a conversation they're not in (write SQL tests for each as authenticated role).
- [ ] Upserting `locations` twice within 60s produces exactly one `location_history` row.
- [ ] Typegen output compiles; a wrong column name in app code fails `tsc`.

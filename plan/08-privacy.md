# 08 — Privacy Controls

## Feature description

**MVP ships one control: Pause Sharing** — a global, obvious, instant kill-switch for location sharing. The full Zenly-style ghost mode (per-friend, blurred/frozen/city precision) is **v2**, designed here so the MVP schema doesn't paint us into a corner.

Principle: privacy is enforced **server-side** (RLS + write-path), never by the client hiding pixels.

## MVP: Pause Sharing

### User stories
- As a user, I toggle "Pause sharing" from settings (and a long-press shortcut on my own map avatar) and instantly become invisible to all friends.
- As a user, while paused I still see my friends (asymmetry is fine — Zenly's ghost mode worked this way).
- As a user, paused state is loudly visible to me (banner on map + dimmed self-avatar) so I never forget it's on.

### Mechanics (both ends of the pipe)
1. **Write side:** `locationWriter` checks paused state → stops upserting; background task reads the flag from storage (fresh JS context — see `04-location-tracking.md`).
2. **Read side:** `locations.is_paused = true` → RLS blocks friends' selects AND realtime delivery of that row (policy from `01-data-model.md`). Toggling on issues one final update setting `is_paused = true` (this update itself is not delivered to friends — verify).
3. Friends see the paused user's marker disappear; their friend-list row shows "location paused" (distinct from stale).

### Implementation steps
1. `is_paused` column + RLS clause (already in `01-data-model.md`).
2. `usePrivacyStore` + settings toggle + map long-press shortcut + paused banner/dimmed avatar.
3. Writer/background-task gating.
4. Friend-side UI state ("paused" vs "stale" vs "live").

### Verification criteria
- [ ] Toggle pause on device A → A's marker gone from device B in <5s; B shows "location paused" row state.
- [ ] While paused, direct SQL select as B returns no row for A; realtime delivers no events for A.
- [ ] Paused A still sees B moving (asymmetry works).
- [ ] Kill + relaunch app while paused → still paused, banner shows, no writes fire.
- [ ] Background task while paused writes nothing (check `locations.updated_at` frozen).
- [ ] Unpause → marker returns with fresh position in <10s.

## v2: Full ghost mode & precision controls (designed, not built)

### Model
```sql
create type location_precision as enum ('exact', 'blurred', 'city', 'frozen', 'hidden');

create table privacy_settings (
  user_id           uuid primary key references profiles(id),
  default_precision location_precision not null default 'exact',
  frozen_lat        double precision,   -- for 'frozen': the pinned fake position
  frozen_lng        double precision
);

create table friend_privacy_overrides (
  user_id   uuid references profiles(id),
  friend_id uuid references profiles(id),
  precision location_precision not null,
  primary key (user_id, friend_id)
);
```

### Precision semantics
| Mode | Friend sees |
|---|---|
| `exact` | true position (default) |
| `blurred` | position snapped to a ~1km grid + random stable jitter (not re-rolled per read — jitter derived from `hash(user_id, day)` so it doesn't wobble) |
| `city` | city centroid only, no freshness detail |
| `frozen` | last position at freeze time, marked subtly stale-normal (Zenly's sneaky classic) |
| `hidden` | no marker (≈ per-friend pause) |

### Enforcement
Friends read locations through a **view or RPC** (`friend_locations()`) that applies the viewer-specific precision transform in SQL — raw `locations` becomes self-only once this ships. This is why MVP clients should already fetch via one query-layer module: swapping table→RPC is then a one-file change.

### UX sketch
Ghost-mode sheet from settings/avatar long-press: mode picker with playful iconography (👻), per-friend overrides from the friend sheet ("what Alex sees: exact ▾"), and a "preview as friend" mode.

### v2 verification criteria
- [ ] Blur: B sees A ~1km off, stable across refreshes within a day; A's true coords never appear in any payload B can receive (inspect network/realtime).
- [ ] Frozen: A moves 5km; B still sees the frozen point with plausible freshness.
- [ ] Per-friend override beats default (exact-for-bestie + city-for-everyone works).
- [ ] Place-event notifications respect precision (no "arrived home" for a friend who sees you at city level) — cross-check `07-notifications.md`.

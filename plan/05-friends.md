# 05 — Friends System

## Feature description

Add friends by **username search** or **invite link/QR**; requests must be accepted before any location is shared (RLS-enforced). Friend list shows liveness at a glance. Includes the **bot friend simulator** that keeps the map alive for dev/demo. Circles are v2.

## User stories

- As a user, I search `@username` and send a friend request.
- As a user, I share an invite link (iMessage) or show a QR; my friend taps/scans and we're connected after I appear in their requests.
- As a user, I see incoming requests with accept/decline; nobody sees my location until I accept.
- As a user, my friend list shows each friend's avatar, status line, and freshness, sorted by recency.
- As a user, I can unfriend someone and instantly stop sharing both ways.
- (v2) As a user, I organize friends into circles and can share differently per circle.

## Flows

### Username search
`/add-friend` → debounced RPC `search_profiles(q)` (security definer; returns only username/display_name/avatar fields; excludes self, existing friends, pending) → tap **Add** → insert pending `friendships` row → recipient sees it in requests.

### Invite link / QR
1. Inviter taps Share → RPC creates `invites` row → link `https://zenly-app.dev/i/{code}` (+ QR render of same URL via `react-native-qrcode-svg`).
2. Recipient with app installed: link opens app via deep link (Expo Router `app/i/[code].tsx`) → confirmation screen ("😎 Alex wants to see you on the map") → RPC `redeem_invite(code)` → **instantly accepted** friendship (inviter consented by sharing; expired/invalid code → friendly error).
3. Recipient without app: static landing page (later); MVP assumes installed-app testing.
4. QR scan in-app (`expo-camera`) → same redemption path.

### Requests
Badge on add-friend icon. Accept → RPC flips status + `accepted_at`; decline → delete row. Both parties' friend lists and map subscriptions update via a `friendships` realtime subscription (add table to publication).

## Bot friend simulator (MVP-critical)

**Seed (`supabase/seed.sql`):** 5 bot profiles (`is_bot = true`, distinct avatars/usernames) + accepted friendships with the dev user + initial `locations` spread across your test city.

**Movement simulator (`scripts/simulate-bots.ts`)** — Node script, service-role key, run locally during dev/demo:
- Each bot gets a behavior loop: `at_home` (jitter ±10m) → `commuting` (walks a polyline at 20–40 km/h, heading set) → `at_place` (café coords, stationary) → repeat.
- Upserts `locations` every 5s per bot; sets plausible `speed/heading/battery` (battery drains slowly).
- Exercises the **entire real pipeline** — realtime fan-out, marker animation, freshness states — with zero mocking in the app.
- One bot intentionally goes stale (stops updating) to exercise faded-marker states.

## Circles (v2 — designed now)

- `circles(id, owner_id, name, emoji)` + `circle_members(circle_id, friend_id)`.
- Personal groupings (not shared entities). Uses: map filter chips ("Family"), per-circle privacy precision (`08-privacy.md`), per-circle notification rules.
- Not in MVP: adds a whole management UI for marginal demo value.

## Implementation steps

1. Migrations: `friendships` + RPCs (`search_profiles`, `send_request` via direct insert, `respond_to_request`), `invites` + `redeem_invite` (all from `01-data-model.md`).
2. `useFriendsStore`: friends, incoming/outgoing requests; realtime subscription on `friendships`; exposes `friendIds` consumed by the map's location subscription (`03-map.md`).
3. Add-friend screen: search UI + request states (add / requested / friends).
4. Requests UI (segment on add-friend screen) with accept/decline.
5. Invite: share-sheet link + QR display; deep-link route + redemption screen; QR scanner.
6. Friend list screen: rows with avatar, status line, freshness dot; tap → fly to friend on map (route back with param).
7. Unfriend (swipe action + confirm) → row delete → both sides' maps drop the marker (subscription refilter).
8. Seed + simulator script; `npm run bots` documented in README.

## Verification criteria

- [ ] A searches B's username, sends request; B sees it (badge + list) within 2s without refresh.
- [ ] Before acceptance: B's location invisible to A (SQL check as A + no marker). After accept: marker appears without app restart.
- [ ] Invite link on a second device: tap → app opens → confirm → friendship accepted → both see each other on map.
- [ ] Expired invite code → friendly error, no crash.
- [ ] Unfriend → both markers disappear both ways in <5s; re-request possible afterward.
- [ ] `npm run bots` → 5 bots move on the map with distinct behaviors; stale bot fades; battery values drift down.
- [ ] Search never returns strangers' phone numbers or non-public fields (inspect RPC response shape).

# 03 — Map Screen

## Feature description

The heart of the app. A full-screen custom-styled Mapbox map showing my avatar and all friends' live avatars. Tap a friend → camera flies to them + bottom sheet with their details. Swipe the sheet horizontally to jump between friends (signature Zenly interaction).

## User stories

- As a user, opening the app shows the map centered near me with my avatar breathing at my location.
- As a user, I see each friend as a chunky avatar bubble; stale locations look visibly faded.
- As a user, tapping a friend flies the camera to them and opens their sheet (name, place-ish status, freshness, battery, distance).
- As a user, I swipe left/right on the sheet to hop between friends, camera following.
- As a user, I tap a "locate me" button to snap back to my position.
- As a user, I pinch/rotate/pan freely and the map stays at 60fps.

## Architecture

```
MapScreen (app/(main)/index.tsx)
├── MapView (@rnmapbox/maps, custom style)
│   ├── Camera (imperative ref: flyTo, fitBounds)
│   ├── UserMarker        — my avatar, heading indicator, pulse animation
│   └── FriendMarker × N  — MarkerView with avatar bubble
├── MapTopBar    — avatar → settings, add-friend button
├── LocateMeFab
└── FriendSheet  — @gorhom/bottom-sheet + horizontal FlatList pager
```

### Realtime location pipeline (read side)

1. On map mount, fetch accepted friend ids (from `useFriendsStore`) + initial `select * from locations where user_id in (...)` (RLS lets these through).
2. Subscribe: one channel, `postgres_changes` on `locations` with `filter: user_id=in.(friendIds)`. RLS + `is_paused` gate what's delivered.
3. Events land in `useLocationsStore: Map<userId, FriendLocation>`; markers are subscribed per-friend (a moving friend re-renders only their own marker).
4. Marker positions animate between updates: Reanimated shared values, ~1.5s ease — friends *glide*, never teleport.
5. Resubscribe on friend-list change (new friend accepted → new filter) and on app foreground (channel may have dropped; also refetch snapshot to heal missed events).

**Scale note:** `postgres_changes` with `in.()` filters is fine at MVP friend counts. If update volume ever hurts, migration path is Realtime **Broadcast** private channels (one channel per user, friends authorized via RLS on `realtime.messages`) — write path publishes to channel instead of relying on table events. Documented, not built.

### Markers

- `MarkerView` (real RN views — animatable, NativeWind-stylable) not `PointAnnotation`.
- Avatar bubble: colored circle + emoji + white ring + soft shadow; name pill below at zoom ≥ 12.
- Freshness: <2 min full opacity; 2–30 min slightly faded + "5m" chip; >30 min heavily faded + "2h" chip.
- Moving state (`speed > 1.5 m/s`): subtle bob animation + heading rotation.
- My marker: accuracy halo + slow pulse.
- Clustering: **skipped for MVP** (friend counts are small; two overlapping friends at zoom <10 get a tiny offset spiral). Revisit if needed.

### Camera behavior

- Initial: fit bounds of me + friends (max zoom 14) — the "everyone at a glance" open.
- Tap friend / swipe pager: `flyTo(friend, zoom 15, 800ms)`.
- Locate-me: `flyTo(me, zoom 15)`.
- User pan cancels any follow behavior; no camera fighting.

### FriendSheet

- Snap points: closed / 38% / 75%.
- Horizontal pager of friend cards: avatar, display name, status line ("Moving • 32 km/h" / "Been here 2h" — durable "at Home" labels are v2 place detection; MVP status derives from speed + time-at-coords), distance from me, battery, freshness.
- Actions: **Chat** (→ `/chat/[id]`), **Directions** (opens Apple Maps via `Linking` with lat/lng — MVP "navigate to friend").
- Page change → camera flies to that friend (debounced 300ms so fast swipes don't spam).

## Implementation steps

1. **M0:** install `@rnmapbox/maps` via config plugin, Mapbox token in env, dev-client build; blank map renders.
2. Custom map style in Mapbox Studio (playful palette per `09-ui-design.md`: cream land, bold water, minimal POI noise); load via style URL.
3. MapScreen shell: MapView + Camera + LocateMeFab + top bar.
4. UserMarker driven by foreground location watcher (`04-location-tracking.md`), pulse animation.
5. `useLocationsStore` + initial fetch + realtime subscription + reconnect-on-foreground.
6. FriendMarker with animated position + freshness states; render from store.
7. Tap-to-fly + FriendSheet (static content first).
8. Sheet pager ↔ camera sync; distance/battery/freshness wired to live data.
9. Perf pass: verify no all-marker re-renders on single-friend updates (React DevTools), 60fps pan with 10 markers.

## Verification criteria

- [ ] Cold start → map + my avatar in <3s on device.
- [ ] Move a bot friend via SQL update → their avatar glides to the new position in <2s without touching the app.
- [ ] Tap friend → camera flies, sheet opens with correct data; swipe pager cycles all friends, camera follows.
- [ ] Friend with `updated_at` 3h old renders faded with "3h" chip.
- [ ] Background the app 5 min → foreground → markers heal to current positions (subscription reconnect + snapshot refetch).
- [ ] Directions button opens Apple Maps at the friend's coordinates.
- [ ] 10 bot friends updating every 5s: map pan stays smooth (no dropped-frame stutter by eye + perf monitor).

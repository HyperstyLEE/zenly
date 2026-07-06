# 04 — Location Tracking & Place Detection

## Feature description

The write side of the pipeline: capture my position with an **adaptive cadence**, push it to Supabase efficiently, and don't murder the battery. Place detection (home/work/frequent spots) is **v2** but its fuel — `location_history` — accumulates from MVP day one.

## User stories

- As a user, while I have the app open my friends see me move in near-real-time (~5–10s).
- As a user, when the app is backgrounded my friends still see a plausibly fresh location (minutes, not hours).
- As a user, the app doesn't noticeably drain my battery.
- (v2) As a user, the app learns my home and work automatically and shows friends "at Home" instead of raw coordinates.

## Adaptive cadence (locked decision)

| App state | Mechanism | Cadence | Accuracy |
|---|---|---|---|
| Foreground | `Location.watchPositionAsync` | `timeInterval: 5s`, `distanceInterval: 10m` | `High` |
| Foreground, stationary 2+ min | same watcher, throttled writes | write only if moved >25m OR 60s heartbeat | `Balanced` |
| Background | `startLocationUpdatesAsync` + TaskManager | `deferredUpdatesInterval: 60s`, `distanceInterval: 100m`, `pausesUpdatesAutomatically: true` | `Balanced` |
| Background, big moves | iOS significant-change fills gaps | OS-driven | coarse |

Write rule (both modes): upsert `locations` only if **moved >15m OR >45s since last write**. Include `speed`, `heading`, `battery` (via `expo-battery`).

## Permission strategy (two-stage — critical for grant rates)

1. **Onboarding:** request **While Using** only, after the value-prop screen (`02-auth.md`).
2. **Always upgrade:** prompted in-context later — after first friend accepted, show a card: "Want friends to see you even when zenly is closed?" → request Always. iOS may show its own provisional-Always dialog days later; handle both `.authorizedWhenInUse` and `.authorizedAlways` gracefully forever.
3. `Info.plist` strings (via app.json) must be honest and specific; also `UIBackgroundModes: [location]`. Required for App Store review.

## Architecture

```
src/features/location/
├── foregroundWatcher.ts   — watchPositionAsync lifecycle, tied to AppState + map screen mount
├── backgroundTask.ts      — TaskManager.defineTask (MUST be imported at app root, module scope)
├── locationWriter.ts      — shared throttle/dedupe + supabase upsert; single write path for both modes
└── useMyLocationStore.ts  — my latest fix for the map's UserMarker
```

Gotchas planned for:
- `defineTask` must run at module scope before the app registers — import in root `_layout.tsx`.
- Background task fires with a **fresh JS context**: no Zustand state; it re-reads the Supabase session from SecureStore. Writer must be context-independent.
- Ghost-mode/pause check: writer skips upserts when sharing is paused (`08-privacy.md`) — pause is enforced on write *and* read.
- Simulator: use Xcode simulated locations (Freeway Drive) for motion testing.

## Battery guardrails

- Never `BestForNavigation` outside foreground-moving.
- `pausesUpdatesAutomatically: true` (iOS stops GPS when stationary).
- Stationary detection downshifts accuracy in foreground.
- Manual QA budget: overnight background run should cost **<5%** battery (measure via iOS battery settings; it's a smoke test, not science).

## Place detection (v2 — designed now, built later)

**Why v2:** needs multi-day history; nothing to detect on day one.

Algorithm sketch (runs as scheduled Edge Function per user, nightly):
1. Pull last 14 days of `location_history`.
2. **Stay-point extraction:** cluster consecutive fixes within 150m spanning ≥20 min → visits `(centroid, start, end)`.
3. **DBSCAN over visit centroids** (eps 100m, minPts 3) → candidate places.
4. **Labeling heuristics:** most night hours (00–06) → `home`; most weekday 9–18 hours and ≠ home → `work`; others → `frequent` (confidence = visit share).
5. Upsert into `places`; friend sheet then shows "at Home since 19:04" when current fix is within a place radius; `place_events` (arrive/leave) feed notifications (`07-notifications.md`).
6. User override UI: rename/delete/correct any detected place.

## Implementation steps

1. `locationWriter.ts` with throttle rules + battery/speed/heading enrichment; unit-test the throttle logic (pure function: `(lastWrite, fix) → shouldWrite`).
2. Foreground watcher + AppState wiring; my avatar moves on the map (M2).
3. Verify RLS write path (user can only upsert own row) — covered by `01-data-model.md` tests.
4. History trigger throttle verified (≤1 row/min).
5. **M5:** background task + Always-upgrade prompt card + Info.plist/background-mode config; test task registration survives app kill.
6. Battery guardrails + stationary downshift.
7. (v2) place detection Edge Function + `places` migration + friend-sheet status integration.

## Verification criteria

- [ ] Walk outside with app open: friend's device (or Supabase table) shows updates every ~5–10s while moving; writes stop (heartbeat only) when stationary.
- [ ] Throttle unit tests pass: no write for <15m & <45s; write on either threshold.
- [ ] Background the app, drive/transit 15 min (or Freeway Drive sim): `locations.updated_at` stays within ~2–3 min of reality.
- [ ] Force-quit app: significant-change still relaunches the task on big moves (iOS behavior — verify at least once on device).
- [ ] Overnight background: <5% battery attributed to zenly.
- [ ] Pause sharing → zero writes reach Supabase until unpaused.
- [ ] (v2) Seeded synthetic 14-day history for a test user → detector labels home/work correctly on known fixture.

# 07 — Notifications (post-MVP)

> **Status: v2.** Nothing here blocks the MVP. The only MVP-era work is schema (`push_tokens` table ships in M0 migrations) and keeping this design honest. Reason: smart notifications need push infrastructure + server-side triggers + place detection — three subsystems that don't pay off until real friends use the app.

## Feature description

Push notifications that make the map feel alive without opening it: new friend requests, new messages, and — the smart layer — place/proximity alerts ("Maxime just got home", "Léa is nearby").

## User stories

- As a user, I get a push when someone sends me a friend request or a message.
- As a user, I get a push when a close friend arrives at home/work (place events).
- As a user, I get a push when a friend is unusually nearby (<1km) — rate-limited so it's delightful, not creepy.
- As a user, I control every category (and can mute per-friend) in settings.

## Architecture

```
event sources                    delivery
─────────────                    ────────
messages INSERT ─┐
friendships INSERT ─┤→ pg trigger → queue table (notification_jobs)
place_events (v2 detector) ─┤         │
proximity check (pg_cron, 5min) ─┘    ▼
                              Edge Function "dispatch-notifications"
                              (pg_cron every minute, batch)
                                 │  reads prefs + rate limits
                                 ▼
                              Expo Push API → APNs
```

- **Client:** `expo-notifications`; register token post-onboarding (with a soft-ask screen first), store in `push_tokens`. Notification tap deep-links (request → requests screen, message → conversation, place event → map flown to friend).
- **Queue not direct-send:** triggers only insert into `notification_jobs`; the dispatcher Edge Function batches to Expo's API, handles receipts, prunes dead tokens. Keeps triggers fast and delivery retryable.
- **Preferences:** `notification_prefs` (per-user category toggles + per-friend mutes), checked by dispatcher, editable in settings.
- **Anti-creep guardrails (product-critical):**
  - Proximity: max 1 alert per friend-pair per 24h; only mutual friends; respects ghost mode/pause; opt-in category.
  - Place events: only for friends the user marks "close friend" (or a circle, once circles exist).
  - Quiet hours default 23:00–08:00 (local device timezone stored on profile).
  - Ghost mode/paused users generate **zero** location-derived events (enforced at event-source level, not dispatcher).

## Implementation steps (when v2 starts)

1. Soft-ask screen + `expo-notifications` registration + token storage; APNs key in EAS credentials.
2. Transactional pushes first: message + friend-request triggers → jobs → dispatcher → device. (No smart layer yet — this alone is high value.)
3. Deep-link routing from notification taps.
4. `notification_prefs` + settings UI.
5. Smart layer: `place_events` from the place detector (`04-location-tracking.md`) → arrival/departure jobs.
6. Proximity job (pg_cron: cross-join friends' latest locations within 1km, apply guardrails).
7. Receipt handling + dead-token pruning.

## Verification criteria

- [ ] Message sent while recipient's app is killed → push arrives <10s; tap opens the right conversation.
- [ ] Friend request push → tap lands on requests screen.
- [ ] Muting a friend suppresses all their pushes; category toggle suppresses category.
- [ ] Bot arriving "home" (simulator) fires exactly one arrival push; leaving+returning within an hour doesn't re-fire (debounce).
- [ ] Proximity: second alert for same pair within 24h is suppressed (check jobs table).
- [ ] Quiet hours: job created at 02:00 delivers after 08:00 (or drops, per category policy).
- [ ] Paused/ghost user triggers zero place/proximity jobs while paused.

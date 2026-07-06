# 00 — Project Overview

## What we're building

**zenly** — a Zenly-inspired social location-sharing app. Open the app → see a colorful map → see your friends' live avatars → tap one to see where they are, how long they've been there, and chat with them.

- **Platform:** iOS-first (Expo dev build via `expo-dev-client` + EAS; Android deferred)
- **Repo:** https://github.com/HyperstyLEE/zenly.git

## Locked decisions

| Area | Decision | Why |
|---|---|---|
| Map | `@rnmapbox/maps` (Mapbox GL) | Custom map styling is essential to the Zenly feel. Requires dev builds — **Expo Go will never work**; we commit to `expo-dev-client` from day one. |
| Backend | Supabase (Postgres + Realtime + Auth + RLS) | One service for auth, data, realtime location fan-out, and row-level privacy. |
| Auth | Phone OTP (Supabase + Twilio Verify) | Zenly-authentic; enables contacts sync later. |
| Navigation | Expo Router (file-based) | Deep links (invite links) come nearly free. |
| State | Zustand | Small, no boilerplate; one store per domain. |
| Styling | NativeWind v4 + Reanimated 3 (+ Moti for micro-animations) | Tailwind ergonomics, best Expo momentum. Tamagui rejected (heavier setup). |
| Location | expo-location + expo-task-manager, **adaptive cadence** | Foreground ~5–10s continuous; background significant-change + distance-filtered pings. |
| Friend adds | Username search + invite deep link/QR | No contacts permission in MVP. Contacts sync = v2. |
| Demo data | Seeded bot friends + movement simulator | Map must never be empty. Bots exercise the real Realtime pipeline. |
| Design | Zenly-inspired **original** identity | Same energy (bold color, rounded, playful motion), our own palette. See `09-ui-design.md`. |

## MVP core loop vs. nice-to-have

### MVP (must ship)
1. **Auth + onboarding** — phone OTP → username/avatar → permission priming → map. (`02-auth.md`)
2. **Map** — Mapbox map, my avatar, friends' live avatars, tap → friend sheet, swipe between friends. (`03-map.md`)
3. **Location** — foreground live tracking, background adaptive updates, write to Supabase. (`04-location-tracking.md`)
4. **Friends** — username search, invite link/QR, requests, accept/decline, friend list with freshness. (`05-friends.md`)
5. **Chat** — 1:1 realtime messaging, unread badges. (`06-chat.md`)
6. **Bot friends** — seed + movement simulator (part of `05-friends.md`).

### Post-MVP (planned, not built in MVP)
- **Place detection** (home/work/frequent spots) — needs days of location history; fundamentally a v2 feature. Schema ships in MVP so history accumulates from day one. (`04-location-tracking.md`)
- **Smart notifications** (friend arrived home, friend nearby) — needs push infra + server triggers. (`07-notifications.md`)
- **Privacy: ghost mode / precision controls** — MVP ships a single global "pause sharing" toggle only; full ghost mode (blurred/frozen/city) is v2. (`08-privacy.md`)
- **Circles** (family / close friends / coworkers). (`05-friends.md`)
- **Contacts sync**, group chat, Android.

## Milestones (dependency order)

| # | Milestone | Contents | Exit criteria |
|---|---|---|---|
| M0 | Foundations | dev-client build, Mapbox token + map renders, NativeWind, Expo Router shell, Supabase project + CI types | App builds on simulator + device; blank map renders with custom style |
| M1 | Auth | phone OTP, profile creation, onboarding screens, session persistence | New user: phone → OTP → username → lands on map. Kill app → still logged in |
| M2 | My location | permission priming, foreground tracking, location upsert to Supabase, my avatar on map | My avatar follows me on the map; row updates visible in Supabase |
| M3 | Friends live | friendships tables + RLS, add-friend flows, Realtime subscription, friend avatars animate on map, friend sheet, bot seeder | Bot friends visibly move on my map in <2s after their row updates |
| M4 | Chat | conversations/messages + RLS, chat UI, realtime delivery, unread badges | Two accounts exchange messages live; badge counts correct |
| M5 | Polish + background | background location task, battery guardrails, animations pass, empty/error states | App backgrounded 30 min → friend still sees plausibly fresh location |

## Key risks (acknowledged up front)

1. **iOS background location** is the hardest subsystem: "Always" permission UX, task termination, App Store justification. Mitigation: MVP is fully demo-able with foreground-only; background lands in M5, isolated.
2. **Mapbox + Expo native builds** — every native dep change requires a rebuild. Mitigation: lock native deps at M0; everything after is JS-only.
3. **Realtime cost/scale** — MVP uses `postgres_changes`; the plan documents the migration path to Realtime Broadcast if update volume grows (`03-map.md`).
4. **SMS cost/deliverability** — Twilio Verify has per-SMS cost; test numbers configured in Supabase to avoid burning SMS in dev.

## Plan file index

- `01-data-model.md` — tables, RLS, relationships
- `02-auth.md` — auth flow, onboarding, profile creation
- `03-map.md` — map screen, markers, camera, friend sheet
- `04-location-tracking.md` — tracking, battery, place detection (v2)
- `05-friends.md` — friend system, requests, circles (v2), bots
- `06-chat.md` — messaging + realtime
- `07-notifications.md` — push + smart alerts (v2)
- `08-privacy.md` — pause sharing (MVP), ghost mode (v2)
- `09-ui-design.md` — palette, type, components, motion
- `10-screen-flow.md` — navigation tree + per-screen flows

# 09 — UI Design System

## Direction

**Zenly-inspired original** — same energy, our own identity. Bold saturated color, everything rounded, chunky type, motion on every interaction. Reads as a toy, works like a tool. Working name for the identity: **"Sherbet"**.

## Color palette

| Token | Hex | Use |
|---|---|---|
| `grape` (primary) | `#6C4CF1` | brand, primary buttons, my avatar default, active states |
| `lime` (accent) | `#C8F135` | CTAs on dark, "live" freshness dot, success |
| `sunny` | `#FFC93C` | highlights, streak-y/playful moments, warnings |
| `coral` | `#FF6B6B` | destructive, alerts, unread badges |
| `sky` | `#5AC8FA` | info, water tint reference |
| `ink` | `#1C1633` | text, dark surfaces |
| `cream` | `#FFF8F0` | app background, map land tint |
| `white` | `#FFFFFF` | cards, sheets, marker rings |

Avatar bubble palette (assignable at onboarding): grape, coral, sunny, sky, lime, plus `#F97BD4` pink and `#3DDC97` mint — all pass white-ring contrast on the map.

Semantic freshness: live = lime dot, recent (2–30m) = sunny, stale (>30m) = 40% opacity + gray chip, paused = ghost icon.

**Map style (Mapbox Studio):** cream land, `#BFE8FF` water, `#FFFFFF` roads with `#F0E9FF` casing, parks `#D7F5C9`, minimal labels (ink 60%), POI noise off. The map is a canvas for avatars, not a nav tool.

## Typography

- **Display / numbers:** `Space Grotesk` (700/500) — headings, distances, timers, onboarding hero copy.
- **Body / UI:** `Inter` (400/500/600) — everything else.
- Scale: hero 34/700 (Grotesk), title 24/700 (Grotesk), section 17/600 (Inter), body 15/400, caption 13/500, chip 11/600 uppercase +0.5 tracking.
- Loaded via `expo-font` + `@expo-google-fonts/*`, preloaded behind splash.

## Shape & depth

- Radius: buttons/inputs 16, cards 20, sheets 28 top, avatar bubbles full.
- Borders over shadows where possible; shadows soft and colored (`ink` at 8–12% opacity, y=4, blur=16).
- Buttons are chunky: 56px primary height, full-width in flows, pill-shaped.

## Core components (`src/components/ui/`)

| Component | Notes |
|---|---|
| `Button` | primary (grape bg/white), secondary (cream bg/ink), destructive (coral); scale-to-0.96 press animation |
| `AvatarBubble` | emoji + color circle + white ring; sizes 32/44/56/72; freshness ring variant; the single most reused component (map markers, lists, chat, sheets) |
| `Sheet` | @gorhom/bottom-sheet wrapper, 28px radius, grab handle |
| `Input` | 16px radius, focus ring in grape, inline error in coral |
| `Chip` | freshness/status chips ("5m", "Moving") |
| `Badge` | unread counts, coral |
| `Screen` | safe-area + cream bg + keyboard-avoiding wrapper |
| `EmptyState` | big emoji + one-liner + CTA; every list has one (empty map CTA = "add your first friend") |

NativeWind theme: tokens above wired into `tailwind.config.js` (colors, fontFamily, borderRadius) — no raw hex in components.

## Motion language (Reanimated 3 + Moti)

Rules: fast (150–350ms), springy (`damping 15, stiffness 180` default spring), never blocking. Every tap gives feedback (scale or haptic via `expo-haptics`).

| Moment | Spec |
|---|---|
| Marker position updates | 1.5s easeInOut glide between coords |
| My avatar idle | 2.4s breathing pulse (scale 1→1.06) + accuracy halo |
| Marker appear/disappear | pop-in spring from 0.5 scale / fade-shrink out |
| Friend sheet | spring snap, pager with `interpolate` scale on neighbors (0.92) |
| Camera flyTo | 800ms, Mapbox built-in easing |
| Button press | scale 0.96, 120ms + light haptic |
| OTP cells | fill bounce per digit; error shake (translateX spring) |
| Onboarding transitions | slide+fade 250ms; hero elements stagger in 60ms apart |
| New chat message | slide-up + fade 200ms |
| Tab switch | icon spring bounce + haptic selection |

## Copy voice

First-person, short, warm, no corporate speak. "Where's everyone?" not "Friend locations". Errors are humans: "That code didn't work — try again?" Emoji allowed, max one per line.

## Implementation steps

1. `tailwind.config.js` tokens + font loading + `Screen` wrapper (M0).
2. Build `Button`, `Input`, `AvatarBubble`, `Chip`, `Badge` first (auth flow consumes them immediately in M1).
3. Mapbox Studio style (M0, parallel-able).
4. `Sheet`, `EmptyState` by M3.
5. Motion pass as a dedicated M5 task: audit every interaction against the table above.

## Verification criteria

- [ ] Zero raw hex/fontFamily literals in screens (grep test) — everything via NativeWind tokens.
- [ ] All 8 avatar colors legible on the custom map style at zoom 11–16 (manual sweep).
- [ ] Dynamic Type: layout survives iOS text size at largest non-accessibility setting (no clipped labels).
- [ ] Every list/screen has a designed empty state (walk all routes with a fresh account).
- [ ] Motion audit table: each row demonstrably implemented (screen-record and check).
- [ ] Contrast: body text on cream ≥ 4.5:1; chip text ≥ 3:1 (spot-check with a contrast tool).

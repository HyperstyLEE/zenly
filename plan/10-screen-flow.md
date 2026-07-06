# 10 — Screen Flow & Navigation

## Route tree (Expo Router)

```
app/
├── _layout.tsx              # root: fonts, auth hydration, defineTask import, redirect logic
├── (auth)/
│   ├── _layout.tsx          # stack, no header, slide transitions
│   ├── welcome.tsx          # animated hero, "Get started"
│   ├── phone.tsx            # phone input
│   ├── otp.tsx              # 6-digit verify
│   ├── username.tsx         # username claim
│   ├── avatar.tsx           # emoji + color picker
│   └── permissions.tsx      # location value-prop → OS prompt
├── (main)/
│   ├── _layout.tsx          # custom floating tab bar (Map • Chats • Profile) + global chat subscription mount
│   ├── index.tsx            # MAP (home tab)
│   ├── chats.tsx            # conversations list
│   └── profile.tsx          # me: avatar, username, pause sharing, settings entry
├── chat/[id].tsx            # conversation (modal-style push, over tabs)
├── add-friend.tsx           # modal: search ⟷ requests segments + invite/QR
├── i/[code].tsx             # invite deep link redemption
└── settings.tsx             # sign out, delete account, (v2: privacy, notifications)
```

### Redirect logic (root layout)

```
status = useAuthStore()
loading      → splash (keep native splash visible)
signedOut    → (auth)/welcome
onboarding   → (auth)/<first incomplete step>   # derived from profile fields
ready        → (main)/index
```

Deep link `/i/[code]` while signedOut → stash code, run auth flow, redeem after onboarding completes.

## Flow diagram

```
                    ┌─────────────────────────────────────────────┐
                    │              ONBOARDING (once)              │
                    │ welcome → phone → otp → username → avatar   │
                    │                → permissions                │
                    └──────────────────────┬──────────────────────┘
                                           ▼
   ┌───────────────────────────── MAP (home) ─────────────────────────────┐
   │                                                                      │
   │  tap friend marker ──► FriendSheet ──swipe──► next friend (camera)   │
   │                            │                                         │
   │                            ├── Chat ──────────► chat/[id]            │
   │                            └── Directions ────► Apple Maps           │
   │                                                                      │
   │  top-bar [+] ─────► add-friend (modal)                               │
   │                       ├─ search @user → request                      │
   │                       ├─ requests → accept/decline                   │
   │                       └─ invite link / QR → share sheet / scanner    │
   │                                                                      │
   │  long-press my avatar ─► pause sharing toggle                        │
   │  locate-me FAB ─► camera to me                                       │
   └───────┬──────────────────────────────┬───────────────────────────────┘
           ▼ tab                          ▼ tab
        CHATS ── tap row ──► chat/[id] PROFILE ── settings ─► sign out /
           (unread badges)                 (pause toggle)     delete account
```

## Screen inventory (MVP = 14 screens)

| # | Screen | Route | Key elements | Milestone |
|---|---|---|---|---|
| 1 | Welcome | (auth)/welcome | animated hero, CTA | M1 |
| 2 | Phone | (auth)/phone | country picker, number input | M1 |
| 3 | OTP | (auth)/otp | 6 cells, resend cooldown | M1 |
| 4 | Username | (auth)/username | availability check | M1 |
| 5 | Avatar | (auth)/avatar | emoji + color, live preview | M1 |
| 6 | Permissions | (auth)/permissions | value prop → OS prompt | M1/M2 |
| 7 | Map | (main)/index | markers, sheet, FAB, top bar | M2–M3 |
| 8 | Friend sheet | (component) | pager, chat/directions | M3 |
| 9 | Add friend | add-friend | search/requests/invite/QR | M3 |
| 10 | Invite redeem | i/[code] | confirm + redeem | M3 |
| 11 | Chats list | (main)/chats | rows, badges | M4 |
| 12 | Chat | chat/[id] | messages, composer | M4 |
| 13 | Profile | (main)/profile | me card, pause toggle | M2/M5 |
| 14 | Settings | settings | sign out, delete stub | M1/M5 |

## Navigation details

- **Tab bar:** custom floating pill (cream card, grape active icon, springy icon bounce) — not default RN tabs; map tab is edge-to-edge with tab bar overlaying the map.
- **Modals:** add-friend and settings present as iOS sheets (`presentation: 'modal'`); chat pushes full-screen over tabs.
- **Deep links:** scheme `zenly://` + universal link domain for `/i/[code]` (EAS config); chat push notifications (v2) target `chat/[id]`.
- **State on navigation:** friend-list → map focus uses router params (`/?focusFriend=id`), map reads and consumes the param.

## Implementation steps

1. M0: route skeleton — all files above as placeholders, groups + redirect logic wired to a fake auth store.
2. M1: auth screens in order; swap fake store for real.
3. M2–M3: map, friend sheet, add-friend, invite route.
4. M4: chats + chat.
5. M5: profile/settings polish, custom tab bar animation pass, deep-link config verified in a production-like build.

## Verification criteria

- [ ] Every route reachable; no dead ends (every screen has back/close).
- [ ] Redirects: signed-out user deep-linking to `/chat/x` lands on welcome, then (after auth) doesn't crash.
- [ ] Invite link cold-start: app killed → tap link → auth (if needed) → redemption screen with correct inviter.
- [ ] Android back / iOS swipe-back never escapes onboarding into `(main)` before `onboarded=true`.
- [ ] Tab state preserved: map camera position survives Chats↔Map tab switches.
- [ ] `focusFriend` param: friend list tap → map flies to that friend, param consumed (re-render doesn't re-fly).

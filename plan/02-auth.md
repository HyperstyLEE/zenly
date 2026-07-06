# 02 — Auth & Onboarding

## Feature description

Phone-number OTP sign-in (Supabase Auth + Twilio Verify), followed by a playful onboarding that creates the profile and primes location permissions. Onboarding is where Zenly won hearts — every screen has personality (copy + motion specs in `09-ui-design.md`).

## User stories

- As a new user, I sign up with just my phone number and a 6-digit code — no password, ever.
- As a new user, I pick a username and an avatar (emoji + color) before I see the map.
- As a new user, I understand *why* the app wants my location before iOS asks me.
- As a returning user, I open the app and land directly on the map (persistent session).

## Flow

```
app launch
 └─ session? ──yes──► onboarded? ──yes──► /(main)/map
      │                   └──no──► resume onboarding at first incomplete step
      no
      ▼
 /welcome  (animated map hero, "your friends, live")
      ▼
 /phone    (country picker + number)          ─► supabase.auth.signInWithOtp({ phone })
      ▼
 /otp      (6 cells, auto-advance, resend 30s) ─► supabase.auth.verifyOtp(...)
      ▼                                            (trigger creates empty profiles row)
 /username (live availability check via RPC)
      ▼
 /avatar   (emoji picker + color swatches, live preview bubble)
      ▼
 /permissions (value-prop screen → expo-location foreground prompt)
      ▼                                            (profiles.onboarded = true)
 /(main)/map
```

Notes:
- **Foreground ("While Using") permission only** during onboarding. "Always" upgrade is prompted later, in-context (see `04-location-tracking.md`) — asking for Always cold kills grant rates.
- Permission denial is survivable: user proceeds to map centered on a default city, with a persistent "enable location" pill.
- Onboarding progress derives from data (`username` null? `onboarded` false?), so a killed app resumes at the right step.

## Twilio / OTP setup

1. Twilio account → Verify service; plug SID/token into Supabase Auth → Phone provider.
2. Configure **test phone numbers** in Supabase (e.g. `+15005550006` → code `123456`) so dev never sends real SMS.
3. Rate limits: Supabase defaults (1 SMS/60s per number) are fine; surface a friendly cooldown in the UI.

## Implementation steps

1. **Supabase client** — `src/lib/supabase.ts` with `expo-secure-store` session storage (encrypted, survives reinstall-flag correctly), `autoRefreshToken` wired to `AppState`.
2. **Auth store (Zustand)** — `useAuthStore`: `session`, `profile`, `status: 'loading'|'signedOut'|'onboarding'|'ready'`; hydrated on launch from `supabase.auth.getSession()` + profile fetch; subscribes to `onAuthStateChange`.
3. **Route guards** — Expo Router groups: `app/(auth)/…` and `app/(main)/…`; root layout redirects on `status` (see `10-screen-flow.md`).
4. **Screens** in order: welcome → phone (libphonenumber-lite formatting) → otp (auto-submit on 6th digit) → username (debounced RPC `check_username`, 300ms) → avatar → permissions.
5. **Profile completion** — single `updateProfile` mutation per step; set `onboarded = true` on the permissions screen exit.
6. **Sign out + delete account stub** — settings screen: sign out (clear store) and delete account (Edge Function calling `auth.admin.deleteUser`; App Store requires account deletion, stub it now).

## Verification criteria

- [ ] Fresh install → phone (test number) → OTP → username → avatar → permissions → map, no crashes, keyboard never covers inputs.
- [ ] Wrong OTP shows inline error and allows retry; resend respects cooldown.
- [ ] Username taken → inline error before submit; usernames case-insensitive unique.
- [ ] Kill app mid-onboarding (after OTP, before username) → relaunch resumes at username step.
- [ ] Kill app when fully onboarded → relaunch lands on map in <2s with no auth flash.
- [ ] Deny location permission → map screen still loads with enable-location pill; granting later starts tracking without app restart.
- [ ] Session refresh works after leaving app overnight (no silent sign-out).

# 06 — Chat

## Feature description

Lightweight 1:1 realtime messaging between friends — the "tap a friend → say hey" loop. Not a full messenger: text only in MVP (no media, no typing indicators, no read receipts beyond unread counts). Schema supports groups later; UI doesn't.

## User stories

- As a user, I open a chat from a friend's map sheet or from the chats list.
- As a user, messages I send appear instantly (optimistic) and deliver to my friend in <2s.
- As a user, I see unread badges per conversation and a total badge on the chats tab icon.
- As a user, I only ever chat with accepted friends; unfriending closes the ability to message.

## Architecture

- Tables/RPCs from `01-data-model.md`: `conversations`, `conversation_members`, `messages`, `get_or_create_dm(other)`.
- **Realtime:** single global subscription (mounted at `(main)` layout for signed-in user) on `postgres_changes: INSERT on messages` — RLS scopes it to my conversations. Events dispatch to `useChatStore`; whichever screen is open reacts. One channel, not one per conversation.
- **Unread counts:** `conversation_members.last_read_at` vs message timestamps; RPC `get_conversations_overview()` returns conversations + last message + unread count in one query. Opening a chat (and receiving messages while it's focused) bumps `last_read_at`.
- **Optimistic send:** append `pending` message locally → insert → reconcile on realtime echo (client-generated `client_id` column... simpler: match on sender+content+created_at window; choose client-generated UUID column `client_id text` on messages for exact reconciliation).
- **Pagination:** load latest 50, infinite scroll upward by `created_at` cursor.
- **UI:** custom FlatList (inverted) + composer — *not* react-native-gifted-chat (styling fights NativeWind; our needs are small). Bubbles, day separators, avatar on friend's first message of a run.

## Entry points

1. Friend sheet **Chat** button → `get_or_create_dm` → `/chat/[conversationId]`.
2. Chats list screen (`/chats`): conversation rows (avatar, name, last message preview, time, unread badge).
3. (v2) push notification tap → deep link to conversation (`07-notifications.md`).

## Implementation steps

1. Migration 5 (chat tables + RPCs + realtime publication) — from `01-data-model.md`.
2. `useChatStore`: conversations overview, per-conversation message caches, unread totals; global INSERT subscription + foreground refetch-to-heal.
3. Chats list screen with overview RPC.
4. Chat screen: inverted list, day separators, pagination.
5. Composer + optimistic send + `client_id` reconciliation + failure retry (tap-to-resend on error state).
6. `last_read_at` updates (on open, on focus, on incoming-while-focused) + badges (row, tab icon).
7. Wire friend-sheet Chat button.
8. Bot flavor (optional, cheap): simulator replies to any message sent to a bot with a canned line after 2s — makes chat demo-able solo.

## Verification criteria

- [ ] A sends to B (two devices/simulators): B's open chat shows it in <2s; B's chats list preview + badge update if chat closed.
- [ ] Optimistic message renders instantly; reconciles to a single bubble on echo (no duplicates — verify via `client_id`).
- [ ] Airplane-mode send → error state on bubble → tap retries successfully after reconnect.
- [ ] Unread math: 3 messages while away → badge "3"; open chat → badge clears everywhere; total tab badge sums correctly.
- [ ] Scroll up through 100+ seeded messages: pagination loads smoothly, no jumps.
- [ ] Non-friend cannot open or create a DM (RPC rejects); unfriended pair's send fails gracefully.
- [ ] Keyboard: composer stays above keyboard; list stays scrolled to bottom on send.

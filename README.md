# Mafia Online — Complete Source Starter v0.2

This is an editable Android Studio source project, **not an APK**.

## Included
- Kotlin Android app, minSdk 24 (Android 7.0).
- Arabic, English and French Android string resources (device locale selection).
- Dark/emerald visual identity and generated launcher icon assets.
- Guest name entry, create room, join by six-character code.
- Lobby player roster, ready action, host start action.
- Socket.IO connection with automatic reconnect attempts.
- Initial match screen receiving private role, phase and selected game events.
- Starter discussion/voting controls and server acknowledgement handling.

## Required setup
1. Open this folder in Android Studio (JDK 17 recommended).
2. Install Android SDK Platform 35 and let Gradle sync.
3. Deploy the backend separately with HTTPS/WSS.
4. In `SocketHub.kt`, replace `https://YOUR_BACKEND_HOST` with the real backend URL.
5. Build/run from Android Studio after sync.

## Backend protocol note
The Android lobby requests `room:state:request`. The included `backend/src/server.ts` already contains this handler. If you use a separate backend checkout, add:
```ts
socket.on("room:state:request", (_payload, ack) => {
  const room = roomFor(socket.id);
  if (!room) return ack?.({ ok: false, error: "Not in a room" });
  const state = publicRoom(room);
  socket.emit("room:state", state);
  ack?.({ ok: true });
});
```
Also send `game:role` to a reconnecting player only after implementing secure session identity; do not expose roles through public room state.

## Important incomplete production work
This source is a substantial starter, but it is not a finished production game. The current backend v0.2 still needs persistent account authentication, PostgreSQL/Redis, reconnect identity, turn deadlines and robust disconnect handling, rate limits, moderation/reporting, spectator isolation, and secure deployment configuration.
The Android client still needs complete player-target selection for night actions and voting, working text chat composer, avatar customization editor, full account flow, voice provider integration (LiveKit/WebRTC tokens and room management), notification setup, settings screen, and end-to-end tests. Role-specific actions need server-provided permitted targets and UI validation. The backend also does not yet implement every role listed in the original design.
Do not treat the current voice publish-check event as real voice chat. It is only a permission gate.

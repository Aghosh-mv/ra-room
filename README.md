# researchackathon room

One public room for the researchackathon. A name and a phone number, nothing else. Starts empty.

- Static page (this repo) served by GitHub Pages. No backend, no accounts, no email.
- Entering takes a name and a phone number, typed once. The device remembers both, so it is one
  entry per phone, not per visit. There is no passkey, no password and no verification code.
- Only the last 4 digits of the number go into the room: a message carries the name and those four
  digits, never the whole number. The full number stays in this browser's local storage.
- The identity is a hash of the number, so the same number is the same person on any device.
- The host's two numbers (+91 00000 00000 and +91 00000 00000) are the only ones that show a
  verified tick. Everyone else is unverified, which is the normal state here: no other badge exists
  in the room.
- Messages go through a public MQTT broker over WebSockets (`broker.hivemq.com`), one retained
  message per chat message, so history reloads for anyone who opens the link. The broker moved from
  `broker.emqx.io` because emqx stopped retaining messages, which left the room empty on reload.
- The host can delete a message with the moderator passphrase (Alt+Shift+M).
- People who joined the passkey version of this room are not locked out: the page greets them with
  the name from that passkey, asks for a number once, and treats their older messages as theirs.
  Their old signing key is discarded.
- Room id `ra-room-2k9m4x`, topic namespace `raroom2/2k9m4x`. Nothing is shared with the older
  `ra-chat` room, which now points here.

Nothing here is private: anyone with the link can read and post.

# researchackathon room

One public room for the researchackathon. Passkey sign-in, signed messages. Starts empty.

- Static page (this repo) served by GitHub Pages. No backend, no accounts, no email.
- Entering needs a passkey: one tap, then the phone's fingerprint or face. The display name is the
  name typed at registration.
- Messages go through a public MQTT broker over WebSockets (`broker.emqx.io`), one retained
  message per chat message, so history reloads for anyone who opens the link.
- Every message is signed with an ECDSA P-256 key made at registration and kept non-extractable in
  IndexedDB. The public key and display name are published to a retained topic keyed by credential
  id. A message shows a green tick only when its signature verifies against that published key;
  anything else renders as a red "unverified" pill.
- The host can delete a message with the moderator passphrase (Alt+Shift+M).
- Room id `ra-room-2k9m4x`, topic namespace `raroom2/2k9m4x`. Nothing is shared with the older
  `ra-chat` room, which now points here.

Clearing site data or moving to a new phone loses the signing key, so that person has to register
again and comes back as a new identity. Message the host before switching.

Nothing here is private: anyone with the link can read and post.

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
- One credential can carry a **Host** label next to its tick. Tapping your own name opens the
  host code sheet; the code is checked against a hash on the device and never sent anywhere. A
  match writes one retained host record to `raroom2/2k9m4x/h`, signed by that credential, and the
  page then shows "You are the host on this device". The label only ever comes from a credential
  id that matches the host record, never from a display name or typed text. If a host record
  already exists, a second claim shows "This room already has a host" and needs an explicit
  "Yes, replace host" step; nothing is overwritten silently.
- At registration each person sees a private code once (8 characters). It is derived on the
  device from their credential with a secret kept in local storage, shown once, and never
  published to the room. Nobody else can read it, and someone else's code gives them nothing.
- No phone numbers are collected or stored anywhere.
- Room id `ra-room-2k9m4x`, topic namespace `raroom2/2k9m4x`. Nothing is shared with the older
  `ra-chat` room, which now points here.

Clearing site data or moving to a new phone loses the signing key, so that person has to register
again and comes back as a new identity. Message the host before switching.

Nothing here is private: anyone with the link can read and post.

# researchackathon room

One public room for the researchackathon. Starts empty.

- Static page on GitHub Pages, no backend. Messages go through a public MQTT broker over
  WebSockets, `broker.hivemq.com`, one retained message per chat message, so history reloads for
  anyone who opens the link. That broker is best effort: no uptime guarantee.
- Identity is a name and a phone number, typed once and kept in this browser's local storage. Only
  the last four digits are published with a message.
- The identity is a hash of the number, so the same number is the same person on another device.
- Two numbers are the host's. The page holds a SHA-256 id of each and compares the hash of what the
  visitor types, so no number appears in the files. Only those two show the tick; everyone else is
  unverified, which is the normal state.
- A message is queued in local storage first, shows `sending` until the broker acknowledges it and
  `not sent` while it is still waiting, and goes out by itself when the socket comes back. A reload
  does not drop the queue.
- The host can delete a message with the moderator passphrase (Alt+Shift+M).
- Room id `ra-room-2k9m4x`, topic namespace `raroom2/2k9m4x`.

Nothing here is private: anyone with the link can read and post.

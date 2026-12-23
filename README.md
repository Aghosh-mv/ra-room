# researchackathon room

One public room for the researchackathon. A static page on GitHub Pages: no server to run, no
account to create, nothing to sign up for.

Open the link, type a name, and you are in. Everyone who opens the link later sees the whole
room, back to the first message.

## How it stays up

Messages go over three independent public MQTT brokers at the same time: `broker.hivemq.com`,
`broker.emqx.io` and `public.cloud.shiftr.io`. Every message is published to all three and every
browser listens on all three, so one broker going down, or one of them being blocked on a
particular network, does not take the room down. The dot in the header is green when all three
are connected and amber when only some are; hover it for the count.

History is not stored on a server of ours. Each message is published as a *retained* MQTT
message, so a broker hands the room to whoever opens the link next, from whichever broker
answers first. Every browser also keeps its own copy in local storage and, on join, asks the
people already in the room for anything it is missing. A late visitor therefore gets the history
from the broker, or from someone who is online, or from their own device if they have been in
before.

## What a hundred people do to it

- Sending: one message is three publishes of about 150 bytes, one per broker. A hundred people
  talking at once is a few hundred bytes a second per broker. The public brokers carry far more
  than that.
- Joining: a new visitor receives the retained history from one broker only, once. At 2,000
  messages that is roughly 300 KB on the way in, and then only live traffic.
- Presence: each browser refreshes a retained "I am here" message every 45 seconds and clears it
  when the tab closes, so the count in the header is about the number of open tabs.
- The page draws the last 150 messages and offers "show earlier" above that, so a room with
  thousands of messages still scrolls on a phone.

None of this is a guarantee. These are free public brokers with no uptime promise. If all three
are unreachable, the header says "offline, retrying", the room keeps working from the copy on
your device, and messages you send wait in a queue in the browser until a relay comes back.

## Identity and moderation

- A display name, kept on the device. No account, no email, no phone number.
- The host unlocks moderator tools with the room passphrase: the Moderator button in the name
  panel, or Alt+Shift+M. That adds a delete button to every message and a hide button that
  removes every message from one person. Deletes and hides go out as retained tombstones, so
  they hold for anyone who loads the room later.
- The tick beside a name means that device was unlocked as the host. It is a self-declaration,
  not proof of identity: anyone who edits the page could show one. The passphrase hash in the
  file keeps the delete buttons away from casual use, not from someone determined.
- Nothing here is private. Anyone with the link can read and post, and the brokers keep the last
  copy of every message.

## The virtual room

A Jitsi call lives inside the room: the **Call** button in the header, or the "N in the call"
chip that appears beside the relay dot. One permanent room name, open for the whole event: no
schedule, no host, nobody has to let anyone in. Come and go as you like; the chat keeps its
place behind the panel, and on a phone the panel is full screen.

- The call runs on a public Jitsi instance, not on a server of ours. `VR.domains` at the top of
  `index.html` lists the instances tried in order, `meet.systemli.org` first. Everyone has to be
  on the same instance, because the instance is what carries the media; "try another" in the
  panel switches. `meet.jit.si` is deliberately absent: it needs an account to open a room and
  limits embedded calls.
- The microphone and camera are asked for only when someone presses join. "Join muted" asks for
  neither, and a refused permission leaves a note in the panel instead of a dead screen. Screen
  sharing is Jitsi's own button in the call toolbar.
- Presence: everyone in the call publishes a retained `v/<cid>` message every 20 seconds, so the
  header can say "2 in the call" to people who are only reading the chat. Entries older than 150
  seconds are ignored, and a closed tab clears its own.
- Discord: `VR.discord` in `index.html`. Empty means the button is not built at all; paste the
  invite URL there to show it beside the call controls.

## If it has to be bulletproof

This build needs no account and no service to sign up for, and it is what ships. The smallest
thing that would make it durable rather than best-effort is a small relay (about 40 lines) on
Cloudflare Workers with a Durable Object for the log: free tier, no card, but it needs one
Cloudflare login. The same relay on a tiny VPS is roughly Rs 350-450 a month. Neither is needed
for the event as planned.

## Files

- `index.html`: the room, one file, no build step.
- `mqtt.min.js`: MQTT.js, vendored.
- Topic namespace `raroom3/2k9m4x`:
  - `h/<id>` a message, retained, so it survives as history
  - `x/<id>` a delete, retained
  - `b/<cid>` a person hidden by the host, retained
  - `p/<cid>` presence, retained, refreshed every 45 seconds
  - `s/req`, `s/ack`, `s/rep/<cid>` the history hand-off between browsers
  - `v/<cid>` who is in the virtual room, retained, refreshed every 20 seconds

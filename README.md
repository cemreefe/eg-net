# eg-net

A serverless, end-to-end encrypted mesh chat for phones.
The mesh that lives where your people are. One HTML file.
Android Chrome + iOS Safari. No accounts, no backend, no app store —
identity, encryption, routing, offline delivery and even "web pages" all
live inside the app on your phones.

## What it does

| Capability | How |
|---|---|
| Identity | P-256 keypair per device, stored locally, `#fingerprint` shown |
| Mesh identity | the inviter names the mesh (rides in the invite); renames flood the mesh — your name and the mesh name are **actions on the mesh**, newest rename wins |
| Connect | send one tap-to-join link per friend (`https://…/#j=PN2…`) — the app auto-joins from it; raw blobs still accepted |
| Mesh | join once → direct channels to everyone, negotiated *through* the mesh |
| Group chat | sealed per-recipient copies (pairwise E2E), sender-signed, flooded |
| Relay | frames for unreachable peers hop through awake friends (TTL 3, dedupe) |
| Presence | heartbeat RTT per direct channel; `via X` for second-hand knowledge |
| Offline delivery | outbox: sealed copies held by awake peers, 7-day TTL, handed over on return, ack-purged |
| Files | direct channels only, chunked, fanned out to everyone connected |
| Sites | sandboxed iframe pages fed by a whitelisted data bridge (`metrics`) — the app is the browser |

## The security model, honestly

- **E2E per recipient**: ECDH P-256 → HKDF → AES-GCM. A relaying friend
  carries your ciphertext and cannot read it (verified).
- **Sender signatures** (ECDSA P-256) over every envelope; keys are
  **TOFU-pinned** on first contact. Key changes are flagged, not trusted.
- **Relays see routing headers only**: `from`, `to`, message id, size.
  That's a metadata leak by design — dedupe needs it. No sealed sender (cut).
- **NOT included, deliberately**: Double Ratchet/forward secrecy, key
  transparency, vouch chains, post-quantum. This is messenger-grade
  transport crypto, not Signal's full protocol.
- **Sites are jailed**: `sandbox="allow-scripts"`, no same-origin, no
  network; they can only request whitelisted topics (`metrics`) via
  postMessage. Verified: storage and parent access blocked.
- First-contact trust is TOFU. For real assurance, **compare
  fingerprints in person or by voice** before sharing anything sensitive.

## Delivery model, honestly

There is no server, so nothing exists when every phone is asleep.

| Situation | What happens |
|---|---|
| Both online, path exists | instant (direct or via a bridging friend) |
| Both online, no path | queued; relay/outbox delivers when topology permits |
| Recipient's app closed | outbox: awake peers hold sealed copies → median hours, TTL 7 days |
| Recipient never returns | copies expire silently |

Two cellular peers behind CGNAT still need a bridging friend or Wi-Fi.
That's NAT physics; the People panel shows you who bridges whom.

## Naming

**The inviter names themselves and the mesh** at the very first invite
(home screen inputs). Joiners adopt the mesh name automatically, and
anyone can rename later from the People tab — renames flood as sealed
hello envelopes with a monotonic timestamp, so the newest name wins
without a vote.

## Reply links need the inviting tab open

When a friend taps your invite, their reply is a link (`#r=`). Tapping that
link opens a courier tab which hands the answer to the tab where you created
the invite via BroadcastChannel. **Keep that tab open** — if it's gone, the
courier says so honestly and you'll need a fresh invite. On success the
courier tab shows a "connected" card pointing you back to your mesh.

## Known Chromium quirk (worked around, verified)

Reconnecting to a peer who **reloaded their page** — when you have a live
channel plus a dead prior connection to them — can wedge at DTLS with ICE
connected (nominated-pair race; reproducible, cross-process, over LAN too).
**Workaround built in and tested:** on rejoin, the *returning* member
creates the invite ("Create invite" on their home screen) and the
in-session member uses **"⇄ accept their invite"** in the People tab.
That role-flip reliably dodges the wedge. If a first-time invite ever
stalls >15 s: cancel, regenerate, retry once.

## Install on phones

Host the single file anywhere static and free (GitHub Pages, Cloudflare
Pages). Then **Add to Home Screen** — required on iOS, where Safari
evicts storage of non-installed sites after 7 days of disuse (installed
PWAs are exempt; your identity and outbox survive).

Self-host test rig: `python3 -m http.server 8080`, open in 2+ windows
(with STUN off for same-LAN tests).

## Test results (Playwright, 4 simulated phones)

| Test | Result |
|---|---|
| T1 manual join A↔B | ✅ |
| T2 C joins via B; A↔C auto-meshed through B | ✅ |
| T3 group message, sealed copies to all | ✅ |
| T4 reply from meshed newcomer | ✅ |
| T5 file fan-out 256 KB × 2 | ✅ |
| T6 sandboxed analytics page, live metrics | ✅ |
| T7 presence with RTT | ✅ |
| T8 D joins → leaves → is messaged → rejoins (flipped) → receives queued msg → holders' outbox purges to 0 | ✅ |

Crypto primitives verified separately: shared-key derivation, relay
decrypt-fails, tamper rejection, signature forgery rejection.

## Deliberately not built

Chat history persistence (session log only, outbox holds undelivered),
file delivery to absent peers, vouch chains, sealed sender, TURN fallback,
multi-device identities (one identity = one device), site publishing UI.

## Debug handle

`window.__pn()` in the console: your id, mesh, channels, outbox, counters.

Wire/storage compat note: the invite prefix stays `PN2:` and IndexedDB stays
`peernet2` — visible branding is eg-net, but existing identities survive.
`
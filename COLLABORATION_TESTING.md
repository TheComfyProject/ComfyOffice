# Collaboration Testing

Verified in headless Chromium during the v3.4 build (page errors 0 in all four apps):

- Notes: 34/34 checks. Five-replica simultaneous editing (same-block conflict, concurrent inserts, delete vs edit, title conflict) with duplicate and shuffled delivery converged completely, tombstones included. Two-page flow: connect, live edits both ways, ack queue drain, disconnect, offline edits on both sides, reload with queue/room restoration, backoff reconnect, merged result identical.
- Grids: 39 checks. Same-cell concurrency, duplicates, shuffling, tombstones, offline queue persistence and resend, ack cleanup, formula sync and recalculation, replay/malformed rejection, reload restoration, presence editing/selection display, five-peer simulation convergence.
- Slides: 52 checks. Concurrent slide add/delete/reorder, same-element move, layer order, reversed plus duplicate delivery converging byte-identical, atomic rejection of invalid transactions, offline edit, reload, reconnect sync, mock WebSocket relay with backoff reconnect, wrong-password rejection, replay drop, large chunk sync.
- PDF: 37+9 checks. Concurrent offline annotations converging, live edits, delete tombstones, duplicate/out-of-order/stale-op handling, document-hash mismatch hold and override, disconnect/reconnect queue resend and ack drain, invite link, diagnostics, WebSocket signaling, TURN URL validation, reload queue restoration.

Not verified: real two-device WebRTC. The build sandbox collects zero ICE candidates (even loopback), so transport was simulated between browser contexts while signaling codes, AES-GCM, CRDT, queue, ack, presence, and reconnect logic ran as production code. Real devices, real TURN, and a real WebSocket relay still need confirmation before claiming end-to-end internet collaboration.

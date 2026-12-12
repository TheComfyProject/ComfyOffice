# Collaboration Protocol

## Signaling
Default: manual exchange of offer/answer codes (copy/paste). Optional: a user-supplied WebSocket relay that forwards join/offer/answer/signal JSON within a room; the relay never receives document operations (those travel over the encrypted DataChannel). Invite links carry only the room ID in the URL hash: no document content, password, key, or TURN credential.

## Wire format
Messages are AES-GCM encrypted envelopes (PBKDF2-derived key from the room password) containing: type (hello, ops, ack, presence, sync-request), sender site ID, room ID, envelope nonce/ID, timestamp, and payload. Large payloads are chunked. Operations include op ID, site ID, per-site sequence, Lamport clock, vector clock, causal deps, and the app-specific change. Acks carry the receiver vector clock so senders can drain their offline queue.

## Convergence
Registers resolve by (Lamport clock, site ID, op ID). Tombstones prevent deleted items from being resurrected by delayed operations. Causal parents that have not arrived yet are buffered. Anti-entropy on reconnect exchanges vector clocks and missing operations; unacked queued operations are resent.

## Presence
Throttled (about 150-250 ms), sequenced, expiring, and never queued or persisted.

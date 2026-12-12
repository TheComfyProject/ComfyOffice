# Collaboration Security

- Transport: WebRTC DataChannel (DTLS) plus application-level AES-GCM encryption with a PBKDF2-derived key from the room password. Both sides must use the same password.
- Invite links contain only the room ID. Passwords, keys, and TURN credentials are never stored and never placed in links.
- Incoming operations, presence, chunks, and signaling codes are strictly validated (types, lengths, ID formats, size/depth caps, prototype-pollution keys rejected) and sanitized before rendering.
- Replay protection: envelope nonce/ID, timestamp window (about 10 minutes), and persistent op-ID deduplication. Clock skew beyond the window causes rejection.
- Rate limiting per peer for messages, operations, and presence; malformed traffic is dropped and counted in diagnostics; repeated decryption failure disconnects.
- Signaling (manual codes or optional WebSocket relay) never carries document content. Optional STUN/TURN/WebSocket are off by default and only connect after explicit user enablement.
- Limitations: anyone with the room code and password can join; there is no account identity or per-user permission system. Weak passwords can be brute-forced offline if an attacker captures codes. Without TURN, some NAT/firewall combinations cannot connect.

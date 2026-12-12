# Collaboration Deployment

No deployment is required for the default mode: open the same app on both devices, create a room, exchange the offer/answer codes manually, and edit. This works on a LAN and, with optional STUN enabled, across many internet connections.

Optional WebSocket signaling: supply your own relay URL (wss required; ws only for localhost). The relay only forwards room join and SDP/ICE signaling JSON; it must not store documents. Each app dialog documents the exact message shapes it expects.

Optional TURN: supply your own TURN URL/username/credential for networks where direct connections fail. Credentials are kept in memory only.

Opening from file:// : manual code exchange works where the browser allows WebRTC in that context; a secure context (https or localhost) is required for WebCrypto. For reliable use, serve the files over https or localhost.

Local editing never requires any of this. With collaboration off, the apps work fully offline.

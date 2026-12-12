# Collaboration Architecture

ComfyOffice v3.4 adds optional peer-to-peer collaboration to Notes, Grids, Slides, and PDF. Each app remains a single offline HTML file; the collaboration engine is embedded in each file (no shared runtime file, no account, no cloud document storage, no AI).

Modules (embedded per app): CollaborationManager, PeerConnectionManager, SignalingManager, CRDTEngine, OperationManager, PresenceManager, ConflictResolver, LocalPersistenceManager, SessionManager, RecoveryManager, CollaborationSecurityManager, CollaborationDiagnostics.

Transport is WebRTC DataChannels. Signaling is replaceable: manual copy/paste codes by default, optional user-supplied WebSocket relay, optional STUN/TURN (all off by default). When collaboration is off, no signaling, WebRTC, or background network connection is made (the existing update check is separate).

CRDT model per app: Notes block registers with tombstones and deterministic ordering; Grids cell registers; Slides atomic transaction batches with fractional positions and register LWW; PDF annotation/bookmark/form registers (the PDF binary itself is never synced; document SHA-256 is compared and mismatches hold operations until manual override).

Every operation carries a unique op ID, site ID, Lamport clock, vector clock, causal dependencies, nonce, and timestamp. Duplicates are dropped, out-of-order operations converge deterministically, and unacknowledged operations persist in IndexedDB until acked.

Presence (participants, colors, cursor/selection/active cell/slide/page) is throttled, ephemeral, and never persisted into the document.

Known limits: Notes and PDF connect 1-to-1; Grids supports a mesh; Slides supports multiple peers via relay/manual codes. Real two-device WebRTC was not verified in the build sandbox (no ICE candidates); see COLLABORATION_TESTING.md.

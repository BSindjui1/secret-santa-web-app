# Security and privacy

The application is intended for a private, small-group exchange. The security model separates participant and organizer capabilities and keeps private database operations on the server.

| Boundary | Documented control |
|---|---|
| Participant | Individual name and private PIN; access scoped to own exchange journey |
| Organizer | Separate passphrase and TOTP; readiness and draw operations |
| Server | Session expiry, authorization, event/realm and origin checks, rate limiting |
| Database | Restricted routines and grants, RLS, relational constraints; no direct browser table access |

The organizer is not intended to see participant wishlists, individual pairings or purchase selections. Participants see their own assigned recipient after the draw. The frozen handoff records a ten-minute participant inactivity timeout and a compact consent-based shipping-address form; the selected fictional capture shows an empty address field. The frontend may disable repeated submissions, but server checks and database transactions are the authoritative protections.

Threats considered include unauthorized role access, cross-event access, repeated authentication attempts, duplicate draw requests and partial assignment writes. These controls reduce risk; they do not constitute a guarantee of security or an independent penetration test.

Publication must exclude credentials, real names, private invitation URLs, production configuration, operational recovery details and sensitive repository history. All visual evidence must be fictional or otherwise explicitly cleared. Exact runtime grants, secret management, licensing and source history remain subject to separate repository review.

Evidence: approved Phase 4 architecture and workflow diagrams, H009 security readiness and final handoff. No new security tests were performed.

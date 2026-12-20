# Architecture and data model

![Architecture](assets/architecture.png)

The browser communicates over HTTPS with a Next.js application hosted on the Vercel target. React renders the interface; TypeScript server logic handles authentication, authorization and business operations. The server accesses Supabase PostgreSQL through restricted runtime capabilities. This is a logical boundary diagram, not a production network inventory.

![Workflow](assets/workflow.png)

The public welcome is a separate entry page; event invitations lead directly to participant sign-in. Participants use a name and private PIN; organizers use a separate passphrase and TOTP mechanism. The organizer prepares the event, reviews readiness and exclusions, confirms the draw and sees its completion status. Participants submit wishlists, return through the invitation and see only their own assigned recipient and shopping flow.

![Logical data model](assets/data-model.png)

Six business entities organize the model: Event, Participant, Wishlist, Gift, Assignment and Gift selection. Event membership scopes assignments; giver and recipient uniqueness and no-self-assignment constrain the pairing. Gift selection relates the assignment to a gift belonging to the assigned recipient. This is a conceptual model; authentication, session and throttling storage are omitted, and exact migration DDL is not reproduced.

![Transactional draw](assets/transactional-draw.png)

The documented draw locks the event, rechecks state and readiness, inserts the complete assignment set and marks the event drawn in one transaction. A concurrent request waits, then rechecks the committed state rather than generating a second draw. Failure rolls back the writes. Constraints protect invariants even if application logic is incorrect. Five migrations were exercised from an empty database in earlier validation; exact public migration contents require source review.

Evidence: E019 design, H002 database foundation, H005 draw, H008 integrated testing, H009 security and final handoff, as summarized in the approved Phase 4 review. No new source inspection or runtime testing was performed for this draft.

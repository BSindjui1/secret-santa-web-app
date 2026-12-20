# Secret Santa — Private Gift Exchange

![Product showcase: fictional December 14 demonstration](docs/assets/product-hero.png)

*Approved historical product presentation, created from authentic fictional captures. The original review-stage artwork is preserved.*

A full-stack, mobile-first gift exchange designed for a small private group. Participants return through an invitation to create wishlists, discover their assigned recipient privately, and track gift purchases. The organizer prepares the event and runs the draw without viewing private gift choices or pairings.

**Evidence date:** December 20, 2026. Frozen release candidate; documentation-only portfolio. Application source, runnable setup, Git history and live event access are not included. No production usage or public repository is claimed. The approved hero depicts the December 14 fictional walkthrough. The gallery below uses indexed fictional local captures from December 14–20. A separate accepted hosted phone rehearsal is recorded in the validation handoff; local screenshots do not establish hosted build identity.

[Read the illustrated case study (PDF)](case-study.pdf) · [Architecture and data model](docs/architecture.md) · [Figure gallery](docs/figures.md)

## What it does

- Personalized invitation and individual name/PIN sign-in.
- Guided wishlists with up to ten gift ideas, including optional shopping links and consent-based delivery-address sharing.
- Organizer readiness review and transactional draw.
- Private recipient reveal, estimated gift costs and shopping checklist.
- Responsive Storybook Christmas interface.

## Application gallery

| Selected desktop home (F24) | Selected mobile home (F25) |
|---|---|
| ![Desktop home](docs/assets/figures/F24.png) | ![Mobile home](docs/assets/figures/F25.png) |

Owner-selected local layout, December 19. See [the figure gallery](docs/figures.md) for the invitation, wishlist, draw, reveal and shopping flow with capture-stage labels. The public welcome is separate from the event invitation, which leads directly to sign-in.

## Architecture

![Logical architecture](docs/assets/architecture.png)

Next.js, React and TypeScript provide the interface and server-side application logic; Vercel is the hosting target and Supabase provides PostgreSQL. Private database operations are mediated by the server, using restricted capabilities rather than exposing database credentials to browsers.

## Engineering decisions

**Integrity belongs in the database.** Unique giver and recipient constraints, same-event relationships and a no-self-assignment rule protect the draw. An event lock and transaction coordinate concurrent requests; failure rolls back the assignment set and event status together.

**Privacy is a product requirement.** Separate participant and organizer authentication, server authorization, session expiration (including the final ten-minute participant inactivity policy) and rate limiting support role boundaries. The organizer sees readiness and draw status, not individual pairings or purchase choices.

**Release validation is distinct from earlier integration testing.** Historical fictional tests recorded 48 database assertions, 31 service cases and 12 HTTPS browser cases. The frozen 46-file candidate separately passed build, type checking, focused lint and browser checks. The earlier suite was not claimed to have been rerun in full on that candidate.

## Technical notes

- [Architecture and data model](docs/architecture.md)
- [Security and privacy](docs/security.md)
- [Testing and release validation](docs/testing.md)

## Development approach

Brandon Sindjui directed requirements, design choices, reviews and approval gates. ChatGPT supported planning and documentation; Codex assisted implementation and verification. Independent Muse and Gemini reviews informed portfolio positioning and visual design. This was AI-assisted development, not a claim of unaided authorship.

## Lessons and next steps

Frontend feedback is useful but cannot replace server authorization or database invariants. Future work could include independently verified accessibility, automated release checks and a sanitized demonstration environment; none is claimed as completed. A runnable source export and setup instructions are separate decisions. See [asset attribution and rights](RIGHTS.md). No blanket open-source license or downstream reuse permission is granted.

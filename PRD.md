# Product requirements — v1.2 documented baseline

## Problem and goal
Repeated manual swipes consume attention and effort. Provide configurable, user-controlled gesture execution without requiring integrations with each target app.

## Target users
Mobile QA testers, users with repetitive navigation needs, and prospective logistics operations teams using compatible Android interfaces.

## Functional requirements
| Requirement | Acceptance criteria |
|---|---|
| App profiles | Save independent settings for explicitly allowed launchable apps |
| Session cap | 1–1,000 completed gestures or Unlimited; default 20 |
| Interval | 0.5–5 seconds, 0.1-second increments; default 2 |
| Duration | 120–650 ms, 10 ms increments; default 300 |
| Curve | 0–15%, 1 percentage-point increments; default 0 |
| Direction | 8 directions; default right |
| Controls | Dashboard and optional movable widget; notification Stop when enabled |
| Execution safeguards | Pause for unlisted apps, lock screen, keyboard, blocked path or widget interaction; resume when eligible |
| Persistence | Retain profiles and preferences on upgrade |

## Non-goals
No background swiping into hidden apps, business decisions, bypassing target-app limits, or multi-step RPA in this baseline.

## Success criteria
See PRODUCT_METRICS.md. Targets are proposed, not measured. Release readiness requires completion of outstanding live tests.

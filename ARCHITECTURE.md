# Architecture

Conceptual architecture based on developer-provided v1.2 specifications, not recovered source.

```mermaid
flowchart TD
 A[Dashboard and profile editor] --> B[Session controller]
 W[Floating widget] --> B
 N[Notification Stop] --> B
 P[Saved per-app profiles] --> B
 B --> C[Eligibility checks]
 C --> D[Android Accessibility gesture dispatch]
 D --> E[Completion count]
 E --> B
```

Reported stack: Kotlin, Android XML and Accessibility API. v1.2 minimum API 26, target API 34, compile API 35. The uploaded v1.2 APK archive contains DEX files and AndroidX Compose dependency metadata; exact implementation and build configuration are not verified.

Execution is limited to an allowed visible focused target. v1.2 waits approximately 850 ms for newly focused windows to stabilize. The counter tracks Android-reported completed gestures, not business outcomes.

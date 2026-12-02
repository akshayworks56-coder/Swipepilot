# Testing and release readiness

| Test | Expected result | Status |
|---|---|---|
| Upgrade 1.1 to 1.2 on Android 15 | Profiles, widget preference and Accessibility access retained | Developer-reported pass |
| Caps 1, 20, 200, 1,000 | Stop at configured count | Developer-reported compiled checks pass |
| Unlimited | No SwipePilot cap at tested thresholds | Developer-reported compiled checks pass |
| Repeated widget taps at 0.5s and 2s, cap 200 | Pause safely, resume, respect cap | Live verification pending |
| Hidden widget | Eligible focused app continues | Live verification pending |
| Notification Stop | Session terminates | Live verification pending |
| Switch to unlisted app / lock / keyboard | No gestures until eligible | Proposed regression test |
| Logistics pilot | Navigation compatible; no unintended actions | Not tested |

The uploaded APK manifest confirms version 1.2 (code 3). Static DEX inspection confirms floating widget visibility controls are present. No emulator execution or independent signature validation was performed. The developer reported an emulator display failure during v1.2 live testing.

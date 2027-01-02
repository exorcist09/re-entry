# Signals, check-ins and interruption design

## We cannot observe thoughts

Inactivity may mean reading a paper book, watching a video, resting, attending a meeting, making tea or daydreaming. Activity can coexist with fantasy. Task switches may indicate normal work. Signals are only opportunities for a check-in within the user's permitted context.

| Signal | What is actually observable | False positives/negatives | Decision |
|---|---|---|---|
| Manual hotkey | user requested assistance | may forget to use it | P0 |
| Scheduled session timer | elapsed wall-clock time after user start | interruptions during deep work; misses earlier drift | P0 opt-in |
| User-set deadline / break end | user explicitly requested return time | task changed | P0 confirm context |
| Window focus category | app transition, not mental state | research and work naturally span apps | P2 local, opt-in |
| OS idle duration | last keyboard/mouse input | reading/meetings and active daydreaming | P2, only active session |
| Media status | playback active | music can support work | P2 only if user chooses |
| Phone/wearable motion | movement | exercise, chores, commuting, disability | avoid automatic inference |
| Camera, mic, keystrokes, screen content | highly sensitive signals | no validated thought label | exclude passive capture |

## Proposed scheduler policy

- Disabled by default; enable within a chosen session and specify cadence, quiet hours and modality. No all-day schedule unless explicitly selected.
- State machine: OFF -> SESSION_ENABLED -> CHECK_IN_PENDING -> COOLDOWN -> SESSION_ENABLED. PAUSED and INTENTIONAL_BREAK override all. END clears pending timers.
- For a scheduled cue, verify session still active; if device asleep or presentation mode active, skip rather than catch up in a burst.
- A dismissed prompt does not indicate drift or a failed outcome. Default no repeat. If user explicitly enabled one follow-up, respect a maximum one per event and a cooldown. After repeated non-response, pause and allow manual reset.
- Provide "why am I seeing this?" with the real source: "You set a 20-minute check-in." Never say that the app detected a daydream.
- Accessibility: visual-only and audio-only alternatives, haptic if device supports it; no startling audio, no flashing.
- Preserve OS Do Not Disturb and user quiet hours. Never override safety or accessibility controls.

## Candidate policy experiment

Compare fixed scheduled cues with manually chosen context moments and no cues. Assess interruptions during actual work, usefulness, burden, dismissal patterns, and voluntary continued use. The user should choose another mode at any point. Avoid adaptive models initially; if users want adaptation, transparent on-device rules based on their explicit preferences may suffice. An optional later model should be benchmarked against simple rules and never predict clinical status.

## Edge cases / tests

Laptop sleep and restart; time zones and daylight saving; multiple timers; expired session; screen sharing; do not disturb; keyboard-only flow; disconnection; high CPU during a build; notification permission revoked; laptop not nearby; phone locked; repeated ignores; user on intentional break; calendar not connected. System must fail quiet and respect manual pause. All timer test fixtures should use synthetic events, not extracted user behavior.

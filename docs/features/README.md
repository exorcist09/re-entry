# Product concepts and feature decision matrix

Priorities are provisional. P0 means a prototype-worthy core, P1 a next experiment, P2 research-only, and Reject a current boundary.

| ID / priority | Feature and value | Risk / test |
|---|---|---|
| F01 P0 | Global return shortcut / tray action; avoid opening an entire app. | Test access in one or two actions, keyboard-only and mouse. |
| F02 P0 | Manual goal + next action + checkpoint; restore after late awareness. | User-written context may be stale. Show last saved time and edit/clear. |
| F03 P0 | Return card with resume, rest, change task, and snooze choices. | No shame copy. Acknowledge any choice. |
| F04 P0 | Small-action option, not a full-plan dialog. | Action can be too large or inappropriate; user chooses/edit. |
| F05 P0 | Optional session check-in, controllable cadence. | Fatigue; enforce quiet hours, cap repeats, dismiss. |
| F06 P0 | Pause-all and emergency stop for prompts. | Must work even when task UI fails. Persist across restart. |
| F07 P0 | Intentional break mode. | No forced productivity. Silent while break active unless explicitly requested. |
| F08 P1 | One-tap optional "helped / didn't / skip" reflection. | Pressure to log; no streaks or mandating participation. |
| F09 P1 | Optional brief grounding card. | Community counterexamples; allow skip and never rely on it alone. |
| F10 P1 | Recurrence support: one consented follow-up and smaller action. | Avoid alarm storms. Stop on no response. |
| F11 P1 | If/then template builder. | Keep editable, no generic clinical promises. |
| F12 P1 | Context-based reminder preferences (user-selected time, active work session). | Personalization can overfit; explain why. |
| F13 P1 | Local task link to file/app when explicitly saved. | Avoid browser data harvesting or secrets in excerpts. Confirm before opening. |
| F14 P1 | Private context tags (music, transition, other, none) without narrative logging. | Sensitive inference. Optional; delete tags. |
| F15 P2 | Phone quick action or wearable haptic. | More accessible away from desk, but permissions, battery and privacy costs. |
| F16 P2 | Optional local voice check-in. | May feel intrusive or trigger imagination; opt-in, obvious mute, no listening unless activated. |
| F17 P2 | Local LLM offers one very small step from user-provided task. | Wrong suggestions, costs, overdependence. Deterministic fallback; no open-ended therapy. |
| F18 P2 | Local music pause prompt integrated with media controls. | Not all music is a trigger; only active session and permission. Never block. |
| F19 P2 | Daily anchor mode for frequent drift, no per-episode logging. | Need co-design with affected users; avoid assuming severity. |
| F20 P2 | Optional reflection of chosen goals over days, aggregated on device. | Tracking fatigue and misinterpretation; no "hours saved" if unobserved. |
| F21 Reject | Thought detection using microphone/camera, facial inference or covert monitoring. | No reliable ground truth; privacy risk. |
| F22 Reject | Mandatory reminders, escalating alarms or forced app locks. | Coercive and may worsen distress or disrupt real work. |
| F23 Reject | Clinical scores inferred from device usage; claiming to cure MD. | Invalid classification, medical risk. |

## MVP options to compare

**A. Manual Return Companion:** checkpoint + hotkey + return card. Lowest sensing risk, useful when person recognizes drift. Fails when awareness is absent.

**B. Session Companion:** A + opt-in scheduled cue + pause/break controls. Tests whether awareness opportunities advance the core goal. Fails when user is away from the computer or habituates.

**C. Re-entry Anchor:** tiny action and an optional single follow-up, accessible without task setup; aimed at recurrent drift / low capacity. Test whether it's useful rather than paternalistic.

Recommended: prototype A and a configurable B/C overlay, not three separate apps. Validate manual return before investing in sensors, LLM or mobile. Keep the core usable if no account or internet exists.

## Competitive alternatives to evaluate before building

Paper bookmark / sticky note; phone alarm; existing pomodoro timer; OS focus modes; task manager; mindfulness practice; supportive real-world environment; professional care. Do not recreate each tool. Test if restoring a person's own intended next action improves on a simple timer alone.

## Feature acceptance checklist

Every candidate must answer: who needs it, when would they choose it, what concrete behavior it enables, what could go wrong, how it is disabled, whether it works offline, what data it needs, and what would justify removing it. No feature graduates from prototype on engagement metrics alone.

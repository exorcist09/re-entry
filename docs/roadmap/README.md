# Roadmap and open decisions

## Product discovery milestones

1. **Research synthesis (current):** maintain evidence/source register, include contrasting lived experiences and unresolved questions. No fixed diagnosis or feature set.
2. **Co-design:** adult volunteers with different contexts; prototype a checkpoint card, a no-setup tiny action, and optional check-in timing. Validate whether the app solves the actual recovery problem.
3. **Manual prototype:** local desktop UI with shortcut, return card, optional saved task and pause/rest controls. No AI, no accounts, no continuous tracking. Add synthetic state tests and an obvious delete button.
4. **Session experiments:** opt-in timer, quiet hours and deliberate break. Compare manual-only with timer, evaluate annoyance and user choice.
5. **Frequent drift experiment:** tiny action first, optional single follow-up, no log by default. Co-design with affected users; stop when burden exceeds value.
6. **Reach experiment:** phone widget or wearable cue if desktop cannot reach users when needed, with consent and minimal data. Decide based on evidence rather than device trend.
7. **Optional local AI/voice:** prove value over deterministic flows before implementing. Validate latency on low-resource devices, local inference, voice comfort, and safety. No background listening.
8. **Pilot readiness:** accessibility, privacy, reliable fail-quiet behavior, documentation and feedback path reviewed. No clinical claims.

## Decisions to make, not assume

| Question | Evidence we need |
|---|---|
| Is the primary job noticing or restarting? | Interviews for each pattern; manual vs cue prototype |
| Does task bookmarking solve late-return friction? | Task restore test vs paper note |
| Do prompts help when attention wanders during active tasks? | User feedback; no device-based label |
| How do people with repeated drift prefer to be approached? | Test tiny action, optional follow-up, and no cue |
| Is voice soothing or disruptive? | Consent-based voice prototype vs silent control |
| Should users schedule imagination time? | User-stated preference; no universal recommendation |
| Do logs help or create shame? | Optional feedback and nonlogging tests |
| Which platform matters first? | Desktop vs away-from-device examples |
| What conditions make an app unsuitable? | Explicit opt-out reasons and clinical/privacy consultation |
| Does a local LLM add meaningful capability? | Compare one-step suggestions against templates, offline and privacy tests |

## Recommended first build

One system tray icon; manual task bookmark; Return overlay; tiny action/no-task mode; rest, change, dismiss and pause. Do not build a tracking dashboard, severity score, mobile sync, automatic daydream detection or conversational persona yet. Add an optional bounded cue as an experiment. A successful session can end with the user returning, taking a chosen break, or changing the task. They remain in control.

## Decision log

- Initial README's desktop task checkpoint idea is exploratory, not a permanent constraint.
- All research-driven features are hypotheses until validated; direct RCT evidence for a program does not validate this app.
- Public repository contains research synthesis and product decisions only; private interview data and personal stories stay off GitHub.
- Start with the smallest tool that helps users choose what happens next, and revise if research finds a different need.

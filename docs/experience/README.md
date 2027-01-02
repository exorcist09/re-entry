# Experience design and user flows

The product should feel like a quick return button, not a productivity scorecard. No claims that the product knows what is happening in someone's mind.

## Flow 1 — intentional setup (optional)

1. Open tray or shortcut.
2. Enter a task in one short field: "Read chapter 4." Next action: "Open page 12." Optionally attach a user-picked URL or file.
3. Select no reminders or a preferred interval for this session. Show that cues are optional.
4. Start; app gets out of the way. Save only what the user wrote.

## Flow 2 — self-noticed drift

- Single global shortcut opens a compact panel with "Ready to return?"
- Show last confirmed task and next action. Buttons: Resume, Smaller step, Change task, Rest, Close.
- Resume can expose a user-selected file/link if requested. It does not imply productivity or mental status.
- Optionally ask "Was this helpful?" later, one tap and skip. No form required.

## Flow 3 — late or repeated return

A cue says: "Still doing what you wanted to?" Options: Yes (quietly dismiss), Return, I'm taking a break, Snooze, Turn off.
After Return, show the bookmark and one micro-action. Optional grounding can be skipped. If the user says that the action is too hard, offer a smaller action or rest. If they explicitly choose a follow-up, prompt once after the interval. If ignored, stop.

## Flow 4 — frequent drift / little capacity

Entry without a prior task is important. A person taps "Back to now" and chooses a tiny real-world action or simply a rest. One optional sensory anchor, not an entire questionnaire. No episode duration logging, no pressure to remain focused for a full pomodoro. Suggested action examples: open a document, place a cup on the desk, sit in a comfortable position, choose a next activity. Never require movement, breathing patterns or physical sensations that are uncomfortable. The person can exit immediately.

## Flow 5 — deliberate imagination or leisure

"I want a break." Offer duration only if they request a reminder. During the break, do not send unsolicited prompts. At the chosen end, "Your break timer ended. Want to return or extend?" Extending is valid. No guilt or forced cutoff.

## Copy rules

Good: "Want to return to your next step?" "You can pick a smaller one." "Not ready? Close this." "You set this reminder." "Rest is an option."

Avoid: "You've lost 45 minutes." "You are daydreaming again." "You failed your focus streak." "Your mind is unhealthy." "We detected an episode." Also avoid role-play, overly intimate language, and unsupported treatment language.

## Accessibility and interface

- Small overlay, clear labels, visible keyboard focus, screen-reader support, large enough targets, high contrast and adjustable text. No animations required; honor reduced motion.
- Voice is optional; users may prefer silence in shared spaces. A neutral tone, speed/volume adjustment, captions and a mute control are essential.
- No dependency on sound, sight, smell, or physical mobility. Offer equivalent choices and a skip.
- No mandatory account; offline use and graceful recovery on app restart.
- All onboarding settings reversible; pause visible from tray. Display what is stored and provide delete/export.
- Provide discreet notifications without exposing mental-health terms or task titles on lock screen; user controls detail.

## Prototype usability tasks

1. Start a session with no timer, close UI, use shortcut, return within a few seconds.
2. Recover a task after a simulated one-hour interruption; edit stale checkpoint.
3. Decline three check-ins and verify silence after dismissal.
4. Choose a deliberate break; make sure notifications don't violate it.
5. Use panel with no task saved; choose a tiny action or rest.
6. Resume after sleep or crash; verify no backlog of notifications.
7. Use keyboard only and with screen reader; test large-text mode.
8. Delete all local records and disable every optional signal. Document failure states, not just happy paths.

Open question: whether an unobtrusive widget, tray panel, or call-like voice option best addresses the moments when users want support. Validate with prototypes, not brand assumptions.

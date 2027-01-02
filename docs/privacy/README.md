# Privacy, safety and architecture

Re-entry may handle highly personal wellbeing-related context. Privacy must be a product feature, not a footnote.

## Default architecture (proposed, not built)

Desktop tray companion or lightweight local web UI with a local process for shortcuts/notifications. Deterministic state machine and scheduler. Small local datastore (SQLite or equivalent) for preferences, a user-created checkpoint and optional feedback. No backend or account needed for first prototype. Use OS APIs only with explicit permission; no keystroke content, screenshots, mic recording, browsing history, or active window title collection by default.

| Data | Default | Reason / controls |
|---|---|---|
| Current task and next step | store local only if saved | user can edit/delete and disable persistence |
| Chosen cue preferences | local | adjustable, pause all |
| Return events / durations | no record unless opted in | approximate voluntary record; never inferred |
| Context tags | off | free-text discouraged; optional delete |
| Audio | off, never continuously recorded | optional activated voice later, local STT/TTS; no retention by default |
| Telemetry | off | no third-party tracking pixels, marketing SDKs or session replay |
| AI prompts | off | explicit local model setting; never automatically upload task context |
| Research interviews | outside repo | consent, access controls, retention limits and aggregated public conclusions |

## Privacy threat model

Shared computer or lock-screen notification leaks; local DB read by another account; secrets from arbitrary file paths; clipboard or screenshot oversharing; accidental cloud speech or LLM endpoint; log files retaining transcripts; external telemetry; malicious or untrusted text in task content; unintended sharing during sync.

Mitigations: neutral notification text; OS-user storage and access controls; encryption where appropriate (don't claim encryption-at-rest until verified); explicit resource picker rather than scraping; sanitize logs; clear deletion/export; no remote defaults, no automatic cloud fallback; restrict local service binding to loopback. Test with network disconnected after model downloads, with non-sensitive test inputs. A private network service still needs authentication and encryption if exposed to another device.

## Optional local AI future

The core paths must remain deterministic. If AI is useful for shortening a user-entered task into one small action, run a user-configured local model with clearly shown endpoint and explicit opt-in. Treat context as untrusted, limit response schema, reject unexpected actions, let user edit/skip; offline fallback is original checkpoint. Model cannot infer daydreaming, provide diagnosis or therapy, or contact another person. If using voice, both STT and TTS must be local too; a local LLM alone does not make voice private. Test supported languages and resource usage before adding to a low-end device.

## Safety requirements

No clinical diagnosis or symptom prediction, no treatment or cure marketing. Do not use deception, coercion, painful prompts, punishment, forced blocking, surveillance, automatic family notifications, or roleplay intended to prolong immersive fantasy. Users should never be made to feel that missed prompts indicate failure. Respect physical safety: no prompting during driving or other safety-critical activities. Avoid collecting such context automatically; provide user-configurable suppression.

For persistent distress or interference with basic needs, offer access to professional support information and encourage users to contact a qualified professional if they wish. The app does not provide emergency response, does not continuously monitor people, and must not promise to detect crisis. Before recruiting people with significant impairment or making health-related claims, obtain qualified clinical and ethics input. Use only consented adult participants in early usability testing; no private data in public GitHub.

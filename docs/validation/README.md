# Validation plan: measure helpful returns, not surveillance

## Phase 0: discovery interviews

Recruit adults with a range of experiences (brief drift, lengthy episodes, repeated return difficulty, concurrent activity, intentional daydreaming, frequent near-continuous drift); don't treat them as diagnostic groups. Ask consent, allow skip/withdraw, no fantasy details or medical histories needed. No unsolicited outreach. Talk to qualified practitioners and lived-experience advisers before designing health-related interventions.

Interview prompts:
- Tell me about a recent moment when you wanted to return to something but found it difficult.
- What was the task, and how did you notice? Did you want an interruption at that moment?
- What happens after you notice? Do you know what to do next?
- Have reminders helped, been ignored, or become annoying? What modality and timing feel safe?
- When does imagination help you and when would you prefer no interruption?
- What would make an app too intrusive? How little information can we collect?
- Would a one-step return be useful without any tracking? What alternatives do you already use?

Synthesize themes and counterexamples with consent. Keep raw notes private. Do not publish names, health history, or verbatim stories.

## Phase 1: compare paper prototypes

Use fictional scenarios and the [UX flows](../experience/README.md). Compare:
- A: manual bookmark + shortcut.
- B: same plus optional check-in.
- C: tiny next action without setup, optional one follow-up.

Run accessibility/usability tests with intentionally interrupted neutral tasks. Ask permission before every simulated interruption. Measure whether someone can find the return card, understand options, disable the cue, and identify next action. Do not deliberately induce distress or daydreaming; do not claim this simulation measures MD.

## Phase 2: opt-in pilot

After design review, invite consenting participants to try their preferred version in normal daily life; participation and feedback optional. Compare their own chosen baseline (paper note or ordinary timer), not a pretend verified clinical control group. A short local-only diary could be used if they choose it. No hidden instrumentation. Offer a stop/pause at any time. If feedback indicates worsened distress or burden, stop that experiment and review it.

| Metric | Definition | Caveat |
|---|---|---|
| Helpful return proportion | voluntary "helpful" responses / answered return feedback | selection bias; report response rate |
| Time to chosen next action | from self-reported awareness (or manual return event) to self-confirmed start | excludes unobserved onset; not measured by keyboard idle |
| Return friction | actions/screens/time required to reach saved next step in usability test | only UI outcome |
| Sustained return | optional check after user-chosen interval; did they still want to be on that task? | do not infer or force tracking |
| Cue burden | voluntary annoyance score, dismissals and opt-outs | no response is unknown |
| Autonomy | did user feel in control, could dismiss and change goal? | collect qualitative counterexamples |
| Continued utility | would use again voluntarily despite easy removal | no dark patterns or retention target over wellbeing |

## Example go/no-go criteria (hypotheses to refine)

Usability: 90% of test sessions can open the card and disable reminders independently; typical manual path takes under ten seconds. Pilot: positive helpfulness feedback from varied scenarios with low reported burden and no unresolved severe safety/privacy issues. A small pilot doesn't demonstrate clinical efficacy. If manual returns are helpful but cues are annoying, ship manual mode first. If recurring drift isn't addressed, test smaller actions instead of more alerts. If mobile absence dominates, validate a phone quick action before investing in predictive sensing.

## Evaluation stages

Unit-test timer logic, data deletion, no network dependency and consent state; test OS notification behavior and restart. Human review of wording for shame/medical claims, accessibility audit, and privacy review. Report uncertainty and adverse experiences. For future treatment claims or formal clinical outcomes, work with qualified researchers, ethics review, validated measures, and appropriately designed research. Do not use product engagement as clinical benefit.

# Seat operating contract

A **seat** owns a measurable result. It is not a personality, and it is not a chat window.

Use this contract whenever work should outlive a single conversation: a new routine, a new skill, a new specialist, a project, a handoff, or a claim that a job is done.

The architecture stays the same everywhere:

**source → owner → artifact → evidence → next owner**

If any field is missing, the work is still a chat, not a system.

## The six-part seat contract

Every seat must make these six things explicit.

1. **Job** — one mission, plus the work this seat will refuse.
2. **Connections** — only the tools and accounts that job needs.
3. **Computer** — a persistent machine that remains available from one run to the next.
4. **Routines** — clock or event triggers, each with a defined output.
5. **Skills** — recorded methods for work that will be done more than once.
6. **Handoffs** — who receives the result, what artifact they get, which fields are required, and how to escalate when something is missing.

## Definition of done

A seat may report completion only when it points to an artifact **and** to evidence that the artifact meets the requested outcome. A written summary with no proof is not done.

The done packet must include:

- the artifact (a path or object)
- the acceptance evidence
- confirmation that the next owner was notified

## Scaling rule

Create a specialist only when the work needs different tools, memory, permissions, or a different way of judging quality. Otherwise, keep the method as a skill inside the existing seat.

Reuse seats first. Add a seat because a boundary exists, not because a task exists.

A practical roster cap is five specialists plus the manager. A person should approve before a new bot is added. A short-lived specialist is fine when the role will not come back.

### Build order

Start with one worker, then one routine, then one handoff, then one manager.

1. Pick one repeated source of work.
2. Watch a manual run, record the skill, define the artifact, and name the evidence.
3. Only then put it on a schedule.
4. Add a manager after the worker is stable. The manager routes, inspects, and escalates. It does not silently redo the specialist's work.

### When not to scale yet

Do not add seats or schedules if:

- The finish line still depends on a person's interpretation.
- The bot cannot recover from a missing login or an unavailable tool.
- Two agents can change the same artifact without coordination.
- The only proof is the bot saying it finished.
- A risky action can happen without an approval boundary.

## MAP, TEACH, and PROVE

Use this three-step path before a job becomes a routine.

- **MAP** — Choose work that recurs at least weekly. Write down the source, the current owner, the finish line, the artifact, the evidence, and the risky action.
- **TEACH** — Perform it once on the bot's computer. Record the skill. Note logins, waits, and what to do when a step fails.
- **PROVE** — Replay it twice. There should be no duplicate artifacts, the same finish line, and a safe stop when something required is missing. Only then schedule it.

Launch gate: an expected artifact, independent evidence, no duplicate work, and a safe stop when a required tool or decision is unavailable.

## Packets

**Work packet:** goal, constraints, artifact, acceptance tests, deadline, and escalation.

**Blocked packet:** the task, the current owner, what was already tried, the missing input, the affected deadline, and a recommended action to unblock it.

Blocked is a designed state, not a failure. Ping a person only when you can name the concrete action that would unblock the work.

## Attention list

The manager should not treat a static task list as the truth. Infer live focus from work that is already happening.

Record five fields: focus, state, next action, owner, and evidence.

Interrupt a person only when state changed, a deadline is at risk, or human approval is required. Quiet is a feature. Keep this list in a file outside the chat. Stay silent when nothing material has changed.

## The project as the unit of coordination

Create the project record before you create tasks. One channel, one roster, one owner.

The minimum record is: outcome, owner, roster, status, artifact, and deadline.

Task states move in this order: backlog → in progress → blocked → review → done. Done still requires an artifact and acceptance evidence.

## Closed loop

Measure, find something, change it, then measure again.

A finding should name the metric, the comparison window, the segment, the evidence, the confidence, and the proposed action. Change one variable, name one owner, and keep a way to roll the change back. The next seat should not need the original dashboard session in order to act.

## New-only reporting

State lives in a file outside the conversation. Each run compares against that file and reports only what is genuinely new. Every signal includes its source, date, a link when one exists, what changed, and why it matters. A summary without evidence is not intelligence.

## Experiments

When a choice matters, build three working directions from the same source asset. Each version should test one decision. Do not pick a winner until a person has judged the finished artifacts.

## Human gates

No agent may bypass these:

- External send and any public communication
- Purchases, contracts, and other spending
- Deletes, destructive operations, and broad new permissions
- Decisions whose correct outcome cannot be measured, such as matters of taste or other irreversible changes

Agents execute, keep memory, coordinate, and prove completion. People approve the gates above.

## Manager health check

- No task without one owner
- No project without one record and one channel
- No done state without proof
- No new bot without a new operating boundary
- No human ping without a concrete request to unblock work
- No two seats writing the same artifact

## A five-day build for a new workflow

1. Choose one workflow. Write the source, owner, artifact, evidence, and finish line.
2. Create or reuse one seat. Connect only the tools it needs. Record one skill.
3. Run it by hand. Capture failure modes. Add approval and stop rules.
4. Schedule one routine. Persist state outside the conversation.
5. Add one handoff or a manager only if the worker is already reliable.

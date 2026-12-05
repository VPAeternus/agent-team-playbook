# Agent Team Playbook

A reusable operating model for running a team of specialist AI agents with a chief-of-staff router and human approval gates.

This repository is a set of contracts, templates, and a worked example. It shows how to keep work moving across several agents without losing ownership, evidence, or human control.

It is written for people building with Grok Bot, but the model works on any agent platform that can hold a persistent seat, follow a written method, and stop for approval.

## The architecture in one line

**source → owner → artifact → evidence → next owner**

If any of those five fields is missing, you still have a chat. You do not yet have a system.

| Field | Meaning |
| --- | --- |
| **Source** | Where the work came from: a message, a clock trigger, or a completed packet |
| **Owner** | The one seat accountable for the next artifact |
| **Artifact** | The file, record, or object the work produces |
| **Evidence** | Independent proof that the artifact meets the requested outcome |
| **Next owner** | The seat or person who receives it, including a human when a gate applies |

## How work moves

```mermaid
flowchart TD
  SRC[Incoming source] --> COS[Chief of Staff]
  COS --> SCH[Scheduler]
  COS --> SEC[Meeting secretary]
  COS --> DOC[Document designer]
  DOC --> CVR[Client-view reviewer]
  SCH --> RG[Review gate]
  SEC --> RG
  CVR --> RG
  RG -->|needs more work| COS
  RG --> HG[Human gates]
  HG -->|approved| NEXT[Next owner]
  HG -->|changes requested| COS
  SCH -.->|blocked packet| COS
  SEC -.->|blocked packet| COS
  DOC -.->|blocked packet| COS
```

The chief of staff routes, inspects, and escalates. It does not silently redo a specialist's work.

Specialist seats in a typical roster:

- **Scheduler** — dates, sequence, and what must happen before something else can start.
- **Meeting secretary** — notes, decisions, and the next agenda.
- **Document designer** — the readable artifact a person will actually open.
- **Client-view reviewer** — reads the artifact as the intended audience would.

Human gates that no agent may bypass:

- Sending a message or publishing anything
- Spending money or signing a commitment
- Deleting records or widening access
- Decisions that cannot be measured, such as matters of taste or other irreversible changes

## Quick start

1. Copy [`templates/seat-profile.md`](templates/seat-profile.md) and fill in one seat. Start with a single repeated job, not a full roster.
2. Read [`docs/seat-contract.md`](docs/seat-contract.md) and make the six parts of that seat explicit.
3. When work arrives, fill in [`templates/work-packet.md`](templates/work-packet.md). The owner may report done only with [`templates/done-packet.md`](templates/done-packet.md) and evidence. If they are stuck, they send [`templates/blocked-packet.md`](templates/blocked-packet.md) instead of a vague status.
4. Keep live focus in [`templates/attention-list.md`](templates/attention-list.md). Interrupt a person only when state changed, a deadline is at risk, or a human gate applies.
5. Before anything goes to an audience, run [`templates/review-gate-checklist.md`](templates/review-gate-checklist.md).
6. Study [`examples/maplebrook-library/`](examples/maplebrook-library/) for a complete, fictional walkthrough of a five-seat team and one handoff chain.

Create a new specialist only when the work needs different tools, memory, permissions, or a different way of judging quality. Otherwise, record the method as a skill inside an existing seat.

## Lessons learned

- **Do not trust a claim of "done."** Done means an artifact plus evidence that it meets the request. A narrative with no proof is still in progress.
- **Run more than one variant, then judge.** When a design choice matters, produce a few complete options from the same source and pick after you can see them. Do not script every step in advance and hope one path is right.
- **Pass every decision to every affected seat.** If a date, a scope, or a name changes, each seat that uses that fact needs the update. Otherwise the team drifts apart.
- **Keep secrets and confidential data out of hosted contexts.** Do not paste credentials, private records, or client material into a tool or model that you do not control. Prefer local files and least-privilege connections.
- **Give real, short deadlines.** Match the deadline to how long the work actually takes. A short memo should be due in minutes, not hours.

## What's in this repository

| Path | Purpose |
| --- | --- |
| [`docs/seat-contract.md`](docs/seat-contract.md) | The operating contract every seat follows |
| [`templates/`](templates/) | Blank packets and checklists you can copy |
| [`examples/maplebrook-library/`](examples/maplebrook-library/) | A fully worked fictional project |
| [`LICENSE`](LICENSE) | MIT License |

## License

Released under the MIT License. See [`LICENSE`](LICENSE).

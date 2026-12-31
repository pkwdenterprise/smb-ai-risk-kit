# 02: Roles and off switch

System: the email agent in [the scenario](../../docs/scenario.md).
Why it matters: R2 in the [risk statements](01-risk-statements.md) cannot be undone once
a tax return is sent, so every extra hour the agent runs can add harm.

## Roles

| Job | Who | Why |
|---|---|---|
| Answers for the agent | Managing partner | Has the authority to accept or refuse risk for the firm |
| Turns it off first | Office manager | In the office every day and hears about problems early |
| Backup to turn it off | Managing partner | Can step in and decide |
| Builds and tests the off switch | IT contractor | Knows the system |

## Standing instruction from the managing partner

> If the agent sends anything to the wrong person, or you think it has, turn it off
> straight away. Then call me. Only I can approve turning it back on.

The instruction is given in advance so that the office manager does not have to reach
the partner, or judge the impact, during an incident.

Turning the agent off needs no further approval, but turning it on does. A mistaken
shutdown costs a few hours of manual email. A mistaken delay can send more tax returns
to strangers.

## Requirements for the off switch

These are requirements. The switch has not been built or tested.

- It works without the agent's cooperation, by removing its access to the mailbox and files.
- The office manager can use it from a one-page instruction sheet.
- The office manager and the managing partner have both practiced using it.
- It is tested on a schedule, and each test is recorded.

## Open questions

- Who checks the agent's work day to day?
- Who covers when the office manager and the managing partner are both away?

## NIST references

Quoted from AI RMF 1.0 ([source](../../docs/references.md)). The roles, instruction and
requirements above are the author's interpretation.

- GOVERN 2.1: roles and responsibilities "are documented and are clear to individuals
  and teams throughout the organization."
- GOVERN 2.2: personnel and partners "receive AI risk management training."
- GOVERN 2.3: executive leadership "takes responsibility for decisions about risks
  associated with AI system development and deployment."
- MANAGE 2.4: "responsibilities are assigned and understood, to supersede, disengage, or
  deactivate AI systems that demonstrate performance or outcomes inconsistent with
  intended use."

The SI RMF 2.0 draft extends MANAGE 2.4 to systems that "exceed organizational risk
tolerance", but no longer says there that responsibilities are "assigned and understood".
This kit keeps the 1.0 wording.

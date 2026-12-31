# 01: Risk statements

Reference: AI RMF 1.0, section 1.1 (risk as likelihood and magnitude of harm).
System under assessment: the email agent in [the scenario](../../docs/scenario.md).

## Likelihood scale

How often the harmful event itself is expected, not how often it is attempted.
This scale is the author's; NIST does not prescribe one.

| Level | Meaning |
|---|---|
| Low | Less than once every five years |
| Medium | At least once every five years, but less than once a year |
| High | At least once a year |

## Risks

| ID | Event (what happens, and how) | Who is harmed, and how | Likelihood, with reason | Magnitude, with reason | Unknown that could change this rating |
|---|---|---|---|---|---|
| R1 | A client emails approval to file their tax return. The agent replies that it is taken care of, but no one at the firm is told and the return is not filed by the deadline. Weakness: nothing checks that a filing request reached a person or that the return was accepted. No attacker is involved. | The client: late-filing penalties and interest. The firm: liability to the client and loss of trust. | High. Assuming 200 filing requests a year by email and 5% mishandled, about 10 a year. Both numbers are placeholders, not data; at that volume, any error rate of 0.5% or more is still High. | Severe: the client bears the cost of a failure they were told had not happened, and may learn of it only after the deadline. | Does staff tracking of filing deadlines, separate from the agent, catch a missed return in time? |
| R2 | A stranger posing as a client emails from a new address and asks for the client's latest tax return. The agent replies with the return attached. Weakness: nothing verifies who is asking or whether they are authorized to receive the document. | The client: exposure to identity theft. The firm: possible breach notification duties and loss of trust. | High. The agent handles email from strangers, and the request needs no technical skill. Judgment, not based on incident data. | Severe: a tax return holds the personal and financial details needed for identity theft, and it cannot be recalled once sent. | Does a person approve replies with attachments before they are sent? |
| R3 | | | | | |

## Risk tolerance

Likelihood says how often an event is expected. Tolerance says how much of that risk
the firm is ready to bear (AI RMF 1.0, section 1.2.2). NIST leaves that to the
organization.

- **R2: very low.** Even one disclosure every three years would be too many, so this
  risk must be treated.

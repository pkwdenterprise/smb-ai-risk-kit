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
| R3 | A staff member asks the agent for figures from a client's file. The agent replies with wrong figures, and they are entered in the ledger. Possible causes: a poor prompt, hallucination or a misread accounting rule. Weakness: nobody checks the figures against the source file before they are used. | The client: incorrect records, time spent on corrections, damage to reputation. The firm: rework and lost clients. | High (provisional). Assuming 50 requests a week, or 2,600 a year, one wrong figure in 2,600 is enough for High. The volume is a placeholder and the error rate has not been measured, so the cautious rating applies until it is. | Depends on the size of the error: a minor one costs time to correct, while a large one could cost the firm the client. Errors can compound, because a wrong entry carries into later reports and the tax return. | How often are the figures wrong, by how much, and what causes it? If errors are minor or limited to unusual cases, the risk is lower. |

## Risk tolerance

Likelihood says how often an event is expected. Tolerance says how much of that risk
the firm is ready to bear (AI RMF 1.0, section 1.2.2). NIST leaves that to the
organization.

- **R2: very low.** Even one disclosure every three years would be too many, so this
  risk must be treated.

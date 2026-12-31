# 01: Risk statements

Reference: AI RMF 1.0, section 1.1 (risk as likelihood and magnitude of harm).
System under assessment: the email agent in [the scenario](../../docs/scenario.md).

| ID | Event (what happens, and how) | Who is harmed, and how | Likelihood, with reason | Magnitude, with reason | Unknown that could change this rating |
|---|---|---|---|---|---|
| R1 | A client emails approval to file their tax return. The agent replies that it is taken care of, but no one at the firm is told and the return is not filed by the deadline. Weakness: nothing checks that a filing request reached a person or that the return was accepted. No attacker is involved. | The client: late-filing penalties and interest. The firm: liability to the client and loss of trust. | About 5% of filing requests. Placeholder estimate, not based on data. | Severe: the client bears the cost of a failure they were told had not happened, and may learn of it only after the deadline. | Does staff tracking of filing deadlines, separate from the agent, catch a missed return in time? |
| R2 | | | | | |
| R3 | | | | | |

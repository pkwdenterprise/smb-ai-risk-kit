# smb-ai-risk-kit

An AI risk assessment kit for small and medium businesses, structured around the
NIST AI Risk Management Framework (AI RMF 1.0, NIST AI 100-1).

The aim is to connect each identified risk to a control that runs and a test that
shows the control works.

## Status

Early development. Nothing here is ready for production use.

| Part | State |
|---|---|
| Fictional case study: [Juniper & Pike](docs/scenario.md) | Drafted |
| [Risk assessment](assessments/juniper-pike/01-risk-statements.md) of the case study | In progress: three risks drafted |
| [Roles and off switch](assessments/juniper-pike/02-roles-and-off-switch.md) | Drafted; switch not built |
| Tool permission policy | Planned |
| Data loss checks | Planned |
| Audit logging | Planned |
| Control tests | Planned |

## Layout

- `docs/`: the scenario and [source references](docs/references.md)
- `assessments/juniper-pike/`: the worked assessment

Code directories will be added with the first control.

## Conventions

- Official NIST text is quoted with its document and section. Everything else is the
  author's interpretation.
- Juniper & Pike is fictional. No real client, employer or personal data is used.

## Disclaimer

This is an independent project, not affiliated with or endorsed by NIST. It is not
legal, tax or compliance advice.

## License

[Apache-2.0](LICENSE)

# Bootstrap Interview

Read this during Bootstrap after the bounded scan. A few owner answers usually yield more than further code reading.

## Prepare questions from evidence

Ask about concrete spots seen during the scan, citing file and symbol. Typical sources:

- code with no static callers that may be reached by reflection, string lookup, config, plugins, schedulers, or external systems;
- special cases tied to a customer, date, version, or magic value;
- skipped or disabled tests; CI commands that differ from documented ones;
- config keys or environment variables with no obvious consumer.

Do not hunt for these repo-wide; note them only as the bounded scan surfaces them.

Open questions only the owner can answer:

- Which areas are risky to change, and why?
- What is the correct way to verify a change end to end?

## Run the interview

- Start with the 3–5 highest-risk questions in one message, each answerable in a sentence. Ask more only if answers open new leads.
- Reuse answers already given in the conversation or existing docs; do not re-ask.
- Accept "unknown" or "skip"; report those as open questions, not file entries.
- If the owner is unavailable, write only verified content and list the questions in the report.

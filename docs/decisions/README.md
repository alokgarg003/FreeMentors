# Decision records

Decision records keep important choices understandable to future contributors. Use them for choices that are costly to reverse or affect product direction, privacy, safety, governance, or system design. Small implementation details do not need a record unless they establish a lasting project convention.

## Current status

There are no accepted project decisions yet. The foundation and pillars in [the project foundation](../foundation.md) are proposals for discussion.

## Recording a decision

1. Copy [the decision template](000-template.md) to the next numbered file, such as `0001-first-pilot-scope.md`.
2. Explain the context and evidence, then list realistic options and trade-offs.
3. Open a pull request and invite feedback from the people affected by the choice.
4. Mark the record **Accepted** only after the responsible maintainers agree. If the decision needs participant or safety review, record that review too.
5. Link the record from the relevant project document. If it is later replaced, mark it **Superseded** and link the new record.

## Status meanings

- **Proposed:** open for feedback; not policy.
- **Accepted:** agreed and currently in effect.
- **Rejected:** considered and not selected; keep the reason useful for later.
- **Superseded:** replaced by a later decision.

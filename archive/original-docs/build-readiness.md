# Build readiness

FreeMentors is still validating its purpose and pilot; this guide is a path toward a first implementation, not an approved product plan or technical design. Keep proposals marked as proposals, and use the existing [open questions](questions.md) and [decision records](decisions/README.md) to capture what is learned and agreed.

## Before writing application code

1. **Choose a narrow first audience and need.** Use the questions in [Purpose and first community](questions.md#purpose-and-first-community) to identify who the first effort is for and what they need help with.
2. **Validate the need with people it affects.** Treat the problem statements in the [foundation](foundation.md#problem-hypotheses-to-validate) as hypotheses, not findings.
3. **Plan a small, manual pilot before automating matching.** The foundation suggests starting with a small community and topic, then reviewing what participants found useful. Decide the pilot details with participants rather than assuming them here.
4. **Agree on how the pilot will be run safely.** Before sessions begin, identify who handles support and reports, what boundaries and consent expectations apply, and what minimum information is needed. Resolve relevant questions in [Trust, safety, and support](questions.md#trust-safety-and-support) and [Privacy and data](questions.md#privacy-and-data).
5. **Record lasting choices and remaining uncertainties.** Use a decision record for choices affecting product direction, safety, privacy, governance, or architecture. Keep unresolved items in the open questions rather than presenting them as settled requirements.

## When implementation is justified

Use pilot feedback to define the smallest service that addresses a demonstrated need. Revisit the [technology and infrastructure questions](questions.md#technology-and-infrastructure) before choosing a stack or storing participant data; the possible service areas in the foundation are not an architecture decision.

When application code is introduced, update the [contributing guide](../CONTRIBUTING.md) with the actual setup, test, and verification commands, and document any new operational or safety responsibilities. Until then, there is no application to install or automated test suite to run.

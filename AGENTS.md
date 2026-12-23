# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Scheduler owns due planning, fenced attempts, lifecycle and technical recovery, not source effects, time assurance, procedure, notification delivery or transport. Preserve the existing Booking-facing facet; use the approved Scheduler conceptual record and root CONTRACT.md as the canonical target. Keep the framework-independent core free of Nuxt and Temporal SDK dependencies. Confirm required provider bindings, scoped durable PostgreSQL and qualified time before enabling dispatch. Do not treat target definitions as available runtime exports. Preserve unknown outcomes and do not fake evidence. Prepare independent consumer and optional Nuxt composition evidence at the later gates.

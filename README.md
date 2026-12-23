# Scheduler

Scheduler plans and coordinates registered background work: one-off, elapsed and zoned calendar schedules, durable occurrences, fenced attempts, cancellation, retries, recovery, incidents and authorised history. Source owners retain eligibility, idempotency and business outcomes. PostgreSQL is mandatory; Temporal Gateway is optional. A framework-independent TypeScript core is mandatory, with optional protected Nuxt administration.

This repository contains the target contract and declarations only, without implementation or release.

AI-assisted development follows the *Development protocol* entry in [RESOURCES.md](RESOURCES.md).

Prospective consumers use one composition operation with a scoped PostgreSQL pool, Clock and qualified time evidence, UUID Generator, Error Normalisation, verified authority and source handler bindings. Selected modes require compatible Configuration, Temporal Gateway, constraints or presentation providers. Consult [CONTRACT.md](CONTRACT.md) for the precise API, limits, failure handling and dependency gaps; [infrastructure-requirements.json](infrastructure-requirements.json) and [toolchain.json](toolchain.json) specify development and resource requirements. Do not install this documentation as a functioning package.

# Scheduler public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Approved Booking-facing due-work facet and selected Temporal provider binding |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/services/scheduler/services-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/scheduler`.

## Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

## Due-work facet

```ts
type Schedule = { key: string; owner: string; handler: string; handlerVersion: number; source: Ref;
  startsAt: Instant; endsAt?: Instant; elapsedIntervalMs: number; policy: Ref }
type Invocation = { scope: Scope; owner: string; handlerVersion: number; source: Ref; occurrenceId: ID; attemptId: ID;
  fence: string; plannedAt: Instant; actualAt: Instant; deadline: Instant; correlationId?: ID; signal: AbortSignal }
type HandlerResult = { status: 'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown'; evidence?: Ref; code?: string }
type Handler = (invocation: Invocation) => Promise<HandlerResult>
interface BookingSchedulerFacet {
  registerSchedule(c: Context, input: { schedule: Schedule; command: Command }): Promise<CommandResult<Ref>>
  getOccurrence(c: Context, input: { occurrenceId: ID }): Promise<QueryResult<{ occurrenceId: ID; plannedAt: Instant; status: string; source?: Ref }>>
}
```

Trusted composition binds declared versioned handler; registration requires scheduler.schedule.create and scoped source authority. Scheduler owns due timing and occurrence/fencing, not Booking expiry, occupancy or capacity. Booking's elapsed 60-second default task maps to schedule with positive interval; no early execution, overlapping valid fence or duplicated logical occurrence. Worker uses current trusted scope and deadline, invokes Booking's own bounded processDue; technical completed only after actual qualified handler outcome, never claims reservation effect. Cancellation signals bound work, not source rollback. Retry only same occurrence and independently reconcile source unknown; expired attempt cannot commit scheduler completion. Without scheduler, authorised host invokes same Booking task. Verify delayed/duplicate/expired lease, restart, absent handler and revoked source.

### Selected Temporal provider binding

Scheduler is the consumer of Temporal Gateway's versioned technical execution, connection/worker lifecycle and reconciliation contract, not its SDK or private provider store. In the optional Temporal mode, trusted host composition binds separate Reader, Writer and Worker instances of the Gateway target `GatewayV1` (public `@nuxt-layers/temporal-gateway/v1`), with Scheduler-owned durable `OperationLedgerV1` and source handler registration. No new Scheduler import or direct browser/API endpoint. PostgreSQL mode is independent and is not failover after uncertain Temporal dispatch.

Scheduler maps its verified installation/tenant and owner group, opaque occurrence ID, positive immutable attempt revision, operation ID, correlation and deadline to Gateway Request; resource kind execution, owner scheduler, resourceId the stable occurrence ID (technical retry under same key; a new Scheduler attempt only after prior effect is reconciled and fenced). Use sourceRef as the opaque invocation reference, the approved named handler/queue and bounded timeout; no payload data or raw SDK object. The handler resolves Scheduler-owned occurrence/attempt identity and fence using that reference, verifies current source authority and lifetime, and invokes the registered source handler under Scheduler's public Invocation contract, passing cancellation cooperatively. An accepted ReceiptV1 proves only technical submission, not source completion; unknown keeps the claim and prohibits conflicting redispatch; definitive rejection permits only source-policy-authorised retry after confirmation. Use getOperation/reconcileOperation and authorised resolveOperation with exact key/revision, evidence and recovery procedure; source owns business effects, Scheduler owns occurrence state, Gateway owns technical claim logic. Only Scheduler's actual qualified handler result can settle its occurrence. Optional provider scheduling accepts only supported interval timing; Scheduler remains authoritative for calendars, DST, misfires, overlap and catch-up, and can dispatch individual due occurrences instead. Provider readiness, role or qualified-time loss refuses new dispatch, drains where required, preserves durable state and never silently changes provider.

Workflow and Process request due work or receive owner-authorised facts through Scheduler's public service; neither imports Gateway directly. No waiting callback from Gateway into Scheduler's dispatch transaction. No Message Queue dependence. Independent substitutes bind the same technical contract, including unknown/denied/expired and duplicate/fenced paths. Exact installed compatibility, real secured H2 evidence, source handler and ledger verification are G2–G4 implementation gates, not documentation prerequisites.

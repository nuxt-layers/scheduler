# Scheduler public contract

| Status | Value |
|---|---|
| Package | `@nuxt-layers/scheduler` |
| Contract | Scheduler 1.0.0-target; compatibility identifier 1 |
| Classification | Platform technical service; mandatory framework-independent TypeScript core, optional Nuxt layer |
| Implementation | None: repository documentation only |
| Release | None |
| Verification | No target implementation or independent acceptance evidence |

Scheduler is a platform technical service that plans and coordinates when registered background work is attempted. It provides durable one-off, elapsed interval and zoned calendar scheduling; bounded concurrent execution; cancellation and pause controls; recovery and incident management; and authoritative operational history. It serves artefact developers, trusted services, authorised tenant administrators and installation operators. The headless TypeScript service is mandatory; its own Nuxt administrative workspace is optional. The host selects one Scheduler per installation and supplies scoped resources. Multiple instances coordinate through shared durable state; they are not independent schedulers.

The approved SCH-01–SCH-08 requirements, operating defaults, administrator alerts, LIB-SCH-01 and four-way error, logging, audit and reporting cooperation apply throughout this record. Apply ADR-0012 (including the unchanged `tasks: { name, every, run }[]` contribution and composition budget), ADR-0015, ADR-0016, ADR-0019 and the applicable architecture, capability, engineering, security, privacy, identity and access, presentation and composition standards. The following public definitions govern the target.

| Responsibility outside the artefact | Owner |
|---|---|
| Business eligibility, current source revision, actual effect, deduplication of effects, compensation and business outcome | Originating artefact |
| Human tasks, assignments and approval procedures; calendar, events and planned shifts | Task, Workflow, Process, Calendar, Events, Workforce Scheduling respectively |
| Transport and recipient delivery | Message Queue, Notifications and Mailer respectively |
| Time interpretation and current instant; time synchronisation and assurance evidence | Clock; Infrastructure |
| Identity, membership, grants, authentication and policy/procedure decisions | IAM suite, Policy and Workflow |
| Provider connection, SDK and worker lifecycle adaptation; infrastructure provisioning and recovery | Temporal Gateway where selected; host and Infrastructure |
| Diagnostic custody, accountable evidence, derived analysis and monitoring | Logging, Audit, Reporting and Observability respectively |

Scheduler owns registrations, revisions, occurrence planning, attempts, durable claims and leases, technical retry, recovery, incidents, operation receipts and its own lifecycle events. It never executes arbitrary scripts or accepts arbitrary URLs, code, credentials or private database queries as work. It does not own domain schedules such as bookings, subscriptions, billing rules or workforce rosters. A timed trigger, acknowledgement or successful technical attempt is never evidence of the underlying business transaction. Storage backup jobs, Booking expiries, Checkout reconciliation, Task reminders and Workflow deadlines retain their owners' eligibility and finality; Time & Attendance retains actual work evidence. No timer grants approval, extends an expired hold, completes a human task or confirms a backup.

## Install

Target root and `/core` expose the service, public types and composition entry; `/nuxt` provides optional Nuxt layer registration and presentation. Only server code imports the runtime. In a future compatible accepted package use the accepted development revision and genuine frozen lockfile; never install the target documentation as if it were executing code. One host Scheduler per installation, configured once. Independent Node example (host-owned approved resources already selected, no runtime adapter written by host):

```ts
import { createScheduler, type SchedulerHost } from '@nuxt-layers/scheduler/core'
export async function composeScheduler(host: SchedulerHost) {
  const scheduler = createScheduler(host)
  const readiness = await scheduler.initialise()
  if (readiness.status !== 'verified' || readiness.value.state !== 'ready') {
    await scheduler.shutdown()
    return { readiness }
  }
  return { readiness, scheduler }
}
```

For optional Nuxt integration extend `@nuxt-layers/scheduler/nuxt` in nuxt.config.ts and call `composeSchedulerNuxt` once from a trusted server startup plugin with the approved host ports and Nitro instance. This operation performs the same core composition, registration and lifecycle; never also call createScheduler. Set presentationEnabled and explicitly select /scheduler route placement. Core owns routing, guards, lifecycle and worker orchestration. The entire capability-specific composition, including that binding, must fit 50 lines; the future implementation must demonstrate this. No implicit package scan or second Scheduler. Nuxt framework is host-owned. Package public contribution declarations identify version, location and applicability; no runtime package is assumed installed.

## Settings

Design §5: all settings have prefix `scheduler.`. Defaults apply only when permitted by the selected deployment policy. Installation values set hard caps; tenant settings may lower capacity/retention or tighten rules within approved floors, never raise ceilings or override holds. Handler constraints and source deadlines further restrict effective values; explicit schedule choices are allowed only within effective policy. Configuration owns governed persistence and approval; Scheduler validates cross-setting rules and retains effective revision with each decision. Initial deployment supplies provider reference and trusted time policy; no secret values in settings. Invalid/missing mandatory settings refuse affected activation; last valid committed settings may continue only while current validity is established; no stale privilege or hold bypass. Changes affect new claims/plans; claimed work keeps its recorded policy except revocation, hard safety limits and lawful restrictions which stop new effects immediately.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| enabled, executionProvider | boolean true; enum postgres/temporal, postgres | Installation; provider immutable without cutover | Protected settings; provider cutover procedure |
| timeZone, timeAssuranceMaxAgeMs, maxClockErrorMs | IANA UTC; 60,000; 1,000 | Installation/tenant zone; assurance caps installation, host may tighten | New planning; no claims on stale/degraded time |
| minIntervalMs, planningHorizonMs, scanBatch, scanIntervalMs | 60,000; 86,400,000; 200; 1,000 | Installation; interval ≥60,000; horizon 1 min–7 days; batch 1–1,000; poll 250–10,000 ms | New planning |
| maxSchedulesPerTenant, maxSchedulesInstallation | 10,000; 100,000 | Positive integers capped at 10,000/100,000 | New registrations, do not erase existing |
| maxConcurrentInstallation, maxConcurrentTenant, maxConcurrentRegistration | 64; 8; 1 | 1–256; 1–64; 1–8; nested caps | New claims, fair round-robin across eligible scopes |
| maxQueuedPerTenant, maxQueuedInstallation | 10,000; 100,000 | Positive, capped at defaults | Preserve due watermarks; backpressure, overdue incident |
| overlap, missedPolicy, dstGap, dstRepeat | defer-one; skip; skip; earlier | Enumerations per §2; tenant/schedule only within owner constraints | Future slots |
| maxAttempts, retryBaseMs, retryMaxMs, retryJitter | 3; 5,000; 300,000; 0.2 | 1–10; 1–60 s; base–900 s; 0–0.5 | New retry decisions; jitter bounded around exponential delay and capped |
| leaseMs, heartbeatMs, attemptTimeoutMs | 30,000; 10,000; 300,000 | Lease 10–120 s; heartbeat at most lease/3; timeout 10 s–24 h, not beyond deadline | New claims; no renewal past timeout |
| alertRetryLimit, alertRetryMaxMs | 5; 900,000 | 1–10; 1–60 min; initial delay 30 s | New handoffs; exhaustion leaves incident open |
| outboxBatch, outboxRetryLimit | 100; 10 | 1–500; 1–20 before quarantine | Relay, preserve event IDs |
| historyRetentionDays, receiptRetentionDays, eventRetentionDays | 90; 90; 90 | 1–3650 subject to lawful floors/holds; receipt horizon cannot be shorter than allowed replay horizon; active/unknown excluded | Governed disposition only |
| maxCommandsPerMinute, maxReadPerMinute | 60; 300 | Per principal/scope; installation cap 600/3000 respectively | Rate-limit new requests; worker uses separate capacity controls |
| alertsEnabled, presentationEnabled, distributedEventsEnabled | true; false; false | Installation; disable delivery only under approved policy; incidents always available | Selected mode requires conforming providers |

Use measured capacity rather than unlimited queues. Reference acceptance workload: 100 tenants, 10,000 active schedules, 1,000 due per minute, 64 concurrent short handlers (≤1 s), 100,000 retained occurrences on the provisioned Desktop PostgreSQL profile, no provider outage or contention external to workload. Targets: p95 command/read receipt ≤500 ms for bounded ordinary queries, p95 due-to-claim ≤5 s while eligible and within capacity, no early claims, no duplicate logical occurrence or competing valid fence. Exclude deliberate pauses, overlap, retry delays and source/provider outages from latency percentile but report separately. Under overload use fair scope selection, bounded batching, rate limits and explicit backlog/oldest-due signals, not silent loss. Memory use must be bounded by configured batches and in-flight limits, not total history or recurrence horizon. Scale workers horizontally without changing identity or authority semantics.

Initialise only after versioned schema, scoped credentials, binding catalogue, trusted time and effective settings validate. Readiness identifies each required port, policy revision, clock observation freshness, provider mode, backlog and restricted mode; no raw secrets. Start outbox/recovery before new claims as needed, reconcile outstanding unknowns without blocking independent safe work. Shutdown stops new claims, drains within bounded grace (30 s default, host may extend to 120 s), checkpoints or marks uncertain, releases connections and does not claim cancellation without evidence. Maintenance and compatible rolling upgrades use fenced claims and compatible contract versions; reject incompatible worker/handler or schema versions before invocation. Host controls deployment and secrets, not Scheduler policy implementation.

Native health and reporting expose scoped schedule counts by state, eligible backlog/oldest due age, planned/actual delay, attempts by outcome, retries/quarantine/unknown, lease expiry, execution duration, incidents by severity/state, alert/outbox age and qualified readiness. Provide counts and percentiles with period, numerator/denominator, asOf, coverage and source revision, grouped by permitted owner/handler/scope/time period; never aggregate technical completion as domain success. Reporting owns derived reports, cross-owner aggregation, export presentation and schedules. Source data remains available through Scheduler even when Reporting unavailable. Tenant aggregates exclude other tenants; installation summaries require explicit authority and do not disclose tenant payloads. No historical metric reconstruction from missing data. Use safe trace correlation with Logging and Observability.

## Host passes

A required port must be supplied for its selected mode; absence refuses affected functions explicitly. Host selects and binds conforming implementations through published contracts, not private imports. Source-owner declarations and sink subscriptions are information contributions, not a requirement to import each consumer. Consumers of published evidence, alerts and events are independently composed; Scheduler publishes facts and accepts independently established receipts, rather than invoking downstream owners. The host's required evidence and delivery compositions remain mandatory for their selected features. No scheduler-owned operation depends on a downstream consumer's service call to finish a core transition; privileged effects remain conditional on independently established custody and authority.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Clock | current-time, temporal-validation, time-zone-interpretation, temporal-arithmetic, rule-provenance | Required | Trusted time/interpretation; refuse new planning/claims when time assurance inadequate; monotonic elapsed timer may stop unsafe work |
| Error Normalisation | normalise-error | Required | Safe source catalogue transformation; static safe failure if interrupted |
| UUID Generator | generate-uuid | Required | Owned record IDs; fail before committing if unavailable |
| Application PostgreSQL | Scoped owner database, durable transactions and recovery | Required | Refuse new mutations and claims if unavailable; no process-memory substitute |
| Host caller/access/source eligibility | ADR-0012 resolveCaller/decide and trusted source/worker bindings | Required | Context, resource decision and effect eligibility; fail closed, no IAM reverse import |
| Configuration | setting-declaration/effective-settings and setting-change | Required for governed live settings; initial trusted deployment values for headless immutable mode | Scheduler declares/validates; Configuration resolves and authorises changes; no live setting mutation without provider |
| Temporal Gateway | execution-port, connection/worker lifecycle | Required when Temporal mode selected | Technical operation receipts and observations; absence prevents Temporal-mode dispatch, no silent provider substitution |
| Audit | Independently composed consumer of evidence intents | Information exchange; actual Audit custody mandatory for protected actions | Publish attributable intent and outcome; validate qualified receipt bound to exact intent; hold protected actions when absent. No Scheduler-to-Audit service call |
| Logging / Observability | Independently composed diagnostic and signal consumers | Optional information exchange, mandatory native health | Redacted qualified signals; absence visible, core unaffected; no reverse service dependency |
| Notifications | Independent consumer of alert intents | Information exchange; required host composition for enabled alert delivery | Safe alert intent and qualified receipts; unavailable delivery does not block queue or core; no reverse service dependency |
| Message Queue | Independently composed relay of committed source events | Information exchange; required host composition for distributed publication | Native outbox persists; no substitute transport or claimed delivery; receipt supplied by independent relay |
| Privacy / Legal Compliance | disclosure-constraint, retention-coordination / qualified-constraint | Required for applicable protected disclosure and lawful disposition | Qualified constraints or refuse affected action |
| Policy / Workflow | independently established policy/procedure evidence | Information exchange; verified outcome mandatory where governing procedure applies | Refuse absent or stale approval; no Scheduler call to Workflow or dependency on procedure progression at core startup |
| Reporting | report-source consumption of native source port | Optional consumer | Read-only qualified records; native queries unaffected |
| UI / Theme Manager | component-library / effective-theme | Required when workspace selected | No presentation if unavailable; headless unchanged |
| Help / localisation | source resource contribution and host resolution/formatting | Optional presentation consumers | Native resources remain owned; essential labels/errors available without Help; Clock locale formatting for times |

The default durable execution provider is PostgreSQL-backed; optional Temporal through Gateway supplies technical execution, not schedule policy or authoritative records. LIB-SCH-01 retains preferred evaluation of pg-boss with the host PostgreSQL driver, one optional recurrence parser if required and the optional Temporal Gateway. Evaluate exact reviewed permissive open-source releases, maintenance, transitive licences and Node/PostgreSQL compatibility. No closed essential feature, compulsory hosted service, SSPL or source-restricted product; do not select Graphile Worker under the approved stricter preference. Do not add Redis/BullMQ solely for Scheduler, use pg_cron as a competing Scheduler, or use PGMQ for domain execution. In Temporal mode require a durable scoped operation ledger with revision/fingerprint/fencing, qualified unknown reconciliation and compatible client/worker credentials; do not share Temporal's internal database. Scheduler's state stays authoritative. Actual package/provider choices remain implementation decisions within these constraints.

Infrastructure: consume the application PostgreSQL 18 scoped owner contract, with UTC assurance evidence through host/Clock, and Temporal H2 mTLS and namespace-scoped JWT only when selected. The Desktop catalogue identifies DB-01, UTC-01, APP-03/04 and, for Temporal, SEC-01 and applicable WF-01/02 credential/reconnection controls (Scheduler/Gateway/Infrastructure own equivalent consumer evidence). Search extensions are not required. Never provision infrastructure or assume Desktop evidence applies to production. Uncatalogued environments require conforming approved resource contracts. Publish implementation infrastructure requirements and root CONTRACT.md; the headless package is independent of Nuxt; optional Nuxt server API and workspace are separable. Declarative task registration uses trusted selected artefact instances, compatible versions and deterministic owner names, not dynamic code discovery. Provide one composition operation, lifecycle and declarations including tasks, permission catalogue, settings, source events, errors, help, messages, optional API and workspace; host selects bindings and navigation. Apply complete 50-line Nuxt host composition ceiling.


### Composition and provider bindings

Use a `pg`-compatible pool scoped to Scheduler. The following types are Scheduler-owned representations of host composition, not alternative provider APIs or authority contracts.

```ts
import type { Pool } from 'pg'
import type { createClock } from '@nuxt-layers/clock/core'
import type { resolveNodeLocalWithProvenance } from '@nuxt-layers/clock/node'
import type { generateUuid } from '@nuxt-layers/uuid-generator'
import type { normaliseError } from '@nuxt-layers/error-normalisation'
import type { GatewayV1, OperationLedgerV1 } from '@nuxt-layers/temporal-gateway/v1'
export type TimeQualification =
  { status: 'qualified'|'degraded'|'unknown'; installationId: ID; observedAt: Instant; validUntil: Instant; reference: ID }
export type AccessDecision = { allowed: boolean; reason: string }
export type VerifiedCaller = { tenantId: ID|null; subjectId: ID|null; assurance: string;
  scope: Scope; principal: Ref; service?: Ref; qualifiedAt?: Instant; phishingResistant?: boolean }
export type AccessResource = { scope: Scope; owner: 'scheduler'; type: string; id?: ID; source?: Ref }
export type EvidenceIntent = { intentId: ID; scope: Scope; action: Permission; actor: Ref;
  target: AccessResource; fingerprint: string; revision: Revision; createdAt: Instant; correlationId: ID }
export type EvidenceReceipt = { intentId: ID; custodyRef: Ref; fingerprint: string;
  revision: Revision; disposition: 'accepted'|'pending'|'refused'|'unknown' }
export type AlertIntent = { incidentId: ID; scope: Scope; deliveryKey: string; revision: Revision;
  remedyPermission: Permission; severity: Severity; deadline?: Instant; safeAction: string }
export type AlertReceipt = { incidentId: ID; deliveryKey: string; revision: Revision;
  status: AlertState['status']; receiptRef?: Ref }
export type QualifiedConstraint = { status: 'permitted'|'restricted'|'held'|'unknown';
  evidence: readonly Ref[]; validUntil?: Instant; retainUntil?: Instant; permittedFields?: readonly string[] }
export interface TemporalBinding {
  reader: GatewayV1; writer: GatewayV1; worker: GatewayV1; ledger: OperationLedgerV1;
  queue: ID; handler: ID; providerRef: Ref
}
export interface SchedulerHost<E = unknown> {
  pool: Pool;
  clock: ReturnType<typeof createClock>;
  calendarProvenance?: typeof resolveNodeLocalWithProvenance;
  qualifyTime(installationId: ID, bounds: { maxAgeMs: number; maxErrorMs: number }): Promise<TimeQualification>;
  uuid: typeof generateUuid; normaliseError: typeof normaliseError;
  resolveCaller(event: E): Promise<VerifiedCaller|null>;
  resolveContext(context: Context): Promise<VerifiedCaller|null>;
  decide(caller: VerifiedCaller, action: Permission, resource: AccessResource): Promise<AccessDecision>;
  verifyProcedure(caller: VerifiedCaller, action: Permission, resource: AccessResource,
    evidence: readonly Ref[]): Promise<AccessDecision>;
  verifyCustody(intent: EvidenceIntent, receipt: EvidenceReceipt): Promise<AccessDecision>;
  handlers: readonly HandlerDeclaration[];
  settings?: Partial<Settings>;
  configuration?: {
    effective(scope: Scope): Promise<QueryResult<EffectiveSettings>>;
    change(context: Context, changes: Partial<Settings>, command: Control): Promise<CommandResult<Ref>>
  };
  constraints?: (context: Context, action: Permission, resource: AccessResource,
    evidence: readonly Ref[]) => Promise<QualifiedConstraint>;
  temporal?: TemporalBinding;
}
export interface EvidencePort {
  listIntents(c: Context, query: Query): Promise<QueryResult<Page<EvidenceIntent>>>
  recordCustody(c: Context, receipt: EvidenceReceipt): Promise<CommandResult<Ref>>
  listAlertIntents(c: Context, query: Query): Promise<QueryResult<Page<AlertIntent>>>
  recordAlertHandoff(c: Context, receipt: AlertReceipt): Promise<CommandResult<Ref>>
}
export type ContributionResource = { type: 'help'|'messages'; namespace: 'scheduler'; release: string;
  schemaVersion: 1; location: 'help/'|'i18n/'; access: 'public'|'protected' }
export type Declaration = { contractVersion: 1; permissions: readonly Permission[];
  settings: readonly { key: `scheduler.${keyof Settings}`; defaultValue: Json }[];
  events: readonly `scheduler.${EventSuffix}`[]; errors: readonly ErrorCode[];
  resources: readonly ContributionResource[]; tasks: readonly Task[] }
export type SchedulerRuntime<E = unknown> = {
  service: SchedulerService; worker: WorkerPort; relay: RelayPort; evidence: EvidencePort;
  booking: BookingSchedulerFacet;
  contributions: Declaration;
  resolveCaller(event: E): Promise<VerifiedCaller|null>;
  initialise(): Promise<QueryResult<Health>>;
  shutdown(graceMs?: number): Promise<QueryResult<Health>>
}
export declare function createScheduler<E>(host: SchedulerHost<E>): SchedulerRuntime<E>
export declare class SchedulerInputError extends Error { readonly code: ErrorCode }
export declare function validateDefinition(definition: Definition, settings: Settings): { valid: true } | { valid: false; error: Failure }
```

Pure validateDefinition checks structural bounds only; full preview/registration checks Clock, source, policy and authority. The host gives already trusted service context bindings, never browser data or unverified booleans. `resolveContext` re-resolves the identity from trusted server authority on each call; its positive result is required for scope/actor/purpose and current grants. Host binding validates evidence provenance and current authority; Scheduler enforces own invariants and procedure/assurance guards. `verifyProcedure` is required where a procedure applies; absence or uncertainty refuses that operation. `verifyCustody` validates exact intent and authenticated Audit receipt before protected effects; receipt recording requires an appropriately scoped independent service identity and never bypasses original actor authority. Alert handoff requires bound Notifications relay authority, exact intent/revision and qualified receipt. Evidence and alert queries use underlying operation/incident permissions plus bound relay authority; no worker or browser access by default. No synchronous Audit or Notifications service dependency. `tasks` is empty for Scheduler itself; internal lifecycle starts from initialise. `createScheduler` is one composition operation, does not start unsafe work before initialise, and fails closed for missing mandatory ports. Invalid constructor configuration throws a safe Scheduler input error carrying an ErrorCode; async attributable failures return qualified results.

**Provider reconciliation.** Consume the following explicit publicly stated interfaces, not guessed provider APIs. The capability declaration names conceptual IDs. A target shape is not compatible operational evidence; use the accepted exact baseline before real activation.

| Provider | Contract interface and Scheduler mapping | Outstanding boundary |
|---|---|---|
| Clock 1 target | `createClock` from /core; `resolveNodeLocalWithProvenance` from /node (Clock PR #57, architecture PR #213). | Retain exact local intent, disambiguation, instant and runtime-reported versions; no request dependency, historical rule replay or inferred UTC assurance. Affected calendar planning refuses unavailable required provenance. |
| UUID Generator 1 target | `generateUuid(4)` produces UuidResult; use value.text only on ok, propagate failure before commit. No time or authority inferred. | Target, acceptance pending. |
| Error Normalisation 1 target | `normaliseError(NormaliseRequest)` with Scheduler Catalogue, inputCode, trusted outcome and safe params; map source code/category per error table, return static safe unexpected on failure. | Existing positional API is not the complete target; no implicit acceptance. |
| Infrastructure | Application PostgreSQL pool and scoped roles; read-only UTC qualification projection `{ status, installationId, observedAt, validUntil, reference }`. Enforce max age/error in trusted qualification, validate installation/expiry before claims and commitment. | No historic UTC evidence establishes present readiness. |
| IAM | `ScopedTechnicalIAM` target version 1 (IAM Integration PR #32), `resolveCaller`, `resolveContext`, `decide`. | Bound server workload/actor and verified installation or tenant resource; project current assurance, exact purpose and decision expiry. Refuse absent authority; never fabricate a tenant. |
| Configuration 2 target | `resolveQualifiedScopeSnapshot(caller,{context,keys,atomicRequired:true})` and existing scoped change operations (Configuration PR #37). | Installation maps to platform, tenant to exact tenant; complete coherent current snapshot, applied matching revision only; no partial fallback or live mode substitution. |
| Privacy 1 / Legal Compliance 1 target | Privacy `resolveDisclosure`, `resolveRetention` (Privacy PR #2); Legal `qualifySchedulerConstraint` and disposition reservation lifecycle where required (Legal Compliance PR #3). | Exact scoped subject, policies, evidence and purpose. Qualified current restrictions/holds enforced; missing or uncertain blocks. |
| Temporal Gateway 1 target | /v1 GatewayV1, Request, Target, OperationLedgerV1; startExecution, getOperation, reconcileOperation, resolveOperation; lifecycle as specified below. | Preserve exact separate Reader/Writer/Worker roles and source ledger. No legacy API fallback. |
| Audit 1 target | `submit(event, assertion)` and `reconcileReceipt` (Audit PR #7). | Independent relay preserves exact intent, fingerprint, scope, actor and revision; only matching qualified independent custody permits protected effect. |
| Logging 1 target | `submit`, `submitDurable`, `getReceipt` (Logging PR #5). | Admitted diagnostic definitions, stable event ID, safe scope/operation/reference facts, no payload; logging never grants permission or reverses effect. |
| Message Queue 1 target | `ProducerTransport.handoff`, `reconcileCustody`, `SourceClaimPort` (MQ PR #8). | Independent relay maps exact committed original event and fence/checkpoint, accepts matching durable transport custody only. No Scheduler package dependency on MQ. |
| Notifications / Observability / Workflow / Process / Help | `SchedulerAlertIntake` (Notifications PR #1), Observability `submitSourceHealth`/`submitTelemetry` (PR #1), Workflow `getTransportOutcome` (PR #1), Process due-work target (PR #1), Help resource admission (PR #1). | Independently bound intent, signal, procedure evidence, due-work or release-owned resource contribution. No reverse dependencies; unavailable selected operation holds. |
| Reporting 1 target | `ReportSource` and `SchedulerPort` (Reporting PR #3); two Scheduler-owned source projections and plan registration binding below. | Qualified current snapshot and verified fence only; no domain success inferred. |
| UI / Theme Manager | UI public Nuxt components, `SemanticPresentationTheme` 1 bundled default and effective semantic tokens (existing Theme Manager root contract). | Presentation-only composition is independent of managed-theme persistence; no private management providers. |
| Booking 1 target | General `Contribution<Caller,Result<WorkResult>>` and preserved Booking-facing facet (Booking PR #2). | Booking owns caller projection, eligibility and result classification. Numeric task interval is seconds; stable source identity, unknown reconciliation; no inferred completion from void. |




### Authoritative inter-artefact reconciliation and adapter contract

The following is the coordinated version-1 target baseline. The owner contracts and approved architectural refinement are published as recorded in RESOURCES.md. Theme Manager's existing published SemanticPresentationTheme 1, public layer and bundled default establish the Scheduler presentation boundary; supplementary PR #50 was closed without merge by the owner; no contract change is required. No private managed-theme dependency is permitted. These mappings belong to the source/receiving artefacts' reusable adapters; host composition selects verified providers, not home-grown business logic. Existing target signatures remain compatible. Operational acceptance requires the exact accepted revisions at later gates.

**Authority and policy.** IAM ScopedTechnicalIAM resolves trusted server event or Context with exact scope and bound workload; a Context object is not a credential. Project the returned principal, subject, service, assurance.level, authenticatedAt/phishingResistantAt and phishingResistant into VerifiedCaller; expiry, grant, purpose, source revision and actor/service standing are validated per invocation. Only an explicit allowed decision for the matching resource and action qualifies. TechnicalScope.ownerGroupId is populated only from verified owner resource context, never fabricated. Installation maps to Domain 2, not Domain 1 or a tenant administrator. Worker never substitutes its assurance for a required human's. Workflow getTransportOutcome verifies exact operation/request ID, target revision, policy revision, intent digest, case and all required route proofs with current expiry; only fully qualified approved result permits procedure and never substitutes access. Missing applicable Policy determination/refusal holds. Recheck before effect.

**Configuration.** Map Scope installation to platform and tenant to exact tenant; obtain the complete atomic qualified snapshot for all required scheduler keys, check source definition versions, validity and evidence. In immutable mode validated deployment values only. Preserve opaque provider sourceRevision independently of Scheduler numeric effective revision; allocate numeric revision only once per exact committed qualified provider revision and validated effective value set. Do not parse/truncate opaque versions. On change use provider expected sourceRevision, stable operation key and explicit key set/clear. Reconcile original request after unknown; map pending/accepted to pending, applied only to accepted once matching current snapshot validates, cancelled/refused/conflicted to rejection, unknown to unknown. EffectiveSettings exposes original sourceRevision, validUntil and evidenceRef in live mode. Source-provider cutover guards remain mandatory.

**Disclosure and lawful disposition.** Privacy receives qualified controller, actor, scope, activity/subject/trigger, explicit purpose, operation, record categories, recipient/destination and instant via DecisionInput/RetentionInput. Scheduler declares stable categories schedule, occurrence, attempt, incident, receipt, event and alert; field-level permission maps to the approved category/field disclosure declaration, not blanket read. Verify complete current allowed categories and exact action; restriction limits explicit fields, consent-required/denied/unknown holds. Retention holds or retain forbids disposal; only exact instructed erase/de-identify/restrict within current timing and qualification permits the corresponding operation. Legal's SchedulerLegalFacet.qualifySchedulerConstraint receives exact target/action, purpose, policyRevision, operationId, digest, time and authorities; accept only current complete permitted/non-applicable with no applicable hold and all obligations satisfied; legal reservation/admission/receipt lifecycle where applicable. Map both to QualifiedConstraint using earliest validity, permitted field intersection and strongest retention/hold; no positive projection from incomplete or missing evidence. Unknown/held never becomes permitted by retry, default or timeout.

**Audit and alerts.** Relay listIntents then Audit submit with sourceEventId=intentId, admitted Scheduler event type/version/action, exact target, outcome attempted, occurrenceTime=intent.createdAt, qualified observationTime, decimal sourceRevision, correlation and registered safe fingerprint; authenticated producer and actor provenance independently verified. Reconcile original event ID and Audit assertion fingerprint (not Scheduler intent fingerprint). Only accepted exact matching sourceEventId/evidenceId and independently verified assertion establishes custodyRef; recordCustody checks original intent/fingerprint/revision/actor, evidence and ongoing grant before effect. Final separate committed outcome; no recursive audit of relay failure. For alert use Notifications SchedulerAlertInput matching AlertIntent (scope, incidentId, deliveryKey, revision, remedyPermission, severity, deadline, safeAction), bound relay context. submitSchedulerAlert and reconcileSchedulerAlert return status and matching incidentId/deliveryKey/revision/noticeId; only accepted exact matching durable noticeId maps to AlertReceipt.receiptRef, never to resolved incident or delivered notice. Pending/rejected/unknown/unavailable keep incident visible. Notifications owns recipients, definition, delivery, lawful policy and installation/tenant scope; no synthetic tenant or generic administrator list.

**Transport and diagnostics.** claimOutbox yields stable event, destination and current fence. MQ Claim uses eventId, producer=scheduler, exact scope, checkpoint=fence, actual committed occurredAt/committedAt, event type/version and correlation/causation; verified commitment evidence, purpose/classification, minimum safe data derived from approved source definition. verifyCommitted verifies exact current claim and actual durable event independently. Accepted/duplicate exact matching custodyId/eventId maps via recordHandoff to accepted and receiptRef; pending/refused/unknown retain original event and checkpoint, with bounded retry/quarantine; reconcile same ID after uncertainty. No source transaction across provider call. Logging uses registered source DiagnosticDefinition with safe allowed attributes, qualified occurrenceTime, declared category/purpose/retention/disclosure, opaque permitted references; warning→warn, error/critical as declared. accepted+committed exact eventId/recordId is logging custody only. Observability uses declared instruments and actual observedAt; unknown/partial no fabricated zero or current health; submitSourceHealth/submitTelemetry qualified result only. Neither sink can close incident or reverse effect.

**Task bindings.** All sources (Booking, Reporting, Privacy, Legal Compliance, Workflow, Process, Notifications, Audit, Configuration, Observability) select trusted Contribution owner, scope, snapshotRevision, tasks and binding declarations. Scheduler's single registration operation validates names, cadence and payload schema; resolveTaskCaller is source-owned verified context; classifyTaskResult only completed on definitive technical completion, not business outcome; not-eligible on positively stale/ineligible, retryable-failure only definite absent effect or safely repeatable with proof, permanent-failure on definitive terminal failure, unknown on missing/ambiguous effect. LegalTask.run receives Invocation.signal through source-owned caller projection; PrivacySchedulePort.intervalSeconds × 1000, actual source/start and handlerVersion 1, registered named handler, stable key and fixed qualified anchor; use the precise PrivacyBinding facet below. BookingTask.every numeric seconds, verified workload Caller and Result<WorkResult>; original Booking facade unchanged. A void registration wrapper returns only after every matching registration is committed, otherwise safe rejection/unknown and reconcile original key/snapshot. Notifications native subminute relay remains its own lifecycle, not Scheduler's 60-second minimum interval. No consumer or host creates a second scheduling loop.

**Reporting.** Reporting owner adapter maps SchedulerPort registration (planRef/revision, key, runAt/startsAt/endsAt/expiresAt, recurrence zone and local time) to Definition owner reporting, handler reporting.plan-due, exact source revision, earlier fold/skip gap, HH:MM→HH:MM:00, local anchor date via Clock, step=interval, weekday/monthDay sets; end exclusive at earliest endsAt/expiresAt. Registered only on matching committed receipt. Fence retirement/paused prior revision prevents new claims, but returns fenced only once active/unknown effects are settled or source plan revision makes old effect impossible with qualified proof. Preview uses bounded window ≤366 days and count≤100; skipped local slots stay in native preview (legacy instant-only returns only actual slots); incomplete/out-of-range refuses rather than false empty. Reconcile by exact authorized registration key and original operation, absent only on complete authoritative lookup.

Scheduler supplies native readReportingSource and two directly consumable Reporting ReportSource contributions (ReportSource declaration/readSnapshot/readBatch/verifyCurrent), through owner adapter, no host mapping. scheduler.execution.v1, per-occurrence grain, fields scope/owner/handler/state tokens, plannedAt/actualAt instant (actual nullable), delayMs nullable integer, attemptCount integer. Measures occurrence-count count; delay-ms average delayMs; attempt-count sum attemptCount. scheduler.incident.v1 per-incident grain scope/state/severity/kind tokens, openedAt instant, incident-count count. Version 1, restricted fields, eligibility rule and purpose source-owned, scope independently checked. Token eq/in and groupable; instant/integer range and ordered. Maximum freshness 60 seconds; no historical facts rewritten, corrections/withdrawals via new owner revision. Snapshot uses consistent authorised source revision and cutoff, opaque stable snapshotId/watermark bound to scope/purpose/filter/period/version; coverage/omissions/nextCursor qualified; readBatch rechecks current authority on exact original snapshot, verifyCurrent distinguishes current/changed/restricted/withdrawn/unknown. Return facts, not a duplicate derived reporting store. No payload, actor, credentials, uncategorised exception or unauthorised detail. Missing measurements remain null/unknown not zero; refused/expired cursor never silently starts new snapshot. Reporting defines aggregation and presentation.

**Theme, help and optional consumers.** Optional Nuxt uses Theme Manager's existing SemanticPresentationTheme compatibility 1 and UI vocabulary, public layer composition and default stylesheet; no Scheduler palette or managed-theme private integration. Help discovers Scheduler's declared release/version/access-qualified help resources, independently authorises protected resources; no Help dependency in headless mode. Workflow/Process use general task binding and source-owned checkpoints, never perform human approval through the timer.

**Independent contract conformance.** Substitute provider bindings must reproduce positive, refused, unavailable, partial, stale, pending and unknown outcomes and exact scope/revision/fingerprint matching. Verify no cross-installation/tenant/group access; no fabricated UTC evidence, no Nitro dependency for calendar planning, deadline and fold/gap cases; duplicate snapshot and original-key retry, stale fence, cancellation/unknown recovery; qualified settings version, pending activation and cutover guard; Audit custody mismatch, procedure expiry, privacy/legal hold, notification acceptance without resolution, MQ duplicate and unknown checkpoint; Logging/Observability unavailable and partial quantities; Reporting stable snapshot and stale cursor; Booking and other owner task source replay. No tests or operational acceptance claimed.

## Client and server functions

The headless service exposes one composition operation returning versioned typed commands, queries, worker and contribution ports. Host binds declared handlers, durable resources, Clock, authority and configured policy; callers do not implement planning or execution logic. All operations below are asynchronous bounded request/receipt operations except pure descriptor validation and resource declarations. Execution and provider cutover are asynchronous, not held open in an HTTP request. Commands use an idempotency key (1–128 printable characters), expected record revision on mutations, and reason for control; resolve caller/scope server-side. Same key with different fingerprint conflicts. Authorise every receipt lookup and retry anew. Results are accepted with committed reference/revision/asOf, rejected with safe error, pending with operation ID and known stage, or unknown with operation ID and reconciliation guidance. A client disconnect never implies cancellation. See §4 for permission meanings. Paths are relative to the optional protected server API prefix `/api/scheduler`; all request bodies are JSON, maximum 64 KiB, no-store responses.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| previewSchedule | POST /preview | scheduler.schedule.read | Rule, window, policy → bounded slot preview |
| registerSchedule | POST /schedules | scheduler.schedule.create | Scope, key, handler, source, rule, policy → receipt |
| reviseSchedule | PATCH /schedules/:id | scheduler.schedule.update | Expected revision, changed rule/policy/source revision → receipt |
| listSchedules | GET /schedules | scheduler.schedule.read | Query → page of summaries |
| getSchedule | GET /schedules/:id | scheduler.schedule.read | ID → revision and qualified plan |
| pauseSchedule | POST /schedules/:id/pause | scheduler.schedule.control | Command → receipt |
| resumeSchedule | POST /schedules/:id/resume | scheduler.schedule.control | Command → receipt |
| retireSchedule | POST /schedules/:id/retire | scheduler.schedule.control | Command → receipt |
| runNow | POST /schedules/:id/run | scheduler.execution.trigger | Command → occurrence receipt |
| listOccurrences | GET /occurrences | scheduler.execution.read | Query → occurrence page |
| getOccurrence | GET /occurrences/:id | scheduler.execution.read | ID → occurrence and paged attempt references |
| listAttempts | GET /occurrences/:id/attempts | scheduler.execution.read | Query → attempts page |
| cancelOccurrence | POST /occurrences/:id/cancel | scheduler.execution.control | Command → receipt |
| reconcileOccurrence | POST /occurrences/:id/reconcile | scheduler.execution.recover | Command, safe evidence reference → receipt |
| redriveOccurrence | POST /occurrences/:id/redrive | scheduler.execution.recover | Command → receipt |
| listIncidents | GET /incidents | scheduler.incident.read | Query → incident page |
| getIncident | GET /incidents/:id | scheduler.incident.read | ID → incident and qualified alert state |
| acknowledgeIncident | POST /incidents/:id/acknowledge | scheduler.incident.control | Command → receipt |
| resolveIncident | POST /incidents/:id/resolve | scheduler.incident.control | Command, remedy evidence → receipt |
| getHealth | GET /health | scheduler.health.read | Scoped query → qualified readiness/backlog/limits |
| getEffectiveSettings | GET /settings | scheduler.settings.read | Scope → effective non-secret settings/revision |
| changeSettings | PATCH /settings | scheduler.settings.manage | Validated setting changes, expected effective revision → Configuration-backed receipt |
| getOperation | GET /operations/:id | Permission of original operation | ID → current qualified receipt |
| exportHistory | POST /exports | scheduler.history.export plus underlying read | Scope, filter, format → bounded authorised export or continuation |
| previewImport | POST /imports/preview | scheduler.schedule.create | Versioned definitions, explicit mapping → validation and diff |
| importSchedules | POST /imports | scheduler.schedule.create | Validated preview fingerprint, definitions → per-item receipts, paused registrations |
| requestDisposition | POST /retention | scheduler.retention.manage | Scope, cutoff, lawful constraint evidence, preview/commit mode → qualified receipt |
| requestCutover | POST /provider/cutover | scheduler.provider.manage | Approved provider reference, expected revision, action preview/apply/rollback, checkpoint reference for rollback → checkpointed operation |
| listSourceEvents | GET /events | scheduler.history.export plus underlying read | Query → retained safe events and sequence |
| registerContribution | none (trusted server composition) | scheduler.schedule.create for permitted service | ADR-0012 tasks plus owner binding context → per-item receipts |
| reconcileContributions | none (trusted server composition) | scheduler.schedule.control for permitted service | Complete trusted owner snapshot → differences and receipts |
| claimDue / renewClaim | none (worker only) | scheduler.worker.execute | Bound worker, scope, limits / current fence → claim envelope / receipt |
| reportAttempt | none (worker only) | scheduler.worker.execute | Attempt ID, fence, outcome/evidence → receipt |
| claimOutbox / recordHandoff | none (bound relay only) | scheduler.worker.relay | Bounded authorised relay claim / event and receipt → qualified checkpoint |
| readReportingSource | none (authorised source port) | scheduler.execution.read or scheduler.incident.read as appropriate | Scoped query → safe source records and provenance |

Query supports registration/owner/handler, state, planned/actual time half-open range, incident kind/severity, source reference where authorised, and sort by plannedAt, changedAt or ID with deterministic ID tie-breaker; page default 50, maximum 200. Text search matches authorised registration key/handler labels only; bounded 128 characters, no private payload search. Lists enforce row and field authority before filtering, totals or pagination. Bulk import at most 100 items (and 64 KiB); per-item outcomes, no implied atomic multi-resource success. No general-purpose bulk redrive. Export at most 1,000 records per chunk and 10 MiB, continuation under fresh permission. Worker envelope contains scope, owner, handler version, minimal validated payload/source, occurrence/attempt ID, fence, planned/actual instant, deadline, correlation and cancellation signal. Handler returns completed, not-eligible, retryable-failure, permanent-failure or unknown with safe source/evidence references; only owner establishes business outcome. A worker is never a browser endpoint.

HTTP maps success to 200/201, pending to 202 with operation reference, unknown to qualified 202 if durable operation is known, otherwise 503 with safe retry/reconciliation advice; malformed 400, unauthenticated 401, denied 403 or non-disclosing 404, stale/conflict 409, invalid domain input 422, rate limit 429, unavailable 503. Use RFC 9110 semantics and RFC 9457 safe problems; an HTTP code does not establish commitment. Typed and HTTP paths share the exact same authority, validation, procedural checks and lifecycle, including direct invocation. No public unauthenticated schedule API.


### Public TypeScript definitions

All definitions below are exported from `@nuxt-layers/scheduler/core` (server-only Node TypeScript, no Nuxt dependency). Records are immutable snapshots; types describe JSON interchange except callbacks, signals and host ports. All timestamps use UTC millisecond interchange; IDs and revisions follow §2.1. `Ref` is a Scheduler projection, not an assertion of authority.

```ts
export type ID = string
export type Instant = string
export type Revision = number
export type Scope = Readonly<{ installationId: ID } &
  ({ kind: 'installation'; tenantId?: never } |
   { kind: 'tenant'; tenantId: ID })>
export type Ref = Readonly<{ owner: string; type: string; id: ID; scope: Scope;
  revision?: string; accountId?: ID; organisationId?: ID; groupId?: ID; subjectId?: ID }>
export type Json = null | boolean | number | string | readonly Json[] | { readonly [key: string]: Json }
export type Payload = Readonly<Record<string, Json>>
export type Window = { start: Instant; end: Instant }
export type ScopeKind = Scope['kind']
export type ScheduleState = 'active'|'paused'|'retired'|'completed'
export type OccurrenceState = 'due'|'claimed'|'running'|'retry-wait'|'cancel-requested'|
  'unknown'|'quarantined'|'overdue'|'succeeded'|'skipped'|'cancelled'|'failed'
export type AttemptState = 'claimed'|'running'|'succeeded'|'rejected'|'failed'|'cancelled'|'unknown'
export type IncidentState = 'open'|'acknowledged'|'resolved'
export type IncidentKind = 'retry-exhausted'|'overdue'|'time-rule-intervention'|
  'uncertain-recovery'|'retention-held'|'binding-missing'|'provider-outage'|'outbox-exhausted'
export type Severity = 'warning'|'error'|'critical'
export type Rule = { kind: 'once'; dueAt: Instant } |
  { kind: 'interval'; everyMs: number; anchor: Instant } |
  { kind: 'calendar'; zone: string; localTime: string; anchorDate: string; step: number } &
  ({ frequency: 'daily'; weekdays?: never; monthDays?: never } |
   { frequency: 'weekly'; weekdays: readonly number[]; monthDays?: never } |
   { frequency: 'monthly'; monthDays: readonly (number|'last')[]; weekdays?: never }) |
  { kind: 'cron'; expression: string; zone: string }
export type ExecutionProvider = 'postgres'|'temporal'
export interface Policy {
  overlap: 'defer-one'|'parallel'; missedPolicy: 'skip'|'coalesce';
  dstGap: 'skip'|'shift-forward'; dstRepeat: 'earlier'|'later';
  maxConcurrentRegistration: number; maxAttempts: number; retryBaseMs: number;
  retryMaxMs: number; retryJitter: number; leaseMs: number; heartbeatMs: number;
  attemptTimeoutMs: number; manualEnabled: boolean
}
export interface Settings extends Omit<Policy,'manualEnabled'> {
  enabled: boolean; executionProvider: ExecutionProvider; timeZone: string;
  timeAssuranceMaxAgeMs: number; maxClockErrorMs: number;
  minIntervalMs: number; planningHorizonMs: number; scanBatch: number; scanIntervalMs: number;
  maxSchedulesPerTenant: number; maxSchedulesInstallation: number;
  maxConcurrentInstallation: number; maxConcurrentTenant: number;
  maxQueuedPerTenant: number; maxQueuedInstallation: number;
  alertRetryLimit: number; alertRetryMaxMs: number; outboxBatch: number; outboxRetryLimit: number;
  historyRetentionDays: number; receiptRetentionDays: number; eventRetentionDays: number;
  maxCommandsPerMinute: number; maxReadPerMinute: number;
  alertsEnabled: boolean; presentationEnabled: boolean; distributedEventsEnabled: boolean
}
export type Context = { scope: Scope; actor: Ref; purpose: string; correlationId: ID; deadline: Instant }
export type Command = { operationKey: string; expectedRevision?: Revision; reason?: string; evidence?: readonly Ref[] }
export type Control = Command & { expectedRevision: Revision; reason: string }
export type ErrorSuffix =
  'invalid-input'|'invalid-rule'|'invalid-zone'|'invalid-payload'|'unsupported-version'|
  'handler-unavailable'|'source-unavailable'|'clock-untrusted'|'settings-unavailable'|'store-unavailable'|'provider-unavailable'|
  'unauthenticated'|'denied'|'scope-invalid'|'assurance-required'|'procedure-required'|'not-found'|
  'stale-revision'|'key-conflict'|'overlap-conflict'|'invalid-state'|'fence-stale'|'cutover-conflict'|
  'limit-exceeded'|'rate-limited'|'deadline-elapsed'|'source-ineligible'|'attempt-failed'|'attempt-timeout'|
  'outcome-unknown'|'retry-exhausted'|'audit-unavailable'|'alert-unavailable'|'handoff-unknown'|
  'retention-held'|'import-invalid'|'export-limit'|'unexpected'
export type ErrorCode = `scheduler.${ErrorSuffix}`
export type Failure = { code: ErrorCode; messageKey: ErrorCode;
  retry: 'no'|'conditional'|'unknown'; correlationId: ID;
  parameters?: { field?: string; limit?: number; retryAfterSeconds?: number; operationRef?: ID } }
export type CommandResult<T> =
  { status: 'accepted'; operationId: ID; value: T; receipt: Ref; revision: Revision; asOf: Instant } |
  { status: 'rejected'; error: Failure } |
  { status: 'pending'|'unknown'; operationId: ID; stage: string; error?: Failure }
export type QueryResult<T> =
  { status: 'verified'; value: T; asOf: Instant; scope: Scope; completeness: 'complete'|'partial'; revision: Revision } |
  { status: 'refused'|'unknown'|'unavailable'; error: Failure }
export type Page<T> = { items: readonly T[]; cursor?: string; asOf: Instant;
  completeness: 'complete'|'partial'; total?: number }
export type Query = { registrationId?: ID; owner?: string; handler?: string;
  state?: ScheduleState|OccurrenceState|AttemptState|IncidentState; planned?: Window; actual?: Window;
  incidentKind?: IncidentKind; severity?: Severity; source?: Ref; search?: string;
  sort?: 'plannedAt'|'changedAt'|'id'; direction?: 'asc'|'desc'; cursor?: string; limit?: number }
export interface Definition {
  owner: string; registrationKey: string; handlerName: string; handlerVersion: Revision;
  sourceRef: Ref; payload: Payload; rule: Rule; start: Instant; end?: Instant; deadline?: Instant;
  policy: Partial<Policy>; overdueHandling?: 'review'
}
export type ScheduleRevision = Definition & { revision: Revision; policy: Policy;
  actorRef: Ref; createdAt: Instant; reason: string; configRevision: Revision }
export interface Schedule {
  registrationId: ID; scope: Scope; owner: string; registrationKey: string; state: ScheduleState;
  activeRevision: Revision; nextDue?: Instant; changedAt: Instant; definition: ScheduleRevision
}
export type ScheduleDetail = Schedule & { revisions: Page<ScheduleRevision> }
export interface Occurrence {
  occurrenceId: ID; registrationId: ID; revision: Revision; recordRevision: Revision;
  slotKey: string; plannedAt: Instant; deadline?: Instant; state: OccurrenceState;
  eligibleAt: Instant; createdAt: Instant; closedAt?: Instant; reasonCode?: ErrorCode;
  catchUpRange?: Window
}
export interface Attempt {
  attemptId: ID; occurrenceId: ID; ordinal: number; revision: Revision; workerRef: ID;
  leaseUntil: Instant; startedAt: Instant; endedAt?: Instant; state: AttemptState;
  outcomeCode?: ErrorCode; sourceOutcomeRef?: Ref; evidenceRef?: Ref; retryAt?: Instant;
  correlationId: ID; causationId?: ID
}
export type AlertState = { deliveryKey: string; revision: Revision;
  status: 'pending'|'accepted'|'rejected'|'unknown'|'unavailable'; receiptRef?: Ref; nextRetry?: Instant }
export interface Incident {
  incidentId: ID; scope: Scope; registrationId: ID; occurrenceId?: ID; revision: Revision;
  kind: IncidentKind; severity: Severity; state: IncidentState; openedAt: Instant; updatedAt: Instant;
  resolution?: Ref; remedyPermission: Permission; suggestedAction: string; deadline?: Instant;
  alert: AlertState
}
export interface Slot { slotKey: string; plannedAt?: Instant; localSlot?: string; zone?: string;
  ruleProvenance?: string; status: 'planned'|'skipped'; reasonCode?: ErrorCode }
export type Preview = { slots: readonly Slot[]; policy: Policy; configRevision: Revision; truncated: boolean }
export type Receipt = { scope: Scope; callerRef: Ref; operation: string; key: string;
  operationId: ID; fingerprint: string; resourceRef?: Ref; state: 'accepted'|'rejected'|'pending'|'unknown';
  resultRef?: Ref; recordedAt: Instant; auditRef?: Ref; revision: Revision }
export interface Invocation {
  scope: Scope; owner: string; handlerVersion: Revision; source: Ref; payload: Payload;
  occurrenceId: ID; attemptId: ID; fence: string; plannedAt: Instant; actualAt: Instant;
  deadline: Instant; correlationId: ID; signal: AbortSignal
}
export type HandlerResult = { status: 'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown';
  sourceOutcomeRef?: Ref; evidence?: Ref; code?: string }
export type SourceCheck = { status: 'eligible'|'ineligible'|'unknown'|'unavailable'; evidence?: Ref }
export type Reconciliation = { status: 'effect-absent'|'effect-confirmed'|'safe-repeat'|'unknown'; evidence?: Ref }
export type Handler = (invocation: Invocation) => Promise<HandlerResult>
export interface HandlerDeclaration {
  owner: string; name: string; contractVersion: Revision; allowedScopes: readonly ScopeKind[];
  payloadSchema: Payload; validatePayload(payload: Payload): boolean;
  sourceCheck(invocation: Invocation): Promise<SourceCheck>; execution: Handler;
  reconciliation?(invocation: Invocation): Promise<Reconciliation>;
  replaySafety: 'idempotent'|'evidence-required'; timeout: number; cancellationSupport: boolean
}
export type Task<C = Context, R = unknown> = { name: string; every: number|string; run(caller: C): R|Promise<R> }
export type Contribution<C = Context, R = unknown> = { owner: string; tasks: readonly Task<C,R>[]; bindings: readonly HandlerDeclaration[];
  resolveTaskCaller(invocation: Invocation): Promise<C>; classifyTaskResult(result: R): HandlerResult;
  scope: Scope; snapshotRevision: Revision; zone?: string }
export type ContributionResult = { name: string; result: CommandResult<Ref> }
export type Claim = { disposition: 'claimed'; invocation: Omit<Invocation,'signal'>; leaseUntil: Instant;
  registrationId: ID; recordRevision: Revision; attemptRevision: Revision } |
  { disposition: 'deferred'|'skipped'|'unavailable'; code?: ErrorCode }
export type ClaimIdentity = { occurrenceId: ID; attemptId: ID; fence: string; expectedRevision: Revision }
export type EventSuffix =
 'registration.created'|'registration.revised'|'registration.paused'|'registration.resumed'|'registration.retired'|
 'occurrence.due'|'occurrence.skipped'|'occurrence.overdue'|'occurrence.cancel-requested'|'occurrence.cancelled'|
 'occurrence.completed'|'attempt.claimed'|'attempt.started'|'attempt.completed'|'attempt.failed'|'attempt.unknown'|
 'occurrence.retry-planned'|'occurrence.quarantined'|'occurrence.reconciled'|'occurrence.redriven'|
 'incident.opened'|'incident.acknowledged'|'incident.resolved'|'alert.handoff-changed'|'policy.activated'|
 'provider.cutover'|'retention.disposed'
export type LifecycleEvent = { eventId: ID; scope: Scope; resourceRef: Ref; sequence: number;
  type: `scheduler.${EventSuffix}`; schemaVersion: 1; committedAt: Instant;
  correlationId: ID; causationId?: ID; data: { state?: string; reasonCode?: ErrorCode;
    registrationId?: ID; occurrenceId?: ID; attemptId?: ID; incidentId?: ID } }
export type OutboxClaim = { event: LifecycleEvent; destination: string; fence: string; attemptCount: number }
export type Handoff = { eventId: ID; destination: string; fence: string;
  state: 'accepted'|'unknown'|'quarantined'|'pending'; receiptRef?: Ref; nextRetry?: Instant }
export type Health = { scope: Scope; asOf: Instant; state: 'ready'|'degraded'|'unavailable'|'draining';
  ports: readonly { name: string; state: 'ready'|'unavailable'|'not-selected' }[];
  configRevision: Revision; provider: ExecutionProvider; clockObservedAt?: Instant;
  backlog?: number; oldestDueAgeMs?: number; limits: Settings; completeness: 'complete'|'partial'|'unavailable' }
export type EffectiveSettings = { settings: Settings; revision: Revision; asOf: Instant; sourceRevision?: string; validUntil?: Instant; evidenceRef?: Ref }
export type HistoryFormat = 'json'|'csv'
export type HistoryRequest = { filter: Query; format: HistoryFormat; cursor?: string; includePayload?: boolean }
export type HistoryChunk = { schemaVersion: 1; format: HistoryFormat; content: string; cursor?: string;
  count: number; asOf: Instant; completeness: 'complete'|'partial' }
export type ImportRequest = { schemaVersion: 1; definitions: readonly Definition[];
  handlerMapping: Readonly<Record<string,string>>; scope: Scope }
export type ImportPreview = { fingerprint: string; items: readonly { index: number; valid: boolean;
  mappedDefinition?: Definition; error?: Failure }[] }
export type Disposition = { cutoff: Instant; constraints: readonly Ref[]; mode: 'preview'|'commit'; command: Command }
export type Cutover = { provider: ExecutionProvider; providerRef: Ref; action: 'preview'|'apply'|'rollback';
  checkpoint?: Ref; command: Control }
export type ReportingQuery = { period: Window; query: Query; groupBy: 'owner'|'handler'|'scope'|'period' }
export type Measure = { name: string; value: number|null; unit: 'count'|'ms'; numerator?: number;
  denominator?: number; percentile?: number; period: Window; asOf: Instant;
  coverage: 'complete'|'partial'|'unavailable'; sourceRevision: Revision; group: string }
export type ReportingSource = { measures: readonly Measure[]; occurrences: Page<Occurrence>; incidents: Page<Incident> }
export type Permission = `scheduler.${'schedule.read'|'schedule.create'|'schedule.update'|'schedule.control'|
  'execution.read'|'execution.trigger'|'execution.control'|'execution.recover'|'incident.read'|'incident.control'|
  'health.read'|'settings.read'|'settings.manage'|'history.export'|'retention.manage'|'provider.manage'|
  'worker.execute'|'worker.relay'}`
```

For calendar rules the union intersection binds only the calendar alternative. Cron is exposed for the supported legacy grammar, never a general parser. All numeric quantities are finite safe integers unless jitter or a reported statistic is fractional. A schedule definition's policy is an override; effective policy is returned after validation. Mutable resource expected revisions are the record revision, not the immutable schedule revision on an occurrence. JSON payload schema is a bounded deployment-supplied versioned JSON object with a trusted synchronous validator; the validator never grants authority. Opaque output IDs, cursor and fence are not credentials. Fence is visible only to current trusted worker, not queries.

```ts
export interface SchedulerService {
  previewSchedule(c: Context, input: { definition: Definition; window: Window }): Promise<QueryResult<Preview>>
  registerSchedule(c: Context, input: { definition: Definition; command: Command }): Promise<CommandResult<Ref>>
  reviseSchedule(c: Context, input: { id: ID; definition: Definition; cutover: Instant; command: Control }): Promise<CommandResult<Ref>>
  listSchedules(c: Context, query: Query): Promise<QueryResult<Page<Schedule>>>
  getSchedule(c: Context, input: { id: ID; revisions?: Query }): Promise<QueryResult<ScheduleDetail>>
  pauseSchedule(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  resumeSchedule(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  retireSchedule(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  runNow(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  listOccurrences(c: Context, query: Query): Promise<QueryResult<Page<Occurrence>>>
  getOccurrence(c: Context, input: { occurrenceId: ID; attempts?: Query }): Promise<QueryResult<Occurrence & { attempts: Page<Attempt> }>>
  listAttempts(c: Context, input: { occurrenceId: ID; query: Query }): Promise<QueryResult<Page<Attempt>>>
  cancelOccurrence(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  reconcileOccurrence(c: Context, input: { id: ID; command: Control; evidence: Ref }): Promise<CommandResult<Ref>>
  redriveOccurrence(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  listIncidents(c: Context, query: Query): Promise<QueryResult<Page<Incident>>>
  getIncident(c: Context, input: { id: ID }): Promise<QueryResult<Incident>>
  acknowledgeIncident(c: Context, input: { id: ID; command: Control }): Promise<CommandResult<Ref>>
  resolveIncident(c: Context, input: { id: ID; command: Control; evidence: Ref }): Promise<CommandResult<Ref>>
  getHealth(c: Context): Promise<QueryResult<Health>>
  getEffectiveSettings(c: Context): Promise<QueryResult<EffectiveSettings>>
  changeSettings(c: Context, input: { changes: Partial<Settings>; command: Control }): Promise<CommandResult<Ref>>
  getOperation(c: Context, input: { id: ID }): Promise<QueryResult<Receipt>>
  exportHistory(c: Context, input: HistoryRequest): Promise<QueryResult<HistoryChunk>>
  previewImport(c: Context, input: ImportRequest): Promise<QueryResult<ImportPreview>>
  importSchedules(c: Context, input: ImportRequest & { fingerprint: string; command: Command }):
    Promise<CommandResult<readonly { index: number; result: CommandResult<Ref> }[]>>
  requestDisposition(c: Context, input: Disposition): Promise<CommandResult<Ref>>
  requestCutover(c: Context, input: Cutover): Promise<CommandResult<Ref>>
  listSourceEvents(c: Context, query: Query): Promise<QueryResult<Page<LifecycleEvent>>>
  registerContribution<C,R>(c: Context, input: Contribution<C,R>): Promise<CommandResult<readonly ContributionResult[]>>
  reconcileContributions<C,R>(c: Context, input: Contribution<C,R>): Promise<CommandResult<readonly ContributionResult[]>>
  readReportingSource(c: Context, query: ReportingQuery): Promise<QueryResult<ReportingSource>>
}
export interface WorkerPort {
  claimDue(c: Context, input: { limit: number }): Promise<QueryResult<readonly Claim[]>>
  renewClaim(c: Context, input: ClaimIdentity): Promise<CommandResult<{ leaseUntil: Instant; revision: Revision }>>
  reportAttempt(c: Context, input: ClaimIdentity & { outcome: HandlerResult }): Promise<CommandResult<Ref>>
}
export interface RelayPort {
  claimOutbox(c: Context, input: { destination: string; limit: number }): Promise<QueryResult<readonly OutboxClaim[]>>
  recordHandoff(c: Context, input: Handoff): Promise<CommandResult<Ref>>
}
```

Service and worker authority is independently resolved at invocation, not obtained merely by constructing Context. Worker start/renew/run, recovery and relay use the same durable transition rules. WorkerPort claims bind a trusted worker Ref from authority resolution; callers may not nominate another worker. The Scheduler implements invocation and source-check orchestration; the host must not implement a task execution loop. Receiver acknowledgement is not source completion. A returned unknown/pending operation is polled by original ID, not submitted under a new key.

### HTTP wire contract

The preceding operation table is exhaustive. For each path dispatch to the same-named typed operation, using verified server Context. For GET, query fields are an optional single `q` parameter containing URL-encoded UTF-8 JSON of the typed query (no body); nested query fields use the corresponding named input property. For POST/PATCH the JSON body is the operation input excluding the path ID and Context. Path `:id` maps to `id` or `occurrenceId` exactly as named by the signature; conflicting body or query identity is rejected. No caller, worker binding, scope authority, fence or AbortSignal is accepted from HTTP. Verified active scope is resolved from IAM; the scope in an import definition must match it. GET health/settings require no query; GET operation/incident has only path ID. All returned values are the JSON command/query union, except rejection uses RFC 9457 problem with `type: 'about:blank'`, safe title, numeric status, code, messageKey, correlationId and optional authorised operationId/retryAfterSeconds. HTTP errors never include provider messages. 201 only for newly committed registration, 200 for other accepted/verified results, 202 pending or durable unknown. Retry-After in seconds for qualified throttling. No route permits generic invocation. The optional HTTP and GUI surfaces use the exact same service and resource checks.

### Presentation exports

The optional /nuxt server entry exports the following one-call integration (the layer declaration is the default Nuxt layer configuration, and NitroApp is the host framework's public type). On successful initialisation the layer exposes the protected HTTP surface and attaches shutdown; when HTTP is disabled it exposes no routes. Headless consumption uses only createScheduler instead.

```ts
import type { NitroApp } from 'nitropack/types'
export type NuxtOptions = { http?: boolean; presentation?: boolean; routeBase?: string }
export declare function composeSchedulerNuxt<E>(app: NitroApp, host: SchedulerHost<E>, options?: NuxtOptions): Promise<SchedulerRuntime<E>>
``` 

```ts
export type WorkspaceProps = { routeBase?: string; initialView?: 'overview'|'schedules'|'executions'|'incidents'|'settings'|'history';
  registrationId?: ID; occurrenceId?: ID; incidentId?: ID }
export type WorkspaceEvents = { navigate: [path: string]; operation: [operationId: ID]; refresh: [] }
export type WorkspaceSlots = { default?: (props: { title: string }) => unknown }
```

The optional Nuxt layer registers `SchedulerWorkspace` using these props, emits and optional heading slot. It resolves scope, capability and service from the bound server integration; no identity props or raw worker/service credentials in client code. The slot cannot replace required actions, status, or authority checks. Routes below are supplied by the same workspace; host only supplies route base, navigation, theme and optional validated copy overrides. There is no public browser worker or separate client-side business logic.


### Booking compatibility facet

```ts
export declare namespace BookingContract {
  export type ID = string
  export type Instant = string // canonical UTC
  export type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
  export type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
  export type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
  export type Interval = { start: Instant; end: Instant }
  export type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
    | { status: 'refused'|'unknown'|'unavailable'; code: string }
  export type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
    | { status: 'rejected'; code: string }
    | { status: 'pending'|'unknown'; operation: Ref; code?: string }
  export type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
  export type Schedule = { key: string; owner: string; handler: string; handlerVersion: number; source: Ref;
    startsAt: Instant; endsAt?: Instant; elapsedIntervalMs: number; policy: Ref }
  export type Invocation = { scope: Scope; owner: string; handlerVersion: number; source: Ref; occurrenceId: ID; attemptId: ID;
    fence: string; plannedAt: Instant; actualAt: Instant; deadline: Instant; correlationId?: ID; signal: AbortSignal }
  export type HandlerResult = { status: 'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown'; evidence?: Ref; code?: string }
  export type Handler = (invocation: Invocation) => Promise<HandlerResult>
  export interface BookingSchedulerFacet {
    registerSchedule(c: Context, input: { schedule: Schedule; command: Command }): Promise<CommandResult<Ref>>
    getOccurrence(c: Context, input: { occurrenceId: ID }): Promise<QueryResult<{ occurrenceId: ID; plannedAt: Instant; status: string; source?: Ref }>>
  }
}
export type BookingSchedulerFacet = BookingContract.BookingSchedulerFacet
```



These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

#### Due-work semantics



Trusted composition binds declared versioned handler; registration requires scheduler.schedule.create and scoped source authority. Scheduler owns due timing and occurrence/fencing, not Booking expiry, occupancy or capacity. Booking's elapsed 60-second default task maps to schedule with positive interval; no early execution, overlapping valid fence or duplicated logical occurrence. Worker uses current trusted scope and deadline, invokes Booking's own bounded processDue; technical completed only after actual qualified handler outcome, never claims reservation effect. Cancellation signals bound work, not source rollback. Retry only same occurrence and independently reconcile source unknown; expired attempt cannot commit scheduler completion. Without scheduler, authorised host invokes same Booking task. Verify delayed/duplicate/expired lease, restart, absent handler and revoked source.

Task contributions preserve name/every/run; the source owner supplies its verified caller projection and qualified result classification as part of trusted handler declaration, never a host-written business adapter. A void or unrecognised outcome is unknown unless owner evidence establishes technical completion. The Booking compatibility type declarations above are retained as their own namespace to avoid redefining general Scheduler scope and command results. Export `BookingSchedulerFacet` as the alias of `BookingContract.BookingSchedulerFacet`. The runtime's booking facet adapts the original exact Booking registration shape to the general registerSchedule: tenant scope and ownerGroupId become verified tenant scope plus group qualifier; elapsedIntervalMs becomes interval with startsAt anchor; source/policy refs are validated, endsAt exclusive; operationKey and expectedRevision are preserved. String revision is the opaque decimal encoding of the Scheduler revision, never parsed as authority. Committed general result maps to committed Booking result; pending/unknown retain operation identity; rejection uses its safe code. Booking getOccurrence returns the qualified subset only; no omission of certainty or deadline. No new key on retry. The trusted source handler receives the original Booking Invocation (the general payload is not forwarded to the legacy facet). The adapter owns mappings, not Booking business effects.

## Permissions

The IAM suite establishes current principal, membership, active context, service identity, authentication assurance and resource decision through trusted public ports. Scheduler enforces its own invariants on top. No direct dependency on private IAM tables, self-minted grants or copied membership. Account, organisation and group parentage and installation administrator status convey no implicit tenant access. Publicly visible domain objects may have internal schedules but no public execution metadata. Personal schedules remain tenant-scoped and source-authorised; an account can select an active tenant only through trusted IAM. Cross-tenant oversight requires explicit scoped grants and separate query decisions, never wildcard inheritance. Installation-wide technical jobs use a dedicated installation scope and service authority; they cannot inspect tenant payloads by default. Domain 1 operators manage provider resources, not tenant business controls; Domain 2 administrators operate installation controls; Domain 3 users/admins act within granted tenant scope. An installation is never shared with another installation's workers, IDs, state or credentials.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| scheduler.schedule.read/create/update/control | Preview, read, register, revise, pause/resume/retire | Registration or allowed owner/handler in current scope | Separate grants for each literal suffix; source owner check and expected revision on mutations |
| scheduler.execution.read/trigger/control/recover | Inspect, manual run, cancel, reconcile/redrive | Occurrence or permitted registration | Separate grants; revalidate source and reason; recover requires elevated assurance and evidence |
| scheduler.incident.read/control | Inspect, acknowledge/resolve | Scoped incident and exact remedy | Separate grants; acknowledgement never resolution; reason and evidence |
| scheduler.health.read | Qualified scoped readiness and metrics | Tenant or installation scope | No raw infrastructure credentials |
| scheduler.settings.read/manage | Inspect/change effective policy | Authorised setting scope | Separate grants; Configuration owns effective revision, elevated change authority |
| scheduler.history.export | Export or replay safe source information | Scoped records/events | Underlying read permission and applicable disclosure constraint; export audited |
| scheduler.retention.manage | Preview/commit lawful disposition | Scoped records and holds | Elevated assurance, approved constraint and required procedure |
| scheduler.provider.manage | Pause/cutover/rollback provider | Installation technical execution binding | Domain 2 expressly delegated; Domain 1 provisions; required approved procedure |
| scheduler.worker.execute/relay | Claim, renew, report or handoff | Bound service identity, handler and scope | No human session substitution, separate worker/relay grant |

Require current authentication and resource authority on every operation and before execution, including recovery, deep links, exports and callbacks; service principals use bounded workload credentials, not saved user sessions. Privileged human recovery, policy/retention/provider changes require phishing-resistant step-up and fresh authentication under IAM policy (maximum 10 minutes since qualifying authentication for these operations, stricter policy wins). Apply required Workflow/Policy procedure completion through verified owner evidence before action; no direct API bypass. A scheduled user-originated request retains only reference to authorised intent; the source checks current eligibility, delegation, expiry and revocation at execution. If authority cannot be established, refuse new protected effects, preserve safe evidence and expose qualified unavailable status.

Minimise payload and references, prohibit credentials/secrets and unnecessary personal details. Enforce encrypted transport, protected storage/backups, scoped runtime identities, bounded inputs/outputs, per-scope quotas and rate limits, no arbitrary execution or SSRF, no secret/stack/private path disclosure. Restrict diagnostics separately from operational data, and redact exports. Respect UK GDPR/Data Protection Act 2018 where applicable, as amended; Privacy and Legal Compliance determine qualified disclosure, lawful retention and holds. Applicable OWASP ASVS 5 L2 minimum, L3 for critical controls under Security Standard; use reviewed resources, approved toolchain and licence requirements. No certification claim.

Retention defaults in §5 apply only within qualified policy, evidential floors and holds. Do not dispose unknown, active or quarantined state, open incidents, outstanding outbox/evidence, or records needed for idempotency. On expiry remove permitted payloads and history, preserve minimal tombstone/identity until replay horizon and required evidence expire. Source erasure/restriction propagates through authorised references; no unauthorised bulk access or retention extension. Report accepted/pending/refused/held disposition with evidence and scope; protect backups under host policy, reapply lawful restrictions on restore. No privacy operation overrides lawful hold; no indefinite retention invented as a default.

## Screens

Optional administrative workspace is supplied by Scheduler and independently embeddable; host owns navigation, branding and activation. Default route prefix /scheduler, host configurable. Each screen resolves current scope, permissions and qualified state before displaying data; protected actions share §3 operations. All tables use accessible pagination/filtering; reset scope-bound state on tenant switch or logout. Loading, empty, partial/stale, unavailable, denied, validation and unknown-outcome states have explicit accessible feedback and correction paths. Never optimistically show success for pending/unknown. Use Theme Manager semantic tokens, shared UI, keyboard/touch, focus restoration, visible labels, announced status and errors, responsive layouts, WCAG 2.2 AA (including relevant accessible help). No colour-only states. Optional GUI absence does not affect headless functionality.

| Screen / route | Presentation and interaction | Public operations | Permissions / help |
|---|---|---|---|
| Overview /scheduler | Qualified due/overdue/backlog, execution and incident counts, readiness, freshness; navigate to filtered lists | getHealth, listSchedules, listIncidents | health/read grants per card; scheduler.overview |
| Schedules /scheduler/schedules | Search/filter owner, handler, state, next due; create/edit validated rule, preview zone/DST and policy, pause/resume/retire with reason and revision conflict feedback | list/get/register/revise/preview/pause/resume/retire | schedule grants per field/action; scheduler.schedules |
| Schedule detail /scheduler/schedules/:id | Revision, source reference, next plan, rule history, related executions; manual trigger when eligible | getSchedule, listOccurrences, runNow | schedule.read and execution grants; scheduler.schedule-detail |
| Executions /scheduler/executions and /scheduler/executions/:id | Planned/actual instants, technical state, attempt timeline and safe source evidence; cancel/reconcile/redrive with confirmation and uncertain-state guidance | list/getOccurrences, listAttempts, cancel/reconcile/redrive | execution grants; scheduler.executions |
| Action required /scheduler/incidents and /scheduler/incidents/:id | Severity, remedy, alert handoff, age, scope and evidence; acknowledge separately from resolution; link exact permitted remedy | list/getIncident, acknowledge/resolve, getOperation | incident grants plus remedy grant; scheduler.incidents |
| Settings /scheduler/settings | Effective revision, settings, caps, policy validation, provider readiness, retention preview and cutover/rollback status; elevated changes with procedure | get/changeSettings, requestDisposition/Cutover, getOperation | settings/retention/provider grants; scheduler.settings |
| Exchange /scheduler/history | Authorised export with filters, import mapping and preview, per-item result; no payload disclosure by default | exportHistory, previewImport, importSchedules, listSourceEvents | export/read/create grants; scheduler.history |

Help resources in `help/` are mandatory for the supported workspace and operational consumer guidance, even when optional Help presentation is absent. Stable contexts above identify source-owned guidance: overview/readiness; recurrence/preview/DST and missed work; registration, revision and scope; execution states, cancellation, idempotency and recovery; incident remedies and alert delivery; settings, retention/holds, provider migration; history export/import; error correction for every source error. Each topic is restricted to the audience and remedy permission of its screen/action; developer documentation covers headless composition, task declaration, worker/source checks, receipts, ports, event/error/permission vocabulary, limits and provider recovery. Root CONTRACT.md must be sufficient without private source or undocumented setup. Source owns release-compatible content and resource contributions under ADR-0011/ADR-0022; host Help discovers authorised contributions. No protected help enters public bundles.

Native `i18n/` owns initial en-GB catalogue and stable namespace `scheduler`. Families: scheduler.screen.<screen>.title/description; scheduler.field.<field>.label/hint; scheduler.action.<operation>.label/confirm/success/pending; scheduler.state.<state>; scheduler.rule.<kind>; scheduler.policy.<value>; scheduler.incident.<kind>; scheduler.severity.<value>; scheduler.feedback.loading/empty/partial/stale/unavailable/denied/unknown; scheduler.<error-suffix> and help topic titles. Families cover every screen, field, state, action and error defined here, including accessible announcements and corrective guidance. Approved parameters: safe field label, count/limit integer, retryAfterSeconds integer, instant/duration through Clock, permitted opaque reference; no arbitrary exception text or HTML. Use BCP 47, CLDR/ECMA-402, viewer locale and time zone for display while preserving schedule zone and UTC facts; deterministic source en-GB fallback and validated host overrides; support RTL and plural semantics. No translated executable rule or source record; source content translation is outside scope. Apply the reviewed ISO 8601-1, RFC 3339, RFC 9557 and IANA temporal references through Clock; RFC 5545 informs recurrence vocabulary, not full compatibility. Apply RFC 9562 via UUID Generator, applicable reviewed security/continuity references and the platform standards; no additional compliance certification.

## Headless surface

The same typed APIs, scope and source checks, state transitions, permission and operational guarantees apply without Nuxt. Optional HTTP, UI, distributed event publication and delivery do not change core execution. Native scoped queries, evidence and incident queues remain available when optional subscribers fail. Never invent a fallback authority. Configuration-owned change, protected disclosure, and provider-specific calendar work are held when their required binding is unavailable.

## You will hit this

No early execution, exactly-once physical effect, or guaranteed cancellation. Names are stable, source revision and owner source checks are mandatory; retry shares occurrence identity, not attempt identity. Clock evidence expires. Default time zone UTC; default interval 60 seconds minimum. Calendar gaps skip and overlaps resolve earlier unless explicit valid policy; no unlimited cron. No silent provider switching or in-memory operation on database loss. Unknown effects and audit custody hold affected controls. Protected direct HTTP calls cannot bypass step-up or mandated procedure. For quotas, formats and precise semantics see the following normative clauses. The headings retain conceptual design section numbers so references such as §2 and §5 identify the corresponding clauses in this contract.

## 2. Functional design and information

### 2.1 Common types and owned models

Use Clock canonical instants (UTC RFC 3339 interchange, millisecond precision), positive elapsed durations in milliseconds and ISO Gregorian civil calendar values with IANA zone identifiers. A scope is an installation-local discriminated value: `installation` (no tenant) or `tenant` (required tenantId). A resource reference consists of owner artefact ID, opaque source ID and, where applicable, source revision (required whenever the source owns a mutable revision); optional account, organisation, group or subject references qualify the resource within that tenant, never grant rights. Source IDs are opaque strings of 1–128 characters, not user-entered display names. All owned record IDs are opaque UUIDs, except deterministic occurrence keys; versions are positive monotonically increasing integers. Stable artefact and handler names use lower-case namespaced identifiers (maximum 128 characters). References to external authority are validated through trusted ports, not foreign writes or joins. Unless marked optional, fields are required and singular. Times and committed history are immutable; corrections append new evidence. The logical schema is `scheduler`; private physical representation is implementation-owned.

| Model / field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Handler declaration: owner, name, contractVersion | Identifier, version | 1 each | Trusted deployment declaration; unique owner/name; code binding never persisted as executable content |
| Handler: allowedScopes, payloadSchema, sourceCheck, execution, reconciliation | Scope kinds, versioned bounded value schema, public callbacks | 1 each; reconciliation optional for handlers that prove absence otherwise | Owner supplies source eligibility and technical outcome contracts; worker must use a compatible binding |
| Handler: replaySafety, timeout, cancellationSupport | enum (idempotent, evidence-required), duration, boolean | 1 each | Idempotency covers effects, not just delivery; no unsafe override |
| Schedule: registrationId, scope, owner, registrationKey | ID, scope, artefact ID, string | 1 each | Unique scope/owner/key; immutable ownership |
| Schedule revision: revision, handlerName/version, sourceRef, payload | version, handler reference, source reference, JSON object | 1 each | Immutable snapshot; payload maximum 16 KiB canonical UTF-8; only schema-approved minimal non-secret values or references |
| Revision: rule, start, end, deadline, policy | Rule, instant, instant, instant, effective policy | rule/start/policy required; end/deadline optional | End exclusive; deadline is latest permissible start, never a domain extension; policy includes overlap, catch-up, retry, timeout |
| Revision: actorRef, createdAt, reason, configRevision | opaque actor, instant, safe string, version | 1 each | Reason 1–500 characters for control; use stable system reason for declarative contributions |
| Schedule: state, activeRevision, nextDue, changedAt | enum, revision, instant, instant | nextDue optional | State active/paused/retired/completed; nextDue is a qualified derived hint |
| Occurrence: occurrenceId, registrationId, revision, slotKey, plannedAt, deadline | ID, ID, version, string, instant, instant | deadline optional | Unique registration and logical slot; immutable source revision and interpretation; retries share occurrence identity |
| Occurrence: state, eligibleAt, createdAt, closedAt, reasonCode, catchUpRange | enum, instant, instant, instant, code, half-open interval | closedAt/reasonCode/catchUpRange optional | State rules below; range only for coalesced work; no payload duplication |
| Attempt: attemptId, occurrenceId, ordinal, workerRef, fence, leaseUntil, startedAt, endedAt | IDs, integer, opaque ID, monotone token, instants | endedAt optional | Unique occurrence/ordinal; only current fence can commit; lease changes recorded; no bearer token in public views |
| Attempt: state, outcomeCode, sourceOutcomeRef, evidenceRef, retryAt, correlationId, causationId | enum, code, opaque references, instant, IDs | state/correlation required; others optional | Technical outcome; source reference only when supplied by owner; retry time qualified |
| Incident: incidentId, scope, registrationId, occurrenceId, kind, severity, state, openedAt, updatedAt, resolution | ID, scope, IDs, enum, enum, enum, instants, evidence reference | occurrence optional for schedule-wide condition; resolution optional | Unique open condition key; severity warning/error/critical; state open/acknowledged/resolved; acknowledgement is not resolution |
| Alert handoff: incidentId, deliveryKey, revision, status, receiptRef, nextRetry | ID, opaque key, version, enum, reference, instant | receiptRef/nextRetry optional | pending/accepted/rejected/unknown/unavailable; accepted is qualified Notifications intake, not delivery |
| Command receipt: scope, callerRef, operation, key, fingerprint, resourceRef, state, resultRef, recordedAt, auditRef | scope, ID, enum, string, digest, reference, enum, reference, instant, reference | resource/result/audit optional until known | Unique scope/caller/operation/key; accepted/rejected/pending/unknown; protected from replay outside current authority |
| Lifecycle event: eventId, scope, resourceRef, sequence, type, schemaVersion, committedAt, correlationId, causationId, safe data | ID, scope, reference, integer, identifier, version, instant, IDs, bounded object | causation optional | Immutable source event, sequence monotonic per registration or incident, payload minimised |
| Outbox checkpoint: eventId, destination, state, attemptCount, nextRetry, receiptRef | ID, identifier, enum, integer, instant, reference | nextRetry/receiptRef optional | pending/in-flight/accepted/unknown/quarantined; one checkpoint per destination, never implies downstream business completion |

One registration has one or more revisions and zero or more occurrences. Each occurrence belongs to exactly one immutable revision and has zero or more attempts; at most one current claim. Incidents can reference either one occurrence or its registration; multiple incident types may coexist. References survive retirement until permitted disposal; deleting one record must not orphan required evidence. A trusted deployment binding is not a grant to arbitrary tenants. These records are restricted operational information; payload, actor and source references may contain personal information and are not included in general diagnostics or public discovery.

### 2.2 Rule semantics and planning

| Rule kind | Required inputs | Behaviour |
|---|---|---|
| Once | dueAt instant | One logical slot; past due creation requires explicit overdue handling and source review |
| Interval | positive everyMs, anchor instant | Elapsed instants anchor + n × everyMs, n ≥ 0; no cumulative drift; minimum interval in §5 |
| Calendar | zone, local time to seconds, frequency (daily/weekly/monthly), positive step, local anchor date; weekly weekdays or monthly days as applicable | Generate ISO civil dates from anchor; weekday ISO 1–7, month day 1–31 or `last` (the final day of each month); invalid numbered dates skipped, never clamped; rule alternatives mutually exclusive; start/end restrict eligible instants |

Calendar step is 1–366, weekly day set 1–7 entries and monthly day set 1–31 entries, each a day number or `last`; duplicate entries rejected, and a slot that `last` and a number both select occurs once. Clock resolves candidate instants through the independent Node-only provenance target; no Nitro request or runtime metadata fabrication. Default missing local time: skip; optional explicit shift-forward by gap, preserving minutes where possible. Default repeated local time: earlier instant once; optional later instant once. Never run both implicitly. Store local slot and zone interpretation version. If rules change, recalculate only unclaimed future work after reconciling prior planned slots; suspend affected planning when the original or replacement interpretation cannot be established. Calendar recurrence is owned by Scheduler, not Clock; no general RFC 5545 import or unrestricted cron grammar is required. The approved legacy `every` contribution accepts positive integral numeric elapsed seconds (multiply by 1000 with safe integer validation), positive ISO 8601 elapsed duration restricted to days/hours/minutes/seconds with no calendar months or years (convert exactly to milliseconds), or an unambiguous supported five-field cron expression (minute, hour, day-of-month, month, day-of-week; numeric values, lists, ranges and positive steps, wildcard; no seconds, macros or extensions). Cron uses explicitly configured zone, UTC by default; day-of-month/day-of-week use OR when both restricted, otherwise the restricted field. Reject ambiguous or unsupported values at activation. A trusted owner declares any stricter cadence or expiry. Preserve the legacy shape, not an invented runtime signature.

Validate the complete rule, time window, supported zone, policy, handler binding, scope and payload before registering. Preview takes the same inputs and returns at most 100 planned slots within an explicit bounded window of up to 366 days, including skipped local slots and the effective policy/version. Preview is read-only; never creates claims. No schedule fires before its start or beyond end; time-of-use source checks may disallow an otherwise due slot.

Occurrence identity derives deterministically from registration and logical slot (elapsed index/instant, civil slot, once marker or explicit manual command key). Persist identity and planning watermark atomically, including skipped ranges; do not create unbounded individual records for missed routine ticks. Revisions replace only unclaimed future slots at an explicit cutover instant, at or after commit. An already claimed or uncertain occurrence retains its original revision; a replacement cannot produce the same logical slot twice. A genuinely new schedule requires a distinct registration key.

### 2.3 Lifecycle and concurrency

Registration is idempotent for an identical contribution and command fingerprint. Conflicting keys or stale expected revisions are rejected. Host reconciliation compares trusted declaration snapshots; repeated startup does not recreate work. Missing declaration suspends future dispatch and opens an incident if needed; explicit retirement is a protected operation, not inferred deletion. Rebinding requires compatible handler and verified scope. Retired registrations cannot be resumed; once schedules become completed after their sole occurrence reaches a terminal state, but their incident and evidence remain available.

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Register/revise | Trusted handler, valid scope and settings; revision for update | Persist revision and next plan atomically with receipt and events; check limits | Committed revision or qualified rejection/unknown |
| Plan | Active registration, trusted time, bounded scan | Insert due identity once; advance watermark in same transaction | Due or skipped, no domain effect |
| Pause/resume/retire | Current revision, permission and reason | Pause/retire blocks future claims; does not retract an existing effect; resume reconciles missed slots | New revision, active claims/unknowns visible |
| Claim | Due/retry-wait eligible, unexpired, active scope and worker binding; capacity and evidence gates | Atomically allocate attempt and fence; overlap policy applied; recheck owner eligibility immediately before invocation | Claimed, deferred, skipped or unavailable |
| Start/renew | Current unexpired fence and valid binding | Record running; renewable bounded lease; renewal stops at hard timeout, cancellation or loss of authority | Qualified claim status; stale holder cannot commit |
| Finish | Current fence, qualified handler result | Persist attempt and occurrence together; success = technical handler completion only; independent source outcome reference optional | Succeeded, skipped, retry-wait, failed, quarantined or unknown |
| Cancel | Unclaimed due/retry-wait or claimed/running; authorised request | Unclaimed becomes cancelled; running becomes cancel-requested, signals owner; only evidence of stopped work permits cancelled; otherwise unknown | Cancellation requested or confirmed; never undo committed effect |
| Expiry/interruption | Lease expired, timeout, lost worker, ambiguous provider reply | Fence stale holder; mark unknown unless evidence proves effect absent or safely repeatable; no age-based reclaim of unknown provider mutations | Unknown or proven retryable |
| Reconcile | Unknown/overdue/quarantined or evidence conflict | Query source and provider through public contracts; record evidence and safe next state; do not infer absence from missing acknowledgement | Qualified state or still unknown |
| Redrive | Authorised reason, current revision and source revalidation; replay-safe or proven absent effect | Same occurrence, new attempt; bounded explicit budget, preserve original attempt history | Accepted/pending/rejected/unknown |
| Resolve incident | Evidence-backed remedy and current authority | Close issue only when condition removed or owner explicitly establishes lawful disposition; acknowledgement separate | Resolution reference and time |

Occurrence states: due, claimed, running, retry-wait, cancel-requested, unknown, quarantined, overdue, succeeded, skipped, cancelled, failed. Succeeded/skipped/cancelled/failed are terminal; quarantine/overdue/unknown require reconciliation or explicit authorised resolution; quarantine permits bounded redrive but never resets history. Attempt states: claimed, running, succeeded, rejected, failed, cancelled, unknown. A failed attempt is not necessarily terminal for the occurrence. Completion and claim mutation require current fence and expected revision of affected record; a late report is stored as evidence for reconciliation, never applied by a stale worker. A lease prevents competing current claims, not physical execution after network partition. Domain owners must deduplicate effects using occurrence identity and enforce source authority; no exactly-once or guaranteed physical cancellation claim.

Default overlap is non-overlap per registration: defer at most one eligible occurrence; subsequent routine ticks skip unless coalescing policy applies. Explicit parallel mode permits up to configured per-registration and tenant limits and requires owner-declared independent effects. One-off work is never discarded by routine skip policy; if late, record overdue and require fresh source review. Default missed routine ticks skip; optional owner-declared safe single coalesced catch-up represents the exact missed interval, with stable identity. No unbounded catch-up or automatic resurrection of an expired domain object. Manual run is a separate identified occurrence for an active registration only when owner explicitly enables it, with the same eligibility and quota checks; it does not advance scheduled recurrence.

Three total attempts by default (including the first). Retry only for a classified transient failure and confirmed safe repetition or confirmed no effect, with exponential delay and jitter within Settings bounds and deadline. Permanent rejection skips or fails according to owner result; unsafe uncertainty stays unknown until evidence establishes recovery. At exhaustion quarantine and open an incident. A redrive grants at most one fresh configured attempt budget per explicit authorised command; repeated escalation is subject to incident and rate limits, not an infinite automatic loop. Do not retry invalid permissions, invalid binding or permanent data errors automatically. Retry never extends source deadline.

### 2.4 Persistence, recovery and derived information

PostgreSQL durable owner storage is mandatory for all operational modes. Use atomic transactions for state change, command identity, planning watermark, attempt/fence, evidence intent and lifecycle outbox; no successful acknowledgement before commit. Never hold a database transaction open across an external handler. External effects have qualified receipts and reconciliation. Host supplies owner migration/runtime/diagnostic roles, explicit grants and row isolation; runtime cannot alter schema or read another owner's private data. On restart recover committed plans, attempts and outbox; fence expired leases, reconcile unknown effects before replay, do not silently recreate lost registrations. Backups, restore and provider cutover preserve IDs, revisions, planning watermarks, pending evidence and uncertain outcomes. Restore into isolation, fence former workers, compare source/provider evidence and verify before enabling claims. During migration preserve in-flight work or drain it, retain rollback checkpoint, and do not allow competing providers. Additive compatible schema changes preserve older readers; incompatible changes require coordinated pause, migration and rollback. No best-effort fallback.

Native queries derive current schedule, history, next-due, overdue, backlog, incident and health views from authoritative state. Results include scope, filters, asOf instant, completeness (complete/partial/unavailable), cursor and source revision where applicable. Partial or unavailable counts are not zeros. Export authorised bounded history and schedule definitions as versioned UTF-8 JSON; optional CSV flattened operational views with spreadsheet-formula neutralisation. Portability import accepts only validated versioned schedule definitions, mapping handlers and local scope explicitly, previewing differences and applying as new paused registrations with fresh IDs; no import of historical claims as live work. Disaster restoration is the separate fenced recovery procedure, not an administrative import. Query cursors are opaque, scope/filter/sort bound, stable by unique ID and expire after 15 minutes; report snapshots identify their consistency boundary. No shared search index or general content discovery is needed. Optional caching is limited to immutable public definitions and static display metadata, never permissions, claims, settings validity, due state or incident resolution; loss of cache changes performance only.

### 2.5 Incidents, asynchronous work and events

Detect retry exhaustion, overdue work requiring intervention, material time-rule intervention, uncertain recovery and retention/hold action. Also detect missing binding, sustained provider outage and exhausted outbox delivery when actionable. One open incident per scope/resource/condition; repeated observations update it without flooding. Durably record severity, safe reference, required remedy permission, suggested next action, deadline if applicable and alert handoff status. Publish a deduplicated alert intent for all currently suitable administrators or an approved on-call subset. The host independently composes a Notifications consumer of these committed intents; Notifications owns recipient resolution, preferences and delivery. Scheduler does not invoke Notifications or require it to progress work. No eligible recipient or failed/unknown delivery leaves an open secured queue; retry boundedly and escalate through authorised operator observation, not self-triggering alerts. No recipient, delivery receipt or acknowledgement can close the issue. Routine success, harmless skips and deterministic DST handling do not alert.

Planning, due dispatch, lease recovery, outbox handoff, incident notification and permitted disposition are bounded internal lifecycle work. They do not recursively require Scheduler to register itself. The service owns their progression and observes the same time, transaction and capacity rules. A downstream outage must not prevent independent incident queries. Scheduler publishes committed facts, not a duplicate domain event stream. Use the common event envelope, stable event ID, schema version 1, scope, owner/resource/revision, monotone sequence, committed time, correlation and causation; data contains only transition, reason code and relevant opaque IDs. Event types (prefix `scheduler.`): registration.created, registration.revised, registration.paused, registration.resumed, registration.retired, occurrence.due, occurrence.skipped, occurrence.overdue, occurrence.cancel-requested, occurrence.cancelled, occurrence.completed, attempt.claimed, attempt.started, attempt.completed, attempt.failed, attempt.unknown, occurrence.retry-planned, occurrence.quarantined, occurrence.reconciled, occurrence.redriven, incident.opened, incident.acknowledged, incident.resolved, alert.handoff-changed, policy.activated, provider.cutover, retention.disposed. Each occurs only on the corresponding committed transition; occurrence.completed includes technical state and no inferred domain result. Delivery through source-owned outbox may duplicate, reorder or delay; consumers deduplicate event ID and check sequence/gaps, reconcile against scoped native queries. Relay retries preserve event ID; Message Queue owns its own transport retry. No acknowledgement may imply business success. Export or replay retained events with original IDs and current authorisation; never rerun tasks by event replay.

### Error definitions (design §3)
Use the canonical Error Normalisation catalogue, source `scheduler`, version 1. Stable codes and message keys are `scheduler.<suffix>`; the source maps input codes explicitly and supplies trusted certainty. No secret/provider text or arbitrary input in public errors. Safe named parameters are field, limit, retryAfterSeconds, opaque operationRef where authorised. Normalisation is advisory; Scheduler decides actual recovery.

| Code suffix | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| invalid-input, invalid-rule, invalid-zone, invalid-payload, unsupported-version | Validation; malformed or unsupported input | Rejected; correct input | Matching key, safe field |
| handler-unavailable, source-unavailable, clock-untrusted, settings-unavailable, store-unavailable, provider-unavailable | Dependency unavailable | Rejected before commitment or unknown if interrupted; conditional retry/reconcile | Matching key, no provider secrets |
| unauthenticated, denied, scope-invalid, assurance-required, procedure-required | Authentication/authorisation failure | Rejected; establish current authority/procedure | Matching key; mask resource existence |
| not-found | Resource absent or concealed | Rejected; no blind retry | Matching key |
| stale-revision, key-conflict, overlap-conflict, invalid-state, fence-stale, cutover-conflict | Conflict | Rejected; refresh or reconcile | Matching key; safe reference only |
| limit-exceeded, rate-limited | Capacity limit | Rejected/deferred; bounded retry if indicated | Matching key; safe limit |
| deadline-elapsed, source-ineligible | Domain eligibility | Skipped/overdue or rejected; source review | Matching key |
| attempt-failed, attempt-timeout, outcome-unknown, retry-exhausted | Technical failure/uncertainty | Qualified attempt outcome; conditional retry only under §2 | Matching key; no domain inference |
| audit-unavailable, alert-unavailable, handoff-unknown, retention-held | Mandatory evidence or downstream failure | Hold protected action or preserve open condition; reconcile | Matching key |
| import-invalid, export-limit | Exchange invalid or bounded | Rejected or continuation | Matching key |
| unexpected | Unknown/malformed internal failure | Safe unknown unless commitment facts establish otherwise; reconcile | Generic matching key, correlation only |

Map the definitions to the published schema-1 categories: invalid-input, invalid-rule, invalid-zone, invalid-payload, unsupported-version, import-invalid, export-limit → invalid; handler-unavailable, source-unavailable, clock-untrusted, settings-unavailable, store-unavailable, provider-unavailable, audit-unavailable, alert-unavailable → unavailable; unauthenticated → unauthenticated; denied, scope-invalid, assurance-required, procedure-required → forbidden; not-found → not_found; stale-revision, key-conflict, overlap-conflict, invalid-state, fence-stale, cutover-conflict, deadline-elapsed, source-ineligible, retention-held → conflict; limit-exceeded, rate-limited → throttled; attempt-failed, attempt-timeout, retry-exhausted → internal; outcome-unknown, handoff-unknown, unexpected → unclassified. Retry is no for validation, authority, not-found, permanent domain and exhausted cases; conditional for unavailable, stale/conflict, rate/capacity and classified retryable failures; unknown for uncertain outcomes until reconciled. The actual source facts qualify the schema-1 outcome (rejected, failed, cancelled, timed_out, uncertain, unknown, not_committed or committed); never infer a retry grant from normalisation. Unknown exception fallback is bounded and redacted; if normalisation itself fails, return a static safe unexpected error with qualified outcome. Do not recursively log failures.

### Accountable evidence and diagnostics (design §4)
Audit and Logging are distinct. Each accountable event includes source, event ID, actor/service and assurance reference, scope, action, target, revision, trusted time, correlation, reason and qualified outcome, minimised to applicable fields. Audit vocabulary (prefix `scheduler.`): registration.create/revise/pause/resume/retire, execution.trigger/cancel/reconcile/redrive, incident.acknowledge/resolve, settings.change, provider.cutover/rollback, history.export/replay, retention.disposition, access.denied, cross-scope.access, recovery.intervention and evidence.failure. Record successful/rejected/unknown protected control, required sensitive access and security denials. For elevated mutation, export, cross-scope access and required procedure, mandatory prior Audit custody must be known before effect; pending/unknown custody holds action, with durable intent and reconciliation. Record final qualified outcome separately. Other evidence uses source-owned durable outbox; never claim Audit custody from local state or log acknowledgement. Audit may use Scheduler for its own maintenance. For prior custody, Scheduler commits a protected-operation intent without performing the effect; the independently composed evidence consumer submits it to Audit and supplies a qualified, authenticated receipt bound to the exact intent, actor, scope, fingerprint and revision. Scheduler validates that evidence through the trusted authority context before committing the effect and rechecks current authority and procedure. The same rule applies to direct API invocation: a pending intent is not a grant and cannot be bypassed. Neither Scheduler nor its core startup calls Audit; Audit owns its intake and may consume Scheduler's maintenance service separately. A missing receipt holds the protected operation, not unrelated planning. Avoid recursive audit of audit-relay failure.

Diagnostic codes (prefix `scheduler.`): ready, degraded, binding-invalid, plan-delayed, claim-conflict, lease-lost, attempt-started, attempt-finished, attempt-failed, retry-planned, outcome-unknown, quarantine, clock-untrusted, provider-unavailable, store-unavailable, outbox-delayed, alert-delayed, retention-held, audit-unavailable, recovery-completed, limit-reached. Normal transitions info/debug; expected contention or bounded delay warning when actionable; failures error; security/custody loss or integrity compromise critical. Include safe source/occurrence/attempt references, scope, state, elapsed time, counts, reason code, correlation and trace IDs; never payloads, credentials or stack details in ordinary logs. Use common Logging intake and Observability signal conventions where selected. Logging failure never reverses a committed effect; bound diagnostic buffering and surface dropped count/degradation without recursive logging. W3C Trace Context and reviewed OpenTelemetry conventions apply where used; telemetry cannot replace Audit.

## Temporal provider reconciliation

Scheduler is the consumer of Temporal Gateway's versioned technical execution, connection/worker lifecycle and reconciliation contract, not its SDK or private provider store. In the optional Temporal mode, trusted host composition binds separate Reader, Writer and Worker instances of the Gateway target `GatewayV1` (public `@nuxt-layers/temporal-gateway/v1`), with Scheduler-owned durable `OperationLedgerV1` and source handler registration. No direct browser access to Gateway. PostgreSQL mode is independent and is not failover after uncertain Temporal dispatch.

Scheduler maps its verified installation/tenant and owner group, opaque occurrence ID, positive immutable attempt revision, operation ID, correlation and deadline to Gateway Request; resource kind execution, owner scheduler, resourceId the stable occurrence ID (technical retry under same key; a new Scheduler attempt only after prior effect is reconciled and fenced). Use Gateway Target.payloadRef as the opaque invocation reference (received as Attempt.sourceRef); pass approved named handler/queue and bounded timeout; no payload data or raw SDK object. The handler resolves Scheduler-owned occurrence/attempt identity and fence using that reference, verifies current source authority and lifetime, and invokes the registered source handler under Scheduler's public Invocation contract, passing cancellation cooperatively. An accepted ReceiptV1 proves only technical submission, not source completion; unknown keeps the claim and prohibits conflicting redispatch; definitive rejection permits only source-policy-authorised retry after confirmation. Use getOperation/reconcileOperation and authorised resolveOperation with exact key/revision, evidence and recovery procedure; source owns business effects, Scheduler owns occurrence state, Gateway owns technical claim logic. Only Scheduler's actual qualified handler result can settle its occurrence. Optional provider scheduling accepts only supported interval timing; Scheduler remains authoritative for calendars, DST, misfires, overlap and catch-up, and can dispatch individual due occurrences instead. Provider readiness, role or qualified-time loss refuses new dispatch, drains where required, preserves durable state and never silently changes provider.

Workflow and Process request due work or receive owner-authorised facts through Scheduler's public service; neither imports Gateway directly. No waiting callback from Gateway into Scheduler's dispatch transaction. No Message Queue dependence. Independent substitutes bind the same technical contract, including unknown/denied/expired and duplicate/fenced paths. Exact installed compatibility, real secured H2 evidence, source handler and ledger verification are G2–G4 implementation gates, not documentation prerequisites.

## Compatibility and independent conformance

Use schema/contract 1 and additive compatible evolution under ADR-0008; incompatible changes require owner approval and affected consumer review. The Booking target facet is retained, not claimed as existing production functionality. A provider or consumer target proposal is not an accepted implementation. Test substitutes implement the same signatures, scope, permissions, deterministic Clock, rule interpretation, command idempotency, durable transition and recovery semantics, settings limits, provider failure and evidence outcomes. They are explicitly isolated in test composition, prohibited in operational activation; no positive fake Audit custody, source decision or provider readiness. The mandatory provider availability and unresolved owner-side bindings identified in Host passes are not waived. No independent code or CI run is asserted here.

G1 concerns this specification only. The following conditions govern later gates, not executed verification or claimed implementation.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete independent public surface (§§2–6) | Every model, state, command, query, worker, settings, error, event, resource and enabled screen implemented; root contract, storage register, declarations and infrastructure requirements reconcile; no placeholders |
| G3 | Registration and rule semantics (§2.2–3) | Repeat same declaration across restart, reject conflict, preview equals actual slots under fixed Clock, interval no drift, calendar gap/overlap and rule change preserve logical identity; one-off overdue reviewed, no early or duplicate logical slot |
| G3 | Concurrency and technical certainty (§2.3) | Concurrent workers cannot hold competing valid fences; stale completion cannot overwrite state; crash/timeout with possible effect stays unknown; safe retries share occurrence and create distinct attempts, three default attempts quarantine; owner independently deduplicates |
| G3 | Lifecycle and persistence (§2.3–4) | Pause/retire block future claims, cancellation qualifies in-flight outcome; revisions preserve claimed history; restart, restore and cutover retain pending/unknown work, outbox and receipts; old workers fenced; no memory fallback on store loss |
| G3 | Isolation and protected authority (§4) | Distinct installation/tenant/organisation/account cases, direct HTTP and typed calls, worker impersonation, revoked grant, scope switching, deep links and cross-tenant exports deny unauthorised existence/data/action; approved source and procedure checks cannot be bypassed |
| G3 | Dependencies and evidence (§§4–5) | Missing Clock/authority/store refuse unsafe claims; mandatory Audit unknown holds action; diagnostic sink outage does not reverse effects; native incidents survive absent delivery; no recursive startup dependency; real PostgreSQL roles, recovery and UTC evidence under applicable DB-01/UTC-01 |
| G3 | Provider compatibility (§5) | PostgreSQL mode and optional selected Temporal mode independently consume only public contracts; real selected provider verifies fencing, duplicate/unknown handling, credential/namespace denial, renewal and cutover; SEC-01 and equivalent applicable WF-01/02 controls |
| G3 | Events, reporting and exchange (§2.4–5, §3) | Outbox atomic with source transition; repeated handoff/replay never reruns work; source query/export scopes, pagination, redaction, completeness, schema validation and paused import correct; missing reporting data never shown as zero |
| G3 | Privacy and disposition (§4) | Holds, active work, unknowns and replay horizon prevent deletion; authorised expiry removes eligible data without orphaning evidence; restore reapplies restrictions; errors/logs exclude secrets |
| G3 | Capacity and continuity (§5) | Reference workload meets measurable latency targets, quotas, fair backpressure and bounded memory; no lost due identities; shutdown and recovery preserve certainty |
| G3 | Independent consumption (§5–6) | Independent Node/TypeScript consumer integrates from root CONTRACT.md alone; optional Nuxt host uses one composition operation within complete 50-line budget; compatible upgrade leaves consumer source unchanged |
| G3 | Optional workspace (§6) | Every screen, route and embedding completes relevant journey with correct permissions, state feedback, accessible keyboard/screen-reader operation, responsive UI, theme, help and complete localisable messages; headless unchanged when omitted |
| G4 | Integrated source work (§1–2) | Representative Booking expiry, Billing retry, Workflow deadline, Task reminder and Storage maintenance preserve source finality and do not fabricate domain success; real consumer authority, evidence, notification handoff and qualified reporting exercised |
| G4 | Installation operation (§5) | Host proves applicable APP-03/04 readiness, recovery, provider scope and selected contributions; no unaccepted provider inferred ready; exact accepted dependency revisions and composition cost recorded |

## Storage maintenance binding (compatibility 1)

Storage provides its Five TaskRegistration keys (storage.reconcile, storage.inventory, storage.checkpoint, storage.disposal, storage.relay) under Files compatibility 2. General Scheduler, not the Booking namespace, registers these through registerSchedule; owner storage, registrationKey and handlerName the exact task key, handlerVersion 1, sourceRef type storage-task and ID the stable registered task identity, payload {}, rule {kind:'interval',everyMs:intervalSeconds*1000,anchor:start}, start the qualified activation instant. Scope.kind installation or tenant, matching installation and tenant; sourceRef.groupId only for explicit tenant group. Storage publishes one HandlerDeclaration per key: contractVersion 1, allowedScopes both, payloadSchema empty closed object, validatePayload accepts only {}, cancellationSupport true, replaySafety evidence-required, bounded timeout from Storage's approved task budget. SourceCheck uses Storage's current trusted workload authority and registration, returns eligible only if current; reconciliation uses Storage's durable task identity/receipt before safe repeat. Scheduler owns occurrence, attempt and fence, Storage owns durable cursor and domain work. Storage-owned contribution resolves invocation into its own TaskInvocation using exact scope/source, current scoped service assertion, deadline, signal, attempt and fence. No host business adapter; an installation task is never granted cross-tenant authority by Scheduler, and Storage separately authorises each affected scope. The handler maps TaskResult.status unchanged, safe code and evidenceRef to scoped Ref; cursor, processed count and observation remain Storage evidence, not Scheduler payload. No completed result from a lost reply or stale fence. Scheduler never confirms a backup, removal or claim. Registration and invocation failure block unattended affected work rather than silently schedule another provider. Existing Booking and transport interfaces unchanged.


## Privacy due-work binding (target, additive)

Map register to SchedulerService.registerSchedule using owner 'privacy', registrationKey key, sourceRef source, handlerName handler, handlerVersion 1, elapsed positive interval and start, and a stable command key derived from the registration key. Scope is the corresponding installation or actual tenant/group. Register the two versioned handler declarations through the existing composition contribution; due-work interval ≤300 seconds, deadline-risk ≤3600 seconds. Use actual trusted SourceCheck, Invocation occurrence/attempt/fence, deadline and cancellation signal. The owner calls its bounded due-work/deadline scan with the stable occurrence identity; repeat after unknown only with existing idempotent reconciliation. Completion means recorded source processing outcome, not completed rights or confirmed owner action. Missing or misbound handler/expired fence fails closed. This registration projection adds no separate scheduler, browser route or Temporal import. Operator-driven mode uses the same owner work handlers.

The following structural types are owned by this provider's public contract and need no reverse dependency on Privacy. Bind the declared facet to Privacy's matching consumer port. No context field is a credential: re-establish and check registered caller/workload, precise purpose, scope, resource, revision and expiry at the provider boundary. Reference revision is source-owned and opaque; UTC time is canonical. A verified result establishes only the observed provider fact (including verified negative states); expired, incomplete or contradictory results cannot support positive downstream use. All proposed exports are target specifications and do not claim implementation, operational acceptance or release. Existing signatures and compatibility versions remain unchanged; no alternate production fallback.

```ts
export namespace PrivacyBinding {
  export type Identifier = string
  export type Instant = string
  export type Scope = { installationId: Identifier; kind: 'installation' }
    | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
  export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
  export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
    purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
    kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
  export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
    observedAt:Instant; validUntil:Instant; revision:string } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  export type PrivacySchedule = {key:string; source:SourceRef; start:Instant; intervalSeconds:number;
    handler:'privacy.due-work'|'privacy.deadline-risk'; handlerVersion:1}
  export interface PrivacySchedulePort {
    register(c:Authority, x:PrivacySchedule):Promise<ExternalResult<SourceRef>>
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned record identity. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(4)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

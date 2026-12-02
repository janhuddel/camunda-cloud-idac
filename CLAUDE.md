# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Identity-as-code reconciler for Camunda 8: declares tenants, roles, groups, mapping
rules, and authorizations in a YAML spec, then reconciles a live cluster against it
via `@camunda8/orchestration-cluster-api`. It complements (does not replace) Camunda
8.8's built-in "Identity as Code" Spring Boot feature, which only creates missing
entities once at cluster boot and never updates or deletes anything — this tool can
run anytime, updates entities in place, and supports pruning (`--prune`) to delete
anything not in the spec.

## Commands

```sh
npm install
cp .env.example .env   # fill in CAMUNDA_* connection details

npx tsx src/cli.ts validate spec.yaml          # schema + referential integrity only, no network
npx tsx src/cli.ts render spec.yaml            # print the fully resolved spec as YAML, no network
npx tsx src/cli.ts ping                        # check cluster connectivity + this client's permissions - no spec needed
npx tsx src/cli.ts export                      # print the live cluster's current state as a spec YAML - reverse of render
npx tsx src/cli.ts plan spec.yaml [--prune]    # dry-run diff; exit 1 if there's drift (CI-friendly)
npx tsx src/cli.ts apply spec.yaml [--prune] [--yes] [--no-audit-log]
npx tsx src/cli.ts drop-all [--yes] [--no-audit-log]  # delete everything except the default-role/<default> guard rail - no spec needed
npx tsx src/cli.ts --version                   # print the tool's version

npm run typecheck   # tsc --noEmit, includes test/ via tsconfig.typecheck.json
npm test            # vitest run — schema, diff, protect (safety-critical), order
npm run build        # tsc -p tsconfig.json -> dist/, then: node dist/cli.js ...
```

Run a single test file: `npx vitest run test/reconcile/protect.test.ts`.

`--prune` absent = additive mode (default): only creates/updates, never deletes.
`apply` without `--yes` prints the plan and asks for interactive confirmation; it
refuses to run without `--yes` on a non-interactive shell (CI), so a pipeline can
never silently confirm a destructive prune.

`drop-all` is `apply --prune` against an implicit, fully-empty spec
(`EMPTY_SPEC` in `spec/schema.ts`) — it takes no spec argument at all. Because
there's no spec file to act as a "receipt" of intent, its interactive
confirmation requires typing the target cluster's ID (or the literal phrase
`DROP ALL` if no cluster ID could be determined) rather than a y/N answer;
`--yes` still skips this and is still required on a non-interactive shell.

There is no integration test suite against a live cluster — run the CLI commands
above manually against a local `c8run` cluster before relying on `--prune` in
production.

## Architecture

Pipeline, front to back: `spec/load.ts` (YAML → validated `Spec`) →
`camunda/list-all.ts` (`fetchCurrentState()`, one full read of the live cluster) →
`reconcile/diff.ts` (`buildPlan()`, `Spec` + `CurrentState` → `ReconciliationPlan`)
→ `reconcile/apply.ts` (executes the plan) → `reconcile/format.ts` (renders plan /
result for the CLI). `src/cli.ts` wires these together per subcommand
(`validate`/`render`/`export`/`plan`/`apply`/`drop-all`) via `commander`. `render` just loads
the spec (resolving composition if it's an environment file) and prints it back as YAML
via the `yaml` package's `stringify` - no network access, same as `validate`. `export` is
`render`'s live-cluster mirror image: `reconcile/export.ts`'s `stateToSpec()` converts a
`fetchCurrentState()` read back into a `Spec` (inverting the relationship-flattening
`diffRelationships()` does in `diff.ts`) and prints that as YAML - no spec file involved,
read-only, no audit log.

### Spec and validation (`src/spec/`)

`schema.ts` defines the Zod schema for the YAML spec: `tenants`, `roles`, `groups`,
`mappingRules`, `authorizations` (all optional, default `[]`). Every object schema
uses `.strict()` deliberately — a typo'd key would otherwise be silently dropped
and parse "successfully" while doing nothing. `EMPTY_SPEC` is the one exported,
fully-empty `Spec` value (all five arrays `[]`); the `drop-all` CLI command diffs
against it in `"prune"` mode as its "delete everything" target state. `OwnerType`/`ResourceType`/
`PermissionType` enums are derived directly from the SDK's exported enum objects
via `z.enum()`, keeping validation and export aligned with the API. This project
targets Camunda **8.10.x** using the pinned SDK **10.4.2** (SDK major 10 matches
server minor 8.10). When upgrading the SDK, run typecheck, tests, and build, then
verify against a test cluster, including its default roles, before using prune.

The "container" entity is authoritative for its own relationships — e.g. a role
declares its own `groups`/`mappingRules`; there's no reverse field on group or
mapping rule — which avoids conflicting declarations by construction. Roles/groups
can also declare direct `users`/`clients` membership (for OIDC setups granting
access by username/client ID rather than IdP group claim); these aren't declared
entities elsewhere in the spec, so there's no referential-integrity check on them.
`schema.ts`'s `superRefine` enforces cross-references (rules 1–6), duplicate-ID
detection (rule 7), and rejects two authorization entries for the same
owner/resource tuple with different permission sets (rule 8).

`load.ts` reads the YAML file, parses it, and wraps any YAML or Zod failure in
`SpecValidationError` with per-issue messages. `SpecValidationError`/`formatZodError`
live in `errors.ts` (extracted out of `load.ts`) so `compose.ts` can reuse them
without a circular import; `load.ts` re-exports `SpecValidationError` so nothing
outside `src/spec/` needs to know about the split.

Before the final `Spec.safeParse()`, `load.ts` checks whether the parsed YAML has a
top-level `include` key — `RawSpec` is `.strict()` with no such field, so this can
never collide with a real flat spec. If present, `compose.ts`'s `composeSpec()`
handles a second, optional pipeline stage: an **environment file**
(`{ include: string[], values?: Record<string,string> }`) names a flat list of
fragment YAML files (resolved relative to the environment file's own directory,
exactly one level deep — a fragment with its own `include` is rejected) and a
`${VAR}` substitution map applied to each fragment's raw text before it's parsed
(unresolved placeholders after substitution are a hard error, never passed through
as a literal). Fragments are parsed against a looser per-entity schema where only
the ID field is required; `mergeEntitiesById()` then merges same-ID entities across
fragments by **unioning array fields** (`groups`/`mappingRules`/`users`/`clients`/
`roles`, deduped) and **rejecting conflicting scalar fields** (`name`/`description`/
`claimName`/`claimValue`) — this is what lets a role like `process-owner` span every
procapp without any one fragment knowing about the others, while still being one
logical owner making one non-contradictory declaration (consistent with the
"container is authoritative" principle above — merging is just that one owner's
declaration arriving in pieces, never a second entity asserting a competing
relationship). `authorizations` have no ID field and are concatenated as-is, relying
on the existing rule 8 to catch genuine conflicts. Only the fully merged result is
handed to the same, unmodified `Spec.safeParse()` used for flat specs — `schema.ts`
itself has zero awareness of composition. See the README's "Environment files"
section and `test/fixtures/compose/` for the full contract and a worked example.

### Reading cluster state (`src/camunda/`)

`client.ts` builds a single lazily-created `CamundaClientLoose` (the "loose" SDK
client variant, with branded ID types widened to plain `string` — every ID here
comes from user YAML or a prior search response, so the branded-type safety net
buys nothing). The SDK also ships an experimental `createCamundaResultClient`; this
project deliberately avoids it and instead wraps the throwing client itself via
`toResult()`, using the SDK's own `Result`/`ok` discriminant shape.

`list-all.ts`'s `fetchCurrentState()` is the one full read of the cluster: every
tenant/role/group/mapping-rule/authorization plus every relationship pair between
them, paginated via `paginateAll()`. Relationship membership is queried for every
*current* entity, not just ones named in the desired spec — this is what makes
cascading deletes possible in prune mode, since an entity about to be pruned still
has its stale links surfaced for `diff.ts` to unassign first.

`access.ts` is the permission preflight: `plan`/`export` call `checkAccess("read")`
and `apply`/`drop-all` call `checkAccess("write")` before touching any state
(skippable via `--no-permission-check`), and `ping` reports the same evaluation.
It exists because Camunda's search endpoints never 403 on missing READ permission -
they silently filter results, so an under-privileged client would otherwise see an
"empty" cluster and plan to create everything. `evaluateAccess()` is pure: membership
in the `admin` role (from `getAuthentication()`, i.e. `/v2/authentication/me`, which
also works for M2M clients) passes outright; otherwise wildcard (`resourceId: "*"`)
authorizations owned by the client (`getGuardianClientId()`) or one of its
roles/groups must cover the required permissions on AUTHORIZATION/ROLE/GROUP/
TENANT/MAPPING_RULE.

`ops.ts` has one object per entity type (`tenantOps`, `roleOps`, `groupOps`,
`mappingRuleOps`, `authorizationOps`) with thin `Result`-returning wrappers around
the raw SDK calls.

### Reconciliation (`src/reconcile/`)

- **`types.ts`** — `CurrentState`, `ActionKind` (the full enum of possible
  diff actions), `PlannedAction` (carries an `execute()` closure plus a structured
  `ActionTarget` so `protect.ts` can match without string-parsing `description`),
  and `DESTRUCTIVE_KINDS`.
- **`diff.ts`** — `buildPlan(spec, current, mode)` walks each entity type
  (tenants/roles/groups/mapping rules), then relationships (via the generic
  `diffRelationship()` helper), then authorizations, appending `PlannedAction`s.
  In `"additive"` mode only creates/updates are ever produced; `"prune"` mode also
  emits deletes/unassigns for anything present in `current` but absent from
  `spec`. `buildPlan` always finishes by piping the raw action list through
  `applyProtections()` (protect.ts) and then `sortActions()` (order.ts) — the
  safety guard and dependency ordering are unconditional, not mode-dependent.
  Before diffing, `findMappingRuleClaimConflicts()` checks desired mapping rules
  against `current` for a claim collision: Camunda allows only one mapping rule
  per `(claimName, claimValue)` pair cluster-wide, so a spec declaring a fresh
  `mappingRuleId` that reuses a claim already owned by a different live id (e.g.
  one created by Camunda 8.8's built-in boot-time Identity-as-code feature, or
  left over from an earlier, differently-keyed run) can never be created as-is.
  Matched ids are collected into `conflictedIds` and skipped everywhere —
  `diffMappingRules` never emits the doomed create, and `diffRelationships`/
  `diffAuthorizations` drop any relationship or authorization entry that
  references that id — instead of letting the create fail at `apply` time and
  cascading into further failures for everything that referenced it. Each
  collision becomes a `ReconciliationPlan.conflicts` entry: unlike
  `protect.ts`'s `warnings`, these are always shown (never gated behind
  `--show-protected`) and fail the CLI's exit code, since they need a spec
  change, not just operator awareness.
- **`protect.ts`** — **the single audit point** for this tool's hard safety
  guarantee (see below). A pure post-filter over the already-computed action
  list, so it can't be bypassed by any particular shape of spec.
- **`order.ts`** — a fixed phase table (not a per-run topological sort, since
  dependencies here are structural, not data-dependent): creates/updates flow
  base entities → relationship assigns → authorizations; deletes/unassigns flow
  in reverse (authorizations first, then every relationship unassign, then base
  entities) so nothing is deleted while still referenced.
- **`apply.ts`** — `applyPlan()` executes `plan.actions` in the order `buildPlan`
  already sorted them into. Best-effort: it runs every action and continues past
  individual failures, since the whole tool is idempotent and rerunning is
  simpler than fail-fast + manual cleanup.
- **`format.ts`** — renders a plan or apply result for terminal output.
- **`export.ts`** — `stateToSpec(current)` is the inverse of `diffRelationships()`:
  it turns a `fetchCurrentState()` read back into a `Spec`, unflattening each
  `"parentId::childId"` relationship pair-set into the corresponding nested
  `groups`/`mappingRules`/`users`/`clients`/`roles` array on the right tenant/role/
  group, renaming `permissionTypes` → `permissions` on authorizations (dropping
  `authorizationKey`, which has no spec equivalent), and sorting every array for
  deterministic, git-diffable output. Routes the result through `Spec.safeParse()`
  as defense-in-depth (throwing `SpecExportError` on failure) since entities and
  relationships are fetched concurrently in `fetchCurrentState()`, so a relationship
  could in theory reference an entity deleted mid-fetch.
- **`audit-log.ts`** — after a successful `applyPlan()` call, `cli.ts` writes
  one plain-text record per run to `./auditlog/<YYYY-MM>/` (CWD-relative,
  meant to be committed to VCS, not gitignored) via `writeAuditLog()`: who
  (OS user via `os.userInfo()`, cross-platform including Windows), when,
  from which machine (hostname + non-internal IPv4 addresses), which version
  of this tool ran (`RunContext.toolVersion`, threaded in from the same
  `version` `cli.ts` already reads out of `package.json` for `--version` -
  not re-read), which cluster
  (`gatherClusterInfo()`: the configured `CAMUNDA_REST_ADDRESS` plus the
  authoritative `clusterId`/gateway version from the cluster's own topology
  endpoint — the same call `ping` uses — since the configured address alone
  can be ambiguous behind a shared ingress/proxy), and every action attempted
  (succeeded/failed). Skipped when `apply` is passed `--no-audit-log`
  (default on) or when nothing was actually applied. A write failure (audit
  log itself, or the topology lookup) only logs a warning and never changes
  the exit code, since the cluster changes already happened by that point —
  this is a soft, editable/deletable audit trail, not a tamper-proof one.

### Hard safety guarantee (`protect.ts`)

Applied unconditionally after diffing, regardless of spec content:

- Camunda's default roles (`DEFAULT_ROLE_IDS`: `admin`, `app-integrations`,
  `connectors`, `readonly-admin`, `rpa`, `task-worker`) are never deleted — the
  cluster recreates any missing one on every startup, so pruning them would only
  cause permanent drift. Re-check this list against
  https://docs.camunda.io/docs/components/concepts/access-control/authorizations/#default-roles
  when the targeted Camunda version changes.
- The default roles' authorizations are fully hands-off: never created, updated,
  or deleted by this tool at all — not merely protected from deletion.
- This tool's own client (`CAMUNDA_CLIENT_ID`) never loses its assignment to the
  `admin` role, so a full `--prune` reset can never lock the tool itself out. This
  guard only protects an *existing* assignment from removal — it does **not**
  proactively assign the client if that assignment is missing (deliberately not
  self-healing).
- The `<default>` system tenant is never deleted (defense in depth — the API
  already rejects this server-side).
- The `admin` role never loses its assignment to the `<default>` tenant, so a
  full `--prune` reset can never leave the tenant without an admin role. Like the
  guardian-client guard, this only protects an *existing* assignment from
  removal — it does not proactively assign the role if that assignment is
  missing.

The `admin` *group* (if one exists) has **no special protection** — it's
reconciled like any other group, including deletion under `--prune`. Adding or
removing members (users/clients/groups/mapping rules/tenants) on any default
role is always fine; only deleting the role itself, mutating its authorizations,
or the two `admin`-specific edges (guardian client, `<default>` tenant) are
guarded.

`test/reconcile/protect.test.ts` and `test/reconcile/diff.test.ts` are the
load-bearing test suites — they cover this invariant and the cascading-delete
ordering directly. Any change to `protect.ts` or the phase table in `order.ts`
should be checked against them.

## Known limitations

- Direct **tenant**-to-user/client assignments aren't modeled by the spec (only
  tenant-to-role/group are) — role- and group-level user/client membership is
  fully supported and reconciled/cascaded by `--prune`, but tenant-level direct
  user/client assignment is not. `export` can't surface this relationship either,
  since `CurrentState` never fetches it.
- `export` drops authorizations whose `resourceId` is `null` (the same exclusion
  `list-all.ts` already applies before diffing), since the spec's `resourceId` is
  a required string with no null-equivalent — such authorizations can't round-trip
  into a spec.
- `plan`/`apply` read full current state once per run (not continuously), so
  back-to-back runs within the cluster's eventual-consistency window could
  theoretically miss very recent changes.

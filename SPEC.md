# CIRISDepot — Specification

**Status:** Draft 0.2. Structural.
**Substrate floor:** ciris-server 0.5.170 / persist v30.11.0 / edge v15.22.0 / verify v13.0.0.

`[OPEN]` marks a decision not yet made. `[BLOCKED]` marks something waiting on a
filed upstream issue.

---

## 0. The one-paragraph version

CIRISDepot is a **thin, stateless, read-only shim** that runs at the ordinary web
edge — Cloudflare Workers, or any disposable container — and serves CIRIS content
over HTTP. It ships with a **baked trust root** (by default the humanity accord)
and serves an artifact only if that artifact's signature chains back to that root
through an accord-blessed build-signing key.

It exists so CIRIS can stop depending on GitHub Releases, PyPI, and Cloudflare as
sources of truth.

---

## 1. What it is, and what it is not

**Depot is not the artifact store.** The CIRIS node is the artifact store, on top
of the mesh. Depot holds nothing authoritative: a verified snapshot of blessed
keys, an anti-rollback pin, and a byte cache. Everything it serves it can
re-derive.

**Depot is not a trust authority.** It verifies against a root it was compiled
with. It confers nothing, admits nothing, and signs nothing.

**Depot is not a mesh node.** It does not speak Reticulum, does not participate
in anti-entropy, has no fed-ID, no owner-binding, and no rows about it in the
graph. This is a defining property, not an omission — see §5.2.

### 1.1 What it serves

- The public website.
- Safety results and other public read surfaces.
- **Artifact downloads** — installers, wheels, manifests — with stable URLs
  shaped for `curl`, installer scripts, and `pip --index-url`.

### 1.2 Non-goals

- No write, ingest, publish, or agent paths.
- No namespace of its own. Addressing is CEWP; Depot introduces no names.
- Not a general-purpose mesh gateway or query surface.

---

## 2. Build on ciris-server; do not re-implement it

**This is a requirement, not a preference.**

Depot must consume `ciris-server` (and through it persist / edge / verify) rather
than reimplementing verification, canonicalisation, record parsing, or trust-root
logic. A second implementation of hybrid verification is a second thing to get
wrong, and the failure mode is silent: a Depot that verifies *slightly*
differently from the substrate will accept or reject artifacts the mesh does not,
and nobody will find out from a test.

Every primitive Depot needs already exists in the substrate:

| Need | Where it lives |
|---|---|
| Baked trust root | `canonical_seed.json` (persist, the accord genesis bundle) |
| Blessed-key predicate | `is_infra_attest_effective` (persist) |
| Hybrid signature verification | `verify::hybrid::verify_hybrid`, `HybridPolicy::Strict` |
| Canonical bytes | `verify::canonical::ceg_produce_canonicalize` |
| Artifact signature check | `sign_object::verify_object_bytes` (ciris-server) |
| Content-addressed blob fetch | `edge::blob_swarm` |

### 2.1 If the substrate cannot be compiled thin, that is OUR bug

Depot's deployment targets are hostile to bloat: Cloudflare Workers have hard
size and CPU ceilings, and `wasm32` support across the triple is **not
established today**.

If a thin compilation is not achievable — the crate graph drags in transports,
storage backends, or agent surfaces Depot does not need; the wasm target does not
build; the artifact exceeds the Worker ceiling — **do not work around it, and do
not fork.** Raise it against `CIRISServer` and it will be fixed at the substrate
tier.

The correct outcome of that conversation is feature gates, a thinner default
feature set, or a dedicated verification-only crate — **not a second
implementation living in Depot.** We intend to support this use case
*organically*: a read-only verifying consumer is a first-class shape for the
substrate, and if the substrate cannot express it, the substrate is wrong.

Report with: the target, the failing constraint (size / build / API), and the
minimum surface Depot actually needs.

`[OPEN]` Does a read-only feature set exist today, or must it be created?
`[OPEN]` Does the crate graph build for `wasm32-unknown-unknown`? Assume not
until proven; a non-wasm container profile is the fallback and loses little.

---

## 3. Trust model

### 3.1 The chain, end to end

Everything below except the last line already exists and is enforced.

```
canonical_seed.json                     baked accord genesis bundle (A1 → B1 co-scrub)
  │
  ├─ POST /v1/accord/ci-key/propose     2-of-3 batch co-scrub, roles:["infra:attest"]
  │  POST /v1/accord/ci-key/cosign      identity_type stays `node` — NOT canonical
  │                                     1-scrub partials confer nothing
  │
  ├─ check_infra_attest_role_admission  gates every write path, so a stored row
  │                                     carries infra:attest only if it earned it
  │
  ├─ CI signs the artifact              sign_object_bytes — hybrid bound pair,
  │                                     detached, nothing written to the graph
  │
  └─ Depot verifies                     sha256 → signer → Strict hybrid
                                        AND is_infra_attest_effective(signer)  ← the join
```

### 3.2 Depot's verification predicate

An artifact is servable **iff all four hold**:

1. `sha256(bytes)` equals the manifest digest.
2. The manifest's hybrid signature verifies under `HybridPolicy::Strict` — both
   halves, no classical-only acceptance. A detached artifact has no migration
   story, so there is no case for a legacy path.
3. The signer is in the **effective** `infra:attest` set for Depot's baked root.
4. The snapshot that set came from is within the staleness ceiling (§6.3).

**Use `is_infra_attest_effective`, not `is_infra_attest`.** The plain read is a
membership check on a stored row, and tombstones never mutate rows — so a
quorum-withdrawn CI key passes it forever. The `_effective` variant folds the
V104 withdrawal (CIRISPersist#424). This is the difference between revoking a
compromised runner and intending to.

**Do not use `is_trust_root`.** It is `is_canonical OR is_infra_attest`, which
makes every canonical server an artifact-signing authority. The bless ceremony
deliberately keeps `identity_type` as `node` precisely so these roles are
separable; Depot must ask the narrow question.

**Known gap:** `verify_object_bytes` performs **no role check** — it verifies a
hybrid signature against any registered key and stops. That is correct for its
stated purpose (*"Provenance, not warrant"* — research dumps, where a node
attesting its own bytes is the point) and insufficient here. Depot needs a
distinct entry point that performs steps 2 **and** 3; adding a flag to
`verify_object_bytes` would let a call site confuse the two semantics.

### 3.3 Replaceable root

The baked root is the **default**, not a constant. A user who distrusts CIRIS
L3C must be able to run a stock Depot against their own root. The root policy is
replaceable in full, including removing every CIRIS root.

- An empty policy is a **hard error**, never a permissive default.
- No root is trusted implicitly by reachability, directory presence, or having
  served a previous request.

`[OPEN]` Semantics when several roots attest the same artifact name:
first-match / require-all / threshold / per-request. This is the central trust
decision and should not be settled by implementation accident.

---

## 4. Trust is baked; everything else is untrusted

Depot verifies co-scrubs against the roster in **its own compiled-in bundle**.
Consequently:

- A **seized canonical** yields denial or staleness — never a forged blessing.
- A **hostile serving node** yields denial; corrupt bytes fail the digest check.
- A **network adversary** yields denial, partition, traffic analysis.
- A **compromised root key** is total compromise under *that root only*; callers
  on a different policy are unaffected.

This is the same property `blob_swarm` already relies on, and it is the entire
reason the root is baked rather than fetched. Depot may run on infrastructure
nobody trusts — that is the point.

**Out of scope:** a compromised Depot binary. Addressed by whatever attests Depot
itself, and note the bootstrap honestly — the first Depot binary a user obtains
cannot have been fetched through Depot.

---

## 5. Obtaining the blessed-key set

### 5.1 Via load-bearing request

Depot fetches the **load-bearing closure of its root policy**:

```
root policy (baked accord roster)
  → key records carrying infra:attest, with co-scrubs
    → the V104 tombstones that withdraw them
```

The tombstones arrive **for the right reason, not as a special case**: a
withdrawal changes the answer Depot exists to give, so it is load-bearing by the
same predicate that pulled the record it retracts.

A "list every `infra:attest` key" endpoint would be wrong. It ships a set that
**can only grow**, and whoever writes the consumer has to remember to ask for
tombstones separately.

`[BLOCKED]` **CIRISPersist#662** — remote form of `is_load_bearing`, evaluated
for a caller-supplied root policy.
`[BLOCKED]` **CIRISEdge#469** — the wire carriage, receive-axis by *purpose*
rather than *subject*.

### 5.2 Why not the subject Pull (CIRISEdge#462)

`pull_subject_testimony(peer, subject)` is fail-closed to the subject, correctly.
**Depot has no subject.** No fed-ID, no owner-binding, no rows about it. The
receive axis answers *"what is about me"*; Depot's question is *"what is
load-bearing for the answer I exist to give"*. Different question, same plane.

### 5.3 Transport

Cloudflare Workers cannot speak Reticulum. Depot fetches over **HTTP from a
canonical's read API**. That is not a compromise — the canonical is an untrusted
carrier either way (§4), so the transport carries no trust and HTTP is simply
cheaper. It also removes the draft's `wasm` bridged-transport problem entirely:
there is nothing to bridge.

---

## 6. Freshness — the part that decides whether revocation is real

### 6.1 Two cadences

| What | Interval | Cost |
|---|---|---|
| Sequence check (`since` = current pin) | **60s** | empty reply when unchanged |
| Full closure fetch | **only when the sequence moves** | rare |

Rationale for 60s: the revocation window is `notice + ceremony + refresh`, and
the **ceremony dominates** — withdrawing a blessed key is a 2-of-3 accord act
requiring two humans and their hardware tokens, realistically hours. A cadence an
order of magnitude below the fastest realistic ceremony is sufficient; below that
it buys nothing and multiplies canonical load across every Depot instance.

May relax to 300s if canonical load argues for it. Must not exceed the ceremony
floor.

### 6.2 Anti-rollback pin — DURABILITY IS THE REQUIREMENT

Depot persists the highest per-`(kind, signer)` sequence it has seen and
**refuses any closure below it**.

> **The pin MUST live in durable, shared storage — never in process or isolate
> memory.**

On Cloudflare this means KV or a Durable Object, written by the scheduled worker,
read by request workers. On a container it means a volume that survives restart.

This is not an optimisation. **If the pin lives in the isolate, it resets on
every cold start**, and an adversary does not need to defeat it — they wait for
isolate churn and serve a validly-signed *older* snapshot to a Depot that has
forgotten it ever saw a newer one. Worker isolates are recycled constantly and
unpredictably, so this is a routine event, not an edge case.

Rules:

- Compare-and-write on **update**, not on read.
- The snapshot is not servable until its pin is durably written.
- A closure whose sequence is **below** the pin is refused and logged as a
  rollback attempt — it is not a stale-data condition, it is an attack signature.
- The pin is monotonic per `(kind, signer)`; it never decreases, including across
  redeploys.

`[OPEN]` Pin reset procedure for a legitimate root rotation, which is the one
case where a lower sequence is valid. Must be an explicit operator act, never
automatic.

### 6.3 Staleness ceiling — Depot fails closed eventually

A Depot that cannot refresh must not serve forever.

- **Ceiling: 24h.** Past it, Depot **stops serving artifacts** and reports its
  condition. `[OPEN]` confirm 24h against real canonical availability.
- Below the ceiling it serves normally.
- **Snapshot age and pin are exposed on every response** — an HTTP header, and in
  the PEP 691 JSON. A caller who cares can decide for itself; an operator can
  alarm on age across the fleet rather than discovering a wedged Depot by
  accident.

The reasoning, since both alternatives are defensible and both are worse:

- *Serve indefinitely* → an adversary who can partition a Depot has suppressed
  revocation for as long as they hold the partition.
- *Refuse immediately* → a canonical outage takes down the whole distribution
  surface, which is the single-provider dependency Depot exists to remove.

Bounded-and-legible keeps the failure honest: a Depot that cannot reach the mesh
**says so**, rather than quietly serving yesterday's trust root as today's.

The website and other public reads `[OPEN]` may reasonably outlive the artifact
ceiling — decide per surface; the ceiling above is about *artifacts*.

### 6.4 Caching

Verified artifacts are cached by content address. The cache is **trust-neutral**:
everything is re-verified against a manifest, so a poisoned cache yields denial,
not substitution.

Offline: fully-cached requests succeed with no mesh contact, subject to §6.3.

---

## 7. Caller-facing surface

### 7.1 PyPI replacement

Serve a **PEP 503** simple index, and the **PEP 691** JSON form. Callers point at
it with `--index-url`.

`pip` expects HTTPS. For a localhost daemon this means either a locally-generated
certificate or plain HTTP on loopback with `--trusted-host`. **Take the second
and document why:** transport security here is decorative, because the artifact is
verified by attestation rather than by the channel. State that explicitly in the
docs or every reviewer will file it as a bug.

`[OPEN]` Is the simple-index view synthesised from manifests at request time, or
is an index-shaped projection part of the manifest format?

### 7.2 GitHub Releases replacement

Stable download URLs shaped for existing installer scripts and `curl` flows.

### 7.3 URL grammar is CEWP's, not Depot's

`[BLOCKED]` **CEWP#5** — the CEWP URI/URL standard.

Depot does **not** define URL grammar. A URI scheme for CEWP identities is a
platform concern, and if the first consumer invents it, every later consumer
inherits a grammar shaped by that consumer's accidents — the same argument as §2
(build on the substrate, do not re-implement it).

What Depot contributes is the forcing constraint and a starting position, both
now recorded on CEWP#5:

**The constraint.** `pip --index-url` takes exactly one URL — no negotiation, no
interactive choice — and so does `curl` in an installer script. Therefore **the
trust root must be expressible in the path.** Any design where the root is
implied by policy order is unusable, because the caller cannot express which root
they meant. Policy order decides which roots Depot serves *at all*; it cannot
decide which one a request resolves under.

**The expected shape**, pending the standard:

```
/r/<root>/simple/<project>/      PEP 503 index, per root
/r/<root>/artifact/<sha256>      content-addressed
```

where `<root>` is a destination hash, or a policy-scoped alias that resolves to
one. Hashes are the names; aliases are conveniences scoped to a policy, never
global — CEWP#5 has the reasoning (Zooko, and why a name authority over roots
would be a trust root above the trust roots).

**What Depot must do regardless of how the grammar lands:**

- Serve the resolved **root hash in the response** for any alias-bearing request,
  so a caller can pin the hash and stop trusting the alias.
- **Refuse an ambiguous alias** rather than resolve it, if two roots in the
  policy claim the same name — naming both, so the operator can disambiguate.
  Refusing to choose beats choosing silently.
- Put the root in the **artifact** URL as well as the index URL. An artifact URL
  harvested from an index must be verifiable standalone.

### 7.4 The trusted-root listing (§3.3's "offer a choice")

Depot publishes its own policy as a first-class read — a page and a JSON
endpoint — listing every root it will serve, with hash, any attested aliases, and
who co-signed those attestations. This is the surface from which a user copies
the URL they want.

It is **descriptive, not authoritative**: Depot is publishing what it was
compiled with, and every claim on it is verifiable against the roots themselves.

---

## 8. Deployment profiles

| Profile | Fetch transport | Caller surface | Use |
|---|---|---|---|
| `depot-worker` | HTTPS to canonical | CF Worker | Public web, artifact URLs |
| `depot-container` | HTTPS to canonical | HTTP listener | Self-hosted, air-gap staging |
| `depot-cli` | HTTPS to canonical | stdout / filesystem | CI, scripted fetch |

All three are the **same verification path**. Profiles differ only in where the
snapshot and pin are stored and how requests arrive.

**Recommendation:** make the profile a **compile-time** feature selection. The
read-only claim then reads "the write path is not in this binary", which is
auditable by someone who does not trust the operator's configuration. Depot is
the only CIRIS component exposed to anonymous callers, which is where that
distinction earns its cost.

---

## 9. Open questions, consolidated

1. Multi-root policy semantics (§3.3) — highest priority.
2. Cross-root name collisions — **CEWP#5**, not decided here (§3.3, §7.3).
3. Thin/wasm compilation of the substrate (§2.1) — **raise to CIRISServer, do
   not work around.**
4. Pin reset for legitimate root rotation (§6.2).
5. Staleness ceiling value, and whether non-artifact surfaces share it (§6.3).
6. Simple-index synthesised vs native (§7.1).
7. URL grammar — **CEWP#5**, not decided here (§7.3).
8. Root revocation and rotation generally.

## 10. Upstream dependencies

| Issue | What |
|---|---|
| CIRISPersist#662 | Remote `is_load_bearing` for a caller-supplied root policy |
| CIRISEdge#469 | Receive-axis carriage by purpose |
| CEWP#5 | The URI/URL standard — root-in-path, alias scoping, artifact addressing. Note: CEWP is ~7 weeks behind the running substrate (persist v11.5.0 → v30.11.0, CC 0.4 → CC 1.0-RC2), so a standard drafted against its current model would likely encode a root as a KEY rather than a FAMILY and have no way to express effective-vs-stored validity. Both are already wrong at the substrate. |
| CIRISServer *(unfiled)* | Role-checking artifact verifier (§3.2 gap) — file when the above settle; the consumer should not fix the contract |

# CIRISDepot

A thin, stateless, read-only shim that serves CIRIS content over ordinary HTTP —
from Cloudflare Workers, or any disposable container.

It ships with a **baked trust root** (by default the humanity accord) and serves
an artifact only if that artifact's signature chains back to that root through an
accord-blessed build-signing key.

It exists so CIRIS can stop depending on GitHub Releases, PyPI, and Cloudflare as
sources of truth.

---

## Status

**Draft spec, no implementation.** See [`SPEC.md`](SPEC.md).

Three upstream dependencies are filed and unresolved:

- **CIRISPersist#662** — remote form of `is_load_bearing`, evaluated for a
  caller-supplied root policy
- **CIRISEdge#469** — the wire carriage: receive-axis by *purpose* rather than
  *subject*
- **CEWP#5** — the URI/URL standard. Depot does not define URL grammar; that is a
  platform concern, and a scheme invented by the first consumer bakes in that
  consumer's accidents. Depot contributes the forcing constraint
  (`pip --index-url` takes exactly one URL, so the trust root must be in the
  path) and a starting position.

Holding for the next verify / persist / edge cut.

---

## The three things to read first

**Depot is not the artifact store.** The CIRIS node is, on top of the mesh.
Depot holds nothing authoritative — a verified snapshot, a pin, a byte cache.
Everything it serves it can re-derive.

**Depot may run on infrastructure nobody trusts.** It verifies co-scrubs against
the roster compiled into it, so a seized canonical or a hostile serving node
yields denial or staleness — never a forged blessing. That is why the root is
baked rather than fetched.

**Build on `ciris-server`; do not re-implement it.** A second implementation of
hybrid verification is a second thing to get wrong, and it fails silently: a
Depot that verifies *slightly* differently from the substrate accepts or rejects
artifacts the mesh does not, and no test finds out.

---

## If the substrate will not compile thin, raise it — do not work around it

Depot's targets are hostile to bloat. Cloudflare Workers have hard size and CPU
ceilings, and `wasm32` support across the triple is **not established**.

If a thin compilation is not achievable — the crate graph drags in transports or
storage backends Depot does not need, the wasm target does not build, the
artifact exceeds the Worker ceiling — **file it against `CIRISServer`.** It will
be fixed at the substrate tier.

The correct outcome is feature gates, a thinner default feature set, or a
verification-only crate. **Not a fork, and not a reimplementation living here.**
A read-only verifying consumer is a first-class shape for the substrate, and if
the substrate cannot express it, the substrate is wrong.

Report with: the target, the failing constraint (size / build / API), and the
minimum surface actually needed.

---

## The two properties that are easy to get wrong

Both are in [`SPEC.md`](SPEC.md) §6, and both decide whether revocation is real
rather than intended.

**The anti-rollback pin must be durable.** If it lives in process or isolate
memory it resets on every cold start — and an adversary does not need to defeat
it, they wait for isolate churn and serve a validly-signed *older* snapshot to a
Depot that has forgotten it saw a newer one. Worker isolates recycle constantly;
this is routine, not an edge case.

**Depot must fail closed eventually.** A Depot that cannot refresh stops serving
artifacts after the staleness ceiling, and exposes its snapshot age on every
response. Serving indefinitely lets anyone who can partition a Depot suppress
revocation for as long as they hold the partition; refusing immediately makes a
canonical outage a total outage. Bounded and legible is the honest middle.

---

## Layout

```
SPEC.md    the specification
README.md  this file
```

---

## License and ethical use

CIRISDepot is licensed under the **GNU AGPL-3.0** (see `LICENSE`). This project is intended
for **ethical use cases only**, as understood by the
[CIRIS Constitution](https://github.com/CIRISAI/CIRISConstitution). We state precisely how
that intention binds, because pretending a copyright license can carry it would be false:

- **The code license is pure AGPL-3.0, with no added restrictions.** The AGPL grants its
  freedoms without discrimination by field of use, and its terms (§7, §10) do not permit
  bolting an ethics clause onto it; a license modified to do so would no longer be the AGPL
  and would be incompatible with the ecosystem this project belongs to. The AGPL's network
  copyleft is itself the structural safeguard we rely on most: anyone operating a modified
  CIRISDepot as a service must offer its source to that service's users.
- **The name is where the ethics gate is enforceable.** "CIRISDepot" and the CIRIS marks
  (CIRIS is a trademark of CIRIS L3C) may be used only by deployments consistent with the
  CIRIS Constitution. Forks are welcome under the AGPL; calling an unethical deployment by
  this project's name is not.
- **The community is governed by the Constitution.** Contribution, maintainer support,
  partnership, and any commercial licensing beyond the AGPL are extended only to
  Constitution-aligned uses, at the maintainers' discretion.

If your use case needs a grant the AGPL does not give, the ethical-use review IS the
licensing conversation: contact the maintainers.

The license identifier is `AGPL-3.0-or-later`.

Copyleft is load-bearing here rather than incidental: Depot is the surface a user
reaches when they want CIRIS artifacts *without* trusting a provider. A modified
Depot that quietly widens its trust policy — or drops the staleness ceiling, or
holds the anti-rollback pin in memory — looks identical from outside and defeats
the entire point. AGPL means anyone running one has to be able to say what they
changed.

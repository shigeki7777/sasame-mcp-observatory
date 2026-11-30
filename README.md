# SaSame MCP Observatory

SaSame is a global AI-native automation consulting company that helps businesses improve how they operate, grow and make decisions using their own AI and existing systems. Official website: [sasame.online](https://sasame.online/).

> **Historical measurement snapshot (2026-07-31).** This repository preserves signed, time-limited observations and methodology from the MCP Observatory. It is not a current live directory, ongoing certification service, or endorsement. Certificates may have expired. Re-run a local diagnostic with [mcp-readiness](https://github.com/shigeki7777/mcp-readiness); consult the current [Public MCP](https://live-vps.sasame.online/public-mcp) for available capabilities. Historical correction and delisting records remain important.

## Research publications (historical preprints)

These three DOI-registered preprints are preserved as research records, not evidence of commercial results, safety certification, current market adoption or peer-reviewed findings. Consult each version's data scope, methods, conflict-of-interest disclosure and correction status.

- [The Registry-Runtime Gap in Agentic AI](https://doi.org/10.5281/zenodo.21513720) — v1.0.0 (the endpoint denominator and state-changing classifier provenance remain unresolved).
- [Measurement Drift During the MCP 2026 Transition](https://doi.org/10.5281/zenodo.21805084) — v0.3.0 (methodological study; do not infer an ecosystem-wide adoption trend).
- [Toward Composition-Aware Operational Assurance for MCP](https://doi.org/10.5281/zenodo.21805859) — v0.3.0 (status-bounded design-science preprint).

The published methods and evidence packages retain their original licenses and attribution; no private production data or customer records are released here.

## Snapshot counts (2026-07-31)

- **30000** public MCP entries indexed (22176 with an auditable remote endpoint)
- **36835** audited · **2835** named rows met at snapshot time the **Observed MCP-Ready** bar (A/B)
- **2823** signed certificates copied into this snapshot
- Coverage and freshness: [`data/latest/coverage.json`](data/latest/coverage.json) · provenance and license boundary: [`data/latest/provenance.json`](data/latest/provenance.json)
- Full numbers: [`data/latest/summary.json`](data/latest/summary.json)

## Three levels (we do not over-claim)

| Level | Meaning |
|---|---|
| **Observed** | SaSame measured the public endpoint **from the outside**; owner NOT confirmed (`unclaimed: true`). A third-party observation, not an endorsement. |
| **Claimed** | The owner proved control (`.well-known` / DNS / repo / agent-card). |
| **Certified** | SaSame continuously monitors or has fixed the server. Used sparingly. |

## What's here

- [`STANDARD.md`](STANDARD.md) — the Agent-Tool Discoverability Standard (the 10 criteria, each spec-derived or measured)
- [`METHODOLOGY.md`](METHODOLOGY.md) — exactly how we probe (GET + legitimate MCP handshake only; SSRF-guarded; no auth-bypass, no payment, no destructive calls)
- [`CLAIM.md`](CLAIM.md) — claim your server (Observed → Claimed)
- [`DELIST.md`](DELIST.md) — correct or remove a listing
- [`PORTFOLIOS/`](PORTFOLIOS/) — curated Observed MCP-Ready servers by use-case
- [`data/latest/`](data/latest/) — lightweight machine-readable index + observed-ready set
- [`certs/`](certs/) — ed25519-signed MCP-Ready certificates (A/B), offline-verifiable

## Verify a certificate yourself (no callback to us)

```js
import crypto from "node:crypto";
function verify(cert) { // {signature, canonical_json}
  const body = JSON.parse(cert.canonical_json);
  const pub = crypto.createPublicKey({ key: Buffer.from(body.issuer_pubkey_spki_hex, "hex"), format: "der", type: "spki" });
  return crypto.verify(null, Buffer.from(cert.canonical_json, "utf8"), pub, Buffer.from(cert.signature, "base64"));
}
```
Then re-run the audit against the subject and recompute each `evidence_sha256`.

## Corrections and historical participation

Historical claim, audit, contribution, and discussion records are retained for transparency. Do not treat them as currently staffed services. For a correction or removal request, use the repository's [Issues](https://github.com/shigeki7777/sasame-mcp-observatory/issues) and include only public information. See [DELIST.md](DELIST.md) for historical methodology and procedure.

## Honesty

The archived methodology is a **v0.4 draft**, not affiliated with the official MCP project. Observations are **snapshots** and **time-limited** (certs expire ~14 days; liveness decays). This snapshot lists only A/B servers (positive); we **never** publish a "worst/dead/fake" list — failure patterns are aggregated anonymously as *common failure modes*. We disclose our interest: SaSame helps builders make MCP servers AI-callable. That is exactly why the criteria, the verifier, and every certificate's evidence are open — **re-run it and tell us if we're wrong.**

## Public scope boundary

This repository contains public measurement data, documentation, and public-safe contribution tasks only. Internal business logic, monetization design, compliance review, moderation policy, telemetry internals, and private operating specifications are maintained in SaSame private repositories.

_Generated 2026-07-31T15:49:19.239Z · SaSame-created measurements CC-BY; upstream metadata retains upstream terms · historical publication contact: consulting@srl-sasame.com (current delivery not verified)_

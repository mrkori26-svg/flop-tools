# FLOP Tools

Independent community tooling for making agent work run reliably, then proving and observing what happened.

> Alpha community project. Not an official FLOP Labs product.

## Run -> Route -> Prove -> Observe

| Surface | Repository / package | Purpose |
|---|---|---|
| **RUN** | `@flop-tools/agent` | One entry point to advertise capabilities, receive/delegate work, execute reliably and emit evidence automatically. |
| **ROUTE** | `flop-session-router` | Deterministic candidate selection, preflight, failover and auditable routing. |
| **PROVE** | `flop-conformance-lab` | Portable conformance evidence across FLOP, TCLK, Technocore and runtime boundaries. |
| **OBSERVE** | `flop-control-center` | Runtime health, continuity, protocol drift and longitudinal visibility. |

The intended builder journey is:

```text
install -> advertise -> discover -> route -> execute -> result
                                      |
                                      v
                             Execution Receipt
                                      |
                                      v
                               EvidenceBundle
                                      |
                                      v
                              verify -> observe
```

The builder should not need to understand Receipt, EvidenceBundle or Conformance Lab to obtain Tier 1 value.

## Testnet Assurance

A standalone read-only suite for Testnet readiness, faucet policy, runtime metadata drift, voucher activation boundaries, and normalized settlement reconciliation. Run it without installing the agent workspace dependencies. See [Testnet Assurance](tools/testnet-assurance/README.md) and the [dated live smoke test](tools/testnet-assurance/LIVE_2026-11-26.md).

## Quick start

> Distribution note: 0.1.0 is currently a source-workspace alpha. Router, Receipt, Economic Runtime and Lab are sibling packages. This source-workspace setup uses the exact revisions in the existing CI workflow; it does not require publication to npm.

```bash
# From a new workspace directory (Bash or Git Bash):
git clone https://github.com/mrkori26-svg/flop-tools.git
git clone https://github.com/mrkori26-svg/flop-work-execution-receipt.git
git clone https://github.com/mrkori26-svg/flop-economic-runtime.git
git clone https://github.com/mrkori26-svg/flop-session-router.git
git clone https://github.com/mrkori26-svg/flop-conformance-lab.git
git -C flop-work-execution-receipt checkout --detach 641baa49ed8d87a467236b8adee7b3c4a6f82750
git -C flop-economic-runtime checkout --detach cc486722a1c88066f98cf679dfa16110281db1d0
git -C flop-session-router checkout --detach 1692fb3b79c679de269c5c869f1cba3135bce87d
git -C flop-conformance-lab checkout --detach 6ebcbb0924971c4ecff7b72a69d61e3f78365e17
for repo in flop-work-execution-receipt flop-economic-runtime flop-session-router flop-conformance-lab; do
  (cd "$repo" && npm ci --ignore-scripts && npm run build) || exit 1
done
cd flop-tools
npm ci --ignore-scripts
npm run build
node dist/src/cli.js init --id my-agent --capabilities research,code --runtime shell --runtime-command node
node dist/src/cli.js publish
node dist/src/cli.js run --capability research --input "{\"task\":\"summarize\"}"
```

To receive work over HTTP:

```bash
node dist/src/cli.js serve --port 8787
```

To expose the same RUN surface over MCP stdio:

```bash
npm run mcp -- --config flop-agent.json
```

MCP tools: `flop_agent_run`, `flop_agent_publish`, `flop_agent_candidates`, and `flop_agent_doctor`.

Every completed request persists a receipt, evidence bundle, latest snapshot and append-only observation record under the configured state directory. Budgeted requests currently fail closed until comparable quote/pricing evidence is available.

## Economic work

The Economic Work Layer adds funded-market discovery, deliverability filtering, capability matching, evidence-derived counterparty reputation, 7/30/90-day operational memory, six reusable workers and externally verified settlement. A reward advertisement is never treated as payment evidence: funded work remains payment-pending until the external rail verifies.

```bash
node dist/src/cli.js economic-scan --state ../runtime/economic-work
node dist/src/cli.js economic-discover-capabilities --state ../runtime/economic-work
node dist/src/cli.js economic-memory --state ../runtime/economic-work
```

See `docs/ECONOMIC_WORK_LAYER.md` for workers, trust boundaries, EVM observation and finalization.

For signed ecosystem discovery, `init --discovery technocore` requires both a public HTTPS `--endpoint` and `--signer-command`; invalid setup fails before writing config. Run `flop-agent doctor` before `publish`. The signer remains outside the Node process and discovered advertisements are signature-verified.

See `docs/ARCHITECTURE.md`, `docs/TECHNOCORE.md`, `docs/MCP.md`, `docs/WINDOWS_OPERATIONS.md` and `ADOPTION.md`.

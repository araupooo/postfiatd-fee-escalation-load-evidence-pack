# Postfiatd fee escalation and load evidence pack

Date: 2026-12-20. Pinned postfiatd `0085a1ff885d6a446369cf73a4430f75af22be55`.
Labels: verified (local model/pinned text), documented-only, unproven.

## Protocol map
| Area | Source | Rule | Label |
|---|---|---|---|
| base fee level | `src/xrpld/app/misc/FeeEscalation.md:17-90` | base level 256 = 10 drops reference tx | verified constants/model |
| escalation formula | FeeEscalation.md:17-90 | required = lastLedgerMedianFeeLevel * txInOpen^2 / limit^2 past limit; median floor 128,000 | verified formula model; doc worked example documented-only (counting differs from raw formula) |
| queue | FeeEscalation.md Transaction Queue; `src/xrpld/app/misc/TxQ.h:100` | lower-fee tx queue for next ledger; minimumEscalationMultiplier = baseLevel*500 = 128,000 | verified constants/model |
| load tracking | `src/xrpld/app/misc/LoadFeeTrack.h:44` LoadFeeTrack | server load factor scaling | documented-only |
| amendment gating | `src/xrpld/rpc/detail/Handler.h:82` | rpcAMENDMENT_BLOCKED when blocked+condition | verified model |

## Negative cases
underpriced (queued vs applied), queue-full rejection, fee-spike formula (tx8 level 227555, tx20 1422222 at limit 6/median floor), duplicate transaction, expired last-ledger-sequence, amendment-blocked — verified local model in logs/harness.json. Live load behavior unproven.

## What this does not prove
No live network/load test; consensus-health limit dynamics, queue prioritization under contention, starvation in production unproven.

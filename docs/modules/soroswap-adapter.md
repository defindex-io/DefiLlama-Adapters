# Soroswap Adapter

**Source:** `projects/soroswap/`

## Purpose

Reports Soroswap AMM TVL on Stellar: for each pool in a hardcoded list it asks stellar.expert for the contract's USD value and sums them. This file is upstream code that arrived through DefiLlama PRs, not a fork-only change.

## Gotchas & invariants

- **Changes belong upstream.** Edit this adapter through a PR to `DefiLlama/DefiLlama-Adapters`, not a fork-only commit. The fork lags upstream, so check upstream's current version of this file before changing it here (see [fork-workflow.md](fork-workflow.md)).
- **The pool list is manual.** `pools` is a literal list of mainnet contract IDs; nothing discovers pools from the factory. A new pool contributes nothing until it is added, so reported TVL is a lower bound.
- **It reports USD, not token balances.** `api.addUSDValue(data.total / 1e7)` adds a raw USD number (stellar.expert values use Stellar's 7-decimal fixed point), bypassing DefiLlama's token pricing.
- **No `misrepresentedTokens` flag.** DefiLlama uses that flag to mark TVL given as USD rather than priced balances. `projects/stellarx/`, which also uses `addUSDValue`, sets it; this adapter does not. The harness doesn't enforce it, so it is a listing-accuracy gap, not a test failure. Confirm with upstream before adding it, since it changes how the protocol is displayed.
- **One failure aborts the run.** There is no `try/catch` (unlike the DeFindex adapter): a single failing stellar.expert request or bad pool ID throws and fails all pools.
- **Current value only.** No `timetravel` or `start` export, and stellar.expert `/value` returns current state, so passing a timestamp to the harness is pointless.

## Contracts with other modules

- **stellar.expert** `GET /explorer/public/contract/<id>/value` must return a `total` in 7-decimal USD. Third party, unauthenticated.
- Uses `axios` directly rather than the shared `get` helper, so it does not get that helper's error wrapping.

## Testing

No unit test. Needs network access:

```bash
node test.js projects/soroswap/index.js
```

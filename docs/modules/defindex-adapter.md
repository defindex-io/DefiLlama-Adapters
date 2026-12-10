# DeFindex Adapter

**Source:** `projects/defindex/`

## Purpose

Reports DeFindex vault TVL on Stellar by asking the DeFindex API for an aggregated asset balance map and handing it to DefiLlama's pricing. It reads no chain state itself. It is not the adapter defillama.com runs today: read the first gotcha before touching it.

## Gotchas & invariants

- **Upstream already ships a different `projects/defindex/index.js`, and ours would replace it.** Upstream's version discovers vaults from `api.defindex.io/vault/discover?network=mainnet` (via `getConfig`) and reads each one on-chain with `callSoroban(vault, 'fetch_total_managed_funds')`, with no `timetravel` and no `start`. That is what DefiLlama runs. The API's `GET /tvl` reports several times more TVL than upstream's on-chain read, almost all of it in a single USDC entry, so merging ours as-is would put a large step change on the public chart. Why `/tvl` disagrees with on-chain managed funds is owned by the DeFindex API, not this repo, and is _TBD, unverified_ here. Reconcile the two numbers before opening an upstream PR.
- **Failures report zero, not an error.** `tvl` wraps the fetch and the loop in a `try/catch` that only logs `Error fetching DeFindex TVL:`. The catch exists because `get` from `projects/helper/http.js` throws on any non-2xx and an unhandled throw fails the whole run. The cost: a rate limit, DNS blip or 500 looks exactly like "DeFindex has no TVL". Check the log for that message before suspecting the protocol.
- **No retry.** `get` does a single axios call. A `getWithRetry` wrapper exists only on the unmerged branch `origin/feat/defindex-timetravel`; reuse it rather than re-deriving one. Its comment advertises 1s/2s/4s/8s backoff, but with `retries = 3` the loop only sleeps after attempts 0-2, so the real waits are 1s/2s/4s.
- **`network=mainnet` is deliberately not sent.** The API defaults to mainnet: `GET /tvl` and `GET /tvl?network=mainnet` return byte-identical bodies. Don't add the parameter.
- **Asset keys are set by the API and passed through untouched.** `/tvl` keys are Stellar SAC contract IDs (uppercase `C…`, 56 chars), not the `CODE-ISSUER-N` form `projects/helper/chain/stellar.js` uses. `coins.llama.fi` prices them at 7 decimals. `stellar` is in `caseSensitiveChains` (`projects/helper/tokenMapping.js`), so keys reach the price API with their original casing. Amounts arrive as JSON strings, which `api.add` accepts.
- **`start` is a hard floor.** `DAY_ONE` is DeFindex mainnet day one. Lowering it makes DefiLlama request timestamps the API cannot reconstruct.
- **The harness always sets `api.timestamp`** (`getTvl` in `test.js` builds the `ChainApi` with one), so locally the `?timestamp=` branch is the one that runs, even with no date argument.
- **No npm packages for this adapter.** Upstream rejects project-specific dependencies (`README.md`, "Adapter rules") and CI fails a PR that touches `package.json` or `package-lock.json`.

## Contracts with other modules

- **DeFindex API `GET /tvl[?timestamp=<unix>]`** must return `{ tvl: { <assetId>: <amount> } }`. If that shape changes or the endpoint goes down, the adapter silently reports zero (see above). The contract is owned outside this repo.
- **DefiLlama pricing** (`computeTVL` in `test.js`, `coins.llama.fi` in production) resolves every key. A key it can't price adds nothing to USD TVL and the run still passes (the harness lists it as unknown).

## Testing

No unit test. Run through the shared harness; both calls hit the live DeFindex and DefiLlama price APIs:

```bash
node test.js projects/defindex/index.js             # current TVL
node test.js projects/defindex/index.js <unix-ts>   # historical, exercises timetravel
```

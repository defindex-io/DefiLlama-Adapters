# Fork Workflow

**Source:** repo root (`test.js`, `package.json`, `README.md`, `.github/workflows/`)

## Purpose

This repo is a fork of `DefiLlama/DefiLlama-Adapters` used to develop and test the DeFindex and Soroswap TVL adapters before sending them upstream. This doc covers what every adapter shares: the local runner, the export contract it enforces, CI, and how the fork sits relative to upstream. Third-party adapters under `projects/` are out of scope.

## Gotchas & invariants

### Fork and upstream

- **No `upstream` remote and no automated sync.** The only remote is `origin` (the fork). To sync, add `DefiLlama/DefiLlama-Adapters` as a remote yourself or use GitHub's fork sync; no workflow or script does it.
- **The fork lags upstream.** Any claim about "what upstream has" must be checked against `github.com/DefiLlama/DefiLlama-Adapters`, not this tree.
- **Upstream ships its own, different `projects/defindex/index.js`.** The fork's version would replace a live adapter, not add one. See [defindex-adapter.md](defindex-adapter.md).
- **`.github/workflows/alert.yml` curls upstream's refresh hook on every push to `main`.** It is upstream's deployment hook and does nothing useful for the fork; expect it to fail or no-op.

### Adapter export contract (enforced by `test.js`)

- Chain keys must be in `projects/helper/chains.json` and match `/^[a-z0-9_]+$/`.
- Every other export key must be in `projects/helper/whitelistedExportKeys.json`; an unlisted key fails the run.
- `tvl`, `staking`, `pool2`, `borrowed`, `treasury`, `offers` and `vesting` must sit inside a chain key, never at the module root.
- The module directory name must start with a lowercase letter unless `LLAMA_RUN_LOCAL` is set.
- A literal `usd` balance key is rejected; use `api.addUSDValue()`.
- `getTvl` throws if the computed TVL is not a number, which is what turns a broken adapter into a failing CI run.

### Pricing and keys

- `buildPricesGetQueries` uses `coins.llama.fi` historical prices only when the timestamp is more than 30 minutes old; otherwise current prices.
- `normalizeAddress` (`projects/helper/tokenMapping.js`) lowercases token keys except on `caseSensitiveChains`, which includes `stellar`. Pass Stellar asset IDs through with exact casing.
- `@defillama/sdk` is `latest` in `package.json`, not pinned: `ChainApi`, `api.add` and `api.addUSDValue` can change behaviour with no repo change.

### CI and dependencies

- **Never touch `package.json` or `package-lock.json` in an adapter PR.** `.github/workflows/test.yml` fails the run and comments on the PR if either is modified. `README.md` also forbids project-specific npm packages, so use plain HTTP (`projects/helper/http.js` or `axios`).
- **CI only runs changed adapters.** `test.yml` builds the list from the PR's modified and added files, so a green PR says nothing about an adapter it didn't touch.
- **Every run hits the network.** No offline or fixture mode exists; `node test.js` calls the protocol's API and the DefiLlama price API for real.
- **Don't edit third-party adapters** under `projects/` to make something pass.

## Testing

```bash
node test.js projects/<name>/index.js              # current timestamp
node test.js projects/<name>/index.js 1729080692   # unix timestamp
node test.js projects/<name>/index.js <date>       # a YYYY-MM-DD date
npm run lint                                       # eslint -c eslint.config.js .
```

`npm test` is not wired up (it echoes an error and exits 1); `test.js` is a live integration runner, not a test framework. `npm run build` writes the gitignored `scripts/tvlModules.json` and isn't needed to run one adapter.

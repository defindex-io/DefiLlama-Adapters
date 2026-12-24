# DeFiLlama-Adapters (our fork)

Public fork of `DefiLlama/DefiLlama-Adapters`, used to try changes to the DeFindex and Soroswap TVL adapters
before proposing them upstream. Nothing deploys from here: defillama.com runs upstream's `main`, and this fork
is thousands of commits behind it.

## Before you change an adapter

- **Both of our adapters differ from the live ones.** Read upstream's current file on GitHub first. Upstream's
  `projects/defindex/index.js` lists vaults with the DeFindex API's `GET /vault/discover` and reads each one
  on chain. Ours takes the total from `GET /tvl`, and merging it would replace the live adapter. Upstream's
  `projects/soroswap/index.js` reads every pool from the factory; ours is an old hardcoded list.
- Upstream wants TVL computed from chain data, not taken from a protocol's API.
- **Never open an upstream PR from this fork's `main`.** It carries this file and `docs/modules/`, which would
  go into the PR. Branch from upstream (there is no `upstream` remote) and copy only the adapter:
  `git fetch https://github.com/DefiLlama/DefiLlama-Adapters main && git switch -c <branch> FETCH_HEAD`
- Don't touch `package.json` or a lockfile, or add an npm package: upstream's CI or reviewers refuse the PR.
- Every other adapter under `projects/` belongs to upstream. Don't fix, lint or document it.

## Commands

- `node test.js projects/defindex/index.js` runs one adapter, optionally with a unix timestamp or a
  `YYYY-MM-DD` date after it. It calls live APIs; there is no offline mode, and `npm test` always fails.
- Our DeFindex adapter catches every error, so a failed request passes the run with a TVL of 0. Look for
  `Error fetching DeFindex TVL` in the output.
- `npm run lint` checks the whole repo.

## Module docs

`docs/modules/README.md` routes each source path to one doc. Read only the doc of the module you change.
They hold what the code can't tell you: quirks, invariants, contracts with other modules. When your
change alters one of those, rewrite that line in the same change. No file maps, changelogs or dates,
150 lines max per doc, and never business or private information (partner terms, prices, people, deals).

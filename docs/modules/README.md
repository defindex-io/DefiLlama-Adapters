# Module docs

One doc per module, read only the one you are about to change. Rules: the "Module docs" section of `CLAUDE.md`.

Only PaltaLabs owned adapters and the shared fork tooling get docs. Everything else under `projects/` is upstream third-party code: do not document it.

| Doc | Source | One line |
|---|---|---|
| [defindex-adapter.md](defindex-adapter.md) | `projects/defindex/` | DeFindex vault TVL on Stellar, read from the DeFindex API, with timetravel |
| [soroswap-adapter.md](soroswap-adapter.md) | `projects/soroswap/` | Soroswap AMM TVL on Stellar, summed from a hardcoded pool list via stellar.expert |
| [fork-workflow.md](fork-workflow.md) | repo root (`test.js`, `package.json`, `.github/workflows/`) | How the fork relates to upstream, the export contract `test.js` enforces, CI rules |

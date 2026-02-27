## Saturday 15th

### Repository setup (PV)

- Created `cardano-foundation/cardano-balance-transaction` repo
- Configured release-please (PR [#1][1] auto-opened)

## Monday 16th

### Library extraction (PV)

- Merged [feat: extract balance-tx library from cardano-wallet #2][2] — copied balance-tx source with namespace rename `Internal.Cardano.Write` → `Cardano.Balance.Tx`, replaced all wallet-primitive types with standalone `Cardano.Balance.Tx.Primitive` module, 17 modules, 268 unit tests passing

### Documentation (PV)

- Merged [docs: complete README, MkDocs site, and cabal metadata #3][3] — architecture, module reference, getting started pages, removed outdated plan docs
- Merged [docs: replace ASCII diagrams with mermaid flowcharts #6][6] — pipeline diagram, iteration loop, module dependency graph

### CI and quality (PV)

- Merged [fix: run tests in CI instead of just building them #4][4]
- Merged [fix: enable -Werror and fix all warnings #5][5] — strict warning flags matching cardano-utxo-csmt, removed unused imports and dependencies

[1]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/1
[2]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/2
[3]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/3
[4]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/4
[5]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/5
[6]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/6

## Wednesday 18th

### Node 10.6.2 upgrade (PV)

Issues: [#7][i7], [#9][i9]

- Merged [feat: bump dependencies to cardano-node 10.6.2 #8][8]
- Opened [#7][i7] — add DijkstraEra support for cardano-node 10.6.2
- Opened [#9][i9] — remove cardano-api dependency

### Dependency bounds (PV)

- Opened [fix: relax cardano-addresses lower bound to 4.0.0 #10][10]

[8]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/8
[10]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/10
[i7]: https://github.com/cardano-foundation/cardano-balance-transaction/issues/7
[i9]: https://github.com/cardano-foundation/cardano-balance-transaction/issues/9

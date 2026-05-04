# Logbook — April 2026

## Thursday 2nd

### CI maintenance (PV)

- Opened [Update GitHub Actions to Node.js 24 #16][16]

## Friday 3rd

### CI maintenance (PV)

- Merged [Update GitHub Actions to Node.js 24 #16][16]

### Dijkstra era tracking (PV)

- Opened [#17][i17] — Promote DijkstraEra to RecentEra
- Opened [#18][i18] — Remove temporary cardano-api source-repository-package after CHaP publishes 10.26

## Sunday 5th

### Drop cardano-api (PV)

Major refactor in one push: the library no longer depends on cardano-api. Speckit
artifacts captured the plan, then went through it module by module — `Gen.hs`, `Safe.hs`,
`Sign.hs`, `Tx.hs` all migrated to ledger lenses and ledger-native serialization. The
cardano-api dependency dropped from both library and test surfaces. Replaced cardano-api's
generators with ledger-native equivalents and added CBOR round-trip golden tests (one
test per CBOR file) so the round-trip story is mechanical rather than guessed. Dijkstra
era tests enabled with their own CBOR golden vectors. Project constitution v1.0.0 written.
All 19 speckit tasks closed.

## Wednesday 15th

### Node 10.7.0 / ledger 1.19 / Dijkstra (PV)

Bumped deps to cardano-node 10.7.0, updated the flake CHaP input and nix index-state.
Adapted `RecentEraConstraints` to the ledger 1.19 API and made the rest of the library
compile against ledger 1.19 + Dijkstra. Switched tests to ledger testlib generators and
restored Dijkstra expectations.

## Thursday 16th

### RecentEra constraint top-up (PV)

`EqRaw (NativeScript era)` needed to be added to `RecentEraConstraints` after the bump.
Bumped runtime to 10.7.1 in the same window.

## Friday 17th

### SafeToHash constraint (PV)

`SafeToHash (NativeScript era)` added to `RecentEraConstraints` — the second constraint
that ledger 1.19 surfaced.

[16]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/16
[i17]: https://github.com/cardano-foundation/cardano-balance-transaction/issues/17
[i18]: https://github.com/cardano-foundation/cardano-balance-transaction/issues/18

# Logbook — August 2026

> **Week of Aug 24** — cardano-node pin set moved from 11.0.1 to 11.1.0: index-states,
> the 19 freeze-pinned constraints, and flake/CHaP revs bumped, plus the mechanical
> source adaptations the majors force (a ledger-API rename, a DRep-refund callback
> removal, an added `AlonzoEraUTxO` constraint, an exhaustive pattern match extension).
> A toolchain-driven fourmolu 0.20.1.0 whole-tree reformat and a gate v2→v3 ruling
> record the CI gap this uncovered and close it for future slices.

## Tuesday 25th

### Node 11.1.0 pin-set move (PV)

Issue: [#45][i45]

- Merged [chore: move pin set from cardano-node 11.0.1 to 11.1.0 #46][46] — bumped
  `cabal.project` index-states and all 19 freeze-pinned constraints to the node
  11.1.0 values, `flake.nix`/`flake.lock` CHaP and hackage-snapshot revs to match;
  mechanical adaptations for `ConwayRewarding`/`DijkstraRewarding` →
  `...Withdrawing` rename, the dropped DRep-deposit-lookup callback in
  `evalBalanceTxBody`, an added `AlonzoEraUTxO` constraint, and an extended
  `prop_dijkstraContextError` pattern match; includes a separate whole-tree
  fourmolu 0.20.1.0 reformat commit and a gate v2→v3 ruling recording that CI
  checks the whole tree, not just touched files
- Closed [#45][i45]

[46]: https://github.com/cardano-foundation/cardano-balance-transaction/pull/46
[i45]: https://github.com/cardano-foundation/cardano-balance-transaction/issues/45

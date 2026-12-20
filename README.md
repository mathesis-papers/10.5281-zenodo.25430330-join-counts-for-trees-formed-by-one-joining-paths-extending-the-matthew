# Join counts for trees formed by one-joining paths. Extending the Matthew-Eucaristo solution to the question of Pinzon, Pragel, Roberts, Marshall and Strain

**Authors:** Haobo Ma, Wenlin Zhang

We extend the Matthew-Eucaristo classification (December 2026, Theorem 1) for the question of Pinzon, Pragel, Roberts, Marshall and Strain (arXiv:2611.34794v1, §6, p. 9) by determining every possible number of joins in a chain of labeled paths. With singleton blocks the nonpath trees are exactly the open quipus. For blocks of order at least two, a parity obstruction on the path spanning the branch vertices decides feasibility. In either case the attainable counts form an integer interval. Its lower endpoint depends on runs of adjacent branch vertices and its upper endpoint on the longest path containing them.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25430331](https://doi.org/10.5281/zenodo.25430331)
- Concept DOI: [https://doi.org/10.5281/zenodo.25430330](https://doi.org/10.5281/zenodo.25430330)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [pinzon-et-al-2026-one-joined-path-trees](https://mathesis-omega-research.apps.chrono-ai.fun/papers/pinzon-et-al-2026-one-joined-path-trees?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Join counts for trees formed by one-joining paths. Extending the Matthew-Eucaristo solution to the question of Pinzon, Pragel, Roberts, Marshall and Strain. Mathesis, version 2. https://doi.org/10.5281/zenodo.25430331

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/914f3edc9ed058836d4def81f6515e59ec36539b/D5/S3/Combinatorics/Graph/LinearForests/OneJoinedPathTrees.lean) | No public receipt |
| Theorem (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/914f3edc9ed058836d4def81f6515e59ec36539b/D5/S3/Combinatorics/Graph/LinearForests/OneJoinedPathTrees.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/914f3edc9ed058836d4def81f6515e59ec36539b/D5/S3/Combinatorics/Graph/LinearForests/OneJoinedPathTrees.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/914f3edc9ed058836d4def81f6515e59ec36539b/D5/S3/Combinatorics/Graph/LinearForests/OneJoinedPathTrees.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/914f3edc9ed058836d4def81f6515e59ec36539b/D5/S3/Combinatorics/Graph/LinearForests/OneJoinedPathTrees.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.

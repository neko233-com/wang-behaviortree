---
name: wang-behaviortree
description: "Build deterministic behavior-tree nodes with blackboard and running-state ticks."
---

<!-- wang-library-agent-skill:v1 -->
# wang-behaviortree

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-behaviortree`, manifest version `0.1.0`, entry `src/BehaviorTree.wang`.
- Source revision: `214395968ae6ee4e59068383f07738f1c4eadfc3` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/BehaviorTree.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `BehaviorTree = { git = "https://github.com/neko233-com/wang-behaviortree", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import BehaviorTree;`. Do not silently update an existing lock.

## Choose the API

`Sequence`, `Selector`, `Condition`, `Wait`, `Tick`, `Reset`

- Compose nodes with explicit conditions and blackboard updates; inspect Tick success/failure/running and Reset before reuse.

## Boundaries

- Lightweight node runtime, not a general asynchronous AI scheduler; caller owns update loop and game object lifetime.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/BehaviorTree.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/BehaviorTree.test.wang --strict -j 1` and `CWANG=0 wang test tests/BehaviorTree.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

## Canonical ownership contract

Build immutable-by-contract flat templates with `BehaviorTree.NewTree()` and builder methods returning node IDs. Construct a `BehaviorTree.NewRunner(tree, rootId)`; it copies template fields/child IDs once and owns independent per-node state and blackboard (no tick-time tree copy or global state). Child IDs must precede parent, invalid root/child yields failure. Tick/Reset are runner methods, recursive traversal still requires reasonable tree depth; no huge project or asynchronous scheduler claim. Current strict stock0 root/test ownership0, VM2/2 on f8303db4; native not repeated in source-only migration.

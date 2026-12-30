# wang-behaviortree

English | [简体中文](README-CN.md)

Behavior tree runtime with blackboard.

## APIs

- `tree = BehaviorTree.NewTree()`; node builder methods return indices (only earlier child IDs accepted). Nodes: `Sequence`, `Selector`, `Inverter`, `Condition`, `SetValue`, `IncValue`, `Wait`, `Success`, `Failure`
- `runner = BehaviorTree.NewRunner(tree, rootId)`; runner owns an independent flat snapshot and blackboard, with `Set`, `Get`, `Has`.
- `runner.Tick()` returns `success`/`failure`/`running`; `running` resumes from saved child index
- `runner.Reset()` clears running state

## Test

```bash
CWANG=0 wang test tests/*.test.wang
CWANG=0 wang test --native tests/*.test.wang
```

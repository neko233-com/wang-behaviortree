# wang-behaviortree

[English](README.md) | 简体中文

带黑板的行为树运行时。

## API

- `BehaviorTree.NewTree()` 创建模板，节点方法返回索引，仅支持已创建的子节点。节点：`Sequence`、`Selector`、`Inverter`、`Condition`、`SetValue`、`IncValue`、`Wait`、`Success`、`Failure`
- `BehaviorTree.NewRunner(tree, rootId)` 创建独立的扁平状态和黑板，`Set`、`Get`、`Has`。
- `runner.Tick()` 返回 `success`/`failure`/`running`，running 从上次子节点继续
- `runner.Reset()` 清理运行状态

## 测试

```bash
CWANG=0 wang test tests/*.test.wang
CWANG=0 wang test --native tests/*.test.wang
```

# Ledger — 保真审计账本（协议的一个实例）

> 本账本是公开协议（见 `../assurance-protocol/`）的一个实例运行结果。A/B/C/F/N 不代表客观真理，仅代表在当前协议版本与给定物料下的审计输出。任何人可 fork 协议建立独立账本。

## 规则

- **append-only**：错误只能新增 errata 条目，永不原地修改旧条目。
- **人签 commit**：agent 只出草稿。注：首批 commit（2026-12-08）由 agent 代推，规则自下一条条目起执行。
- **失败与成功同等公开**：第一条条目就是失败条目，这是设计，不是事故。

## 条目

见 [`INDEX.md`](INDEX.md)。校验任意条目：

```
python3 ../assurance-protocol/runner/validate.py entries/<entry>.yaml
```

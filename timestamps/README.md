# OpenTimestamps 锚点（阶段 0b，2026-12-09）

- `INDEX-2026-12-09.md`：2026-12-09 账本 INDEX 快照（3 条目：F/C/C）。
- `INDEX-2026-12-09.md.ots.b64`：OpenTimestamps 证明的 base64 编码
  （原始 .ots 为二进制，仓库推送通道仅支持 UTF-8，故编码存放）。

还原与验证：
```
base64 -d INDEX-2026-12-09.md.ots.b64 > INDEX-2026-12-09.md.ots
ots verify INDEX-2026-12-09.md.ots   # 日历聚合后可升级为比特币区块锚定
ots upgrade INDEX-2026-12-09.md.ots  # 数小时后运行以完成链上锚定
```

状态诚实说明：2026-12-09 已提交至 OpenTimestamps 日历服务器并取得
日历见证；比特币区块锚定需等待聚合后 upgrade，未完成前不宣称已上链。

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

核对记录（2026-12-09，由 Claude 完成）：
- 证明文件内记录的摘要 `d8ed71db…517b0d` 等于 git 提交 `2495108` 中 `INDEX.md` 的
  SHA-256（LF 行尾）。注意：在 Windows 上 checkout 后工作区为 CRLF，其 SHA-256
  不同（`4867231c…`），这不是账本内容变化。仓库已加 `.gitattributes`（`eol=lf`），
  验证请以 git 对象或 LF 字节为准。
- 四个日历（btc.calendar.catallaxy.com、alice/bob.btc.calendar.opentimestamps.org、
  finney.calendar.eternitywall.com）对该承诺的升级查询返回 404，即尚未聚合；
  因此本时刻仍未上链。待 `ots upgrade` 成功后再更新本段并推送。

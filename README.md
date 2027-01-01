# icar-remote

iCar Remote 的远程配置仓库：版本更新 / 公告 / 软件停用。

- `remote.dat`：加密后的远程配置（客户端用内置密钥解）。
## 管理台地址（任选一个，打开就能用）

- https://sian-ghb.github.io/icar-remote/  ← 根路径直接进管理台
- https://sian-ghb.github.io/icar-remote/admin.html
- https://github.com/Sian-GHB/icar-remote/blob/main/admin.html （点了会跳 GitHub 的查看页）

管理台分三块：更新页 / 公告页 / 软件停用与报废。填 GitHub Token 后点「加密并写回仓库」，客户端下次联网自动拉取。
- `update.json`：明文备份（仅供人看，客户端读 remote.dat）。

客户端读取地址（已内置）：
`https://cdn.jsdelivr.net/gh/Sian-GHB/icar-remote@main/remote.dat`
备用：`https://fastly.jsdelivr.net/gh/Sian-GHB/icar-remote@main/remote.dat`

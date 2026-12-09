# 鹏飞小红书助手 · 更新包分发

本仓库**只放发版产物**（zip + 签名清单 manifest.json），源码不在这里。

- 代码仓库（私有）：Zpf365/pengfei-xhs-helper
- 客户端启动 20 秒后自动检查：eleases/latest/download/manifest.json
- 公开可下载 ≠ 能白用：没有卡密进不去软件

每个 Release 里固定两个资产：
- PengfeiXHS-x.y.z.zip —— 扁平更新包（Updater 直接替换文件）
- manifest.json —— Ed25519 签名清单（客户端用随包公钥验签）

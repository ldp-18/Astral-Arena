# 安装校验与安全反馈

## 核对下载文件

仅从本项目维护者发布的版本页取得安装包。遇到签名冲突或文件摘要不一致，请停止安装，保留已有应用和数据。

| 项目 | 23.0.0 |
| --- | --- |
| 应用 ID | `local.cloudcourt.orbit.cloud.game` |
| 版本代码 | `230` |
| APK 长度 | 77,354,742 字节 |
| APK 的 SHA-256 | `ca8829ec010b257a5724c34760ffb15fda3b0fb45278b7e189479d4530c65345` |
| 签名证书 SHA-256 | `4f8f353c1c17eb946795b10b9dee6d894b39a254865663a4d425cabad545358c` |

在 Windows PowerShell 中，进入下载目录后运行

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Astral-Arena-23.0.0.apk
```

将结果与上表和版本附件中的 `SHA256SUMS.txt` 核对。已安装 Android SDK Build Tools 的用户还可以使用 `apksigner verify --verbose --print-certs Astral-Arena-23.0.0.apk`，与自己信任的旧版证书指纹交叉核对。

此版沿用早期客户端的签名。证书名称含有 Debug 字样，应用调试标志已关闭。请保留独立核验过的指纹，文件摘要只能帮助确认收到的是哪份文件。

## 登录安全

验证器密钥和恢复码仅供本人使用。每条恢复码只能用一次。请勿在评论、截图、聊天或反馈中发送登录密码、当前验证码、恢复码、卡密或完整的登录凭据。

## 私下反馈

若仓库已提供 Security → Report a vulnerability，请通过该入口私下报告安全问题。若入口不可用，请通过游戏内反馈或发布方的非公开联系方式联系维护人员。提供应用版本、设备型号、发生时间与经过脱敏的现象即可。请避免公开其他玩家的资料。

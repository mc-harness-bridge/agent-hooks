# Minecraft × Hermes Agent

玩家在游戏中发送 `@agent <问题>`。Bridge Mod 将问题和游戏上下文发给 Hermes。Hermes 在终端调用 Bridge CLI，读取源世界或下载快照，并通过 CLI 把进度和结果发回游戏。

机器停机、活塞动作和瞬态更新结束后，是发送 `@agent` 的最佳时机。如果捕获时活塞仍在运动，查看快照警告和恢复结果中的缺失或不一致记录。裁剪副本中的随机刻及随机事件结果不能用于精确预测源世界的后续结果。

## 安装

1. 在 Hermes 终端实际运行的主机上安装 `bridge`，配置其 TLS 证书信任和 bot token。以下 Bash 示例假定进程环境已提供 `BRIDGE_TOKEN`，并且能够读取 `ca.pem`。 [CLI 仓库](https://github.com/mc-harness-bridge/cli)

   ```bash
   bridge profile set source '{"address":"minecraft.example.org:25565","caFile":"/path/to/ca.pem","tokenEnv":"BRIDGE_TOKEN","role":"source"}'
   ```

2. 将本仓库的 skill 复制到当前 Hermes 配置使用的 skills 目录。默认目录可以用以下命令安装。 [Hermes skills 文档](https://hermes-agent.nousresearch.com/docs/guides/work-with-skills)

   ```bash
   gh skill install mc-harness-bridge/mc-harness-bridge mc-harness-bridge@v0.1.0 --dir "${HERMES_HOME:-$HOME/.hermes}/skills"
   hermes skills list
   ```

3. 将 [hermes-webhook.example.yaml](hermes-webhook.example.yaml) 合并到 Hermes 的 `config.yaml`，将示例占位符替换为该路由自己的 HMAC 密钥。示例路由使用 `source` CLI profile。Webhook 的 HMAC 密钥用于 Hermes 验证 Mod，CLI 配置的 bot token 用于 Mod 验证客户端。 [Hermes webhook 文档](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/webhooks.md)
4. 由游戏内 OP 使用 `/bridge bot hermes http://127.0.0.1:8644/webhooks/minecraft-agent` 签发 bot token。在聊天中点击凭据消息复制 token，将其提供给第 1 步的 CLI 进程。在服务端 `config/mc-harness-bridge/bridge.json` 的 `credentials.hermes.webhookSecret` 填入第 3 步的密钥，然后运行 `/bridge reload`。从 Hermes 终端运行 `bridge --profile source info` 检查 CLI 连通性。示例监听本机回环地址，适用于 Mod 和 Hermes 网关共享网络环境的部署。跨主机部署时，使用 Mod 能访问的 Hermes HTTPS 入口。CLI 同样需要访问 Minecraft 桥接端口。
5. 启动或重启 Hermes 网关。从网关主机运行 `curl http://127.0.0.1:8644/health` 检查监听。由持有已启用 Bridge 玩家凭据的玩家发送 `@agent 帮我读取视线附近的红石状态`，检查投递日志和游戏内回复。OP 可用 `/bridge issue <玩家名>` 签发玩家凭据。网关接受 Webhook 后异步运行 Agent，游戏内回复通过 Bridge CLI 发送。

Webhook 使用 Hermes generic V2。发送方在 `X-Webhook-Timestamp` 中传 Unix 秒数，并在 `X-Webhook-Signature-V2` 中传 HMAC-SHA256 十六进制摘要。签名输入是时间戳字节、一个 ASCII 句点和原始 HTTP 请求体，接收端允许 300 秒时钟偏差。Hermes 以 `X-Request-ID` 等投递 ID 去重，因此重试同一事件时沿用同一个 ID。 [Hermes webhook 签名与去重](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/webhooks.md#security)

[真实推理与Discord验证路径](real-inference-validation.md)。

[本机安装与Discord操作指南（中文）](local-hermes-discord-setup.zh-CN.md)。

[Lark聊天入口及用户ID排错](lark-entry.md)。

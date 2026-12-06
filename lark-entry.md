# Hermes 的 Lark 聊天入口

当前已用官方feishu插件完成真实聊天入口闭环。Hermes可同时服务Discord和Lark；不要求用户另装项目专用Harness。

Hermes原生命令：hermes plugins install feishu、hermes plugins enable feishu、hermes gateway setup/run/restart。配置使用~/.hermes/.env和config.yaml。

Lark应用必须启用机器人、发布消息接收事件im.message.receive_v1和对应接收/发送权限，使用WebSocket连接。CLI发送测试消息可以用已授权user身份，机器人负责回复。

如果日志显示adapter收到消息但gateway报Unauthorized user，核对实际source.user_id：当前插件可能把同一人的租户user_id送给gateway，而adapter仍按open_id检查。允许名单应包括该授权用户实际使用的两种ID，不应为修复此问题开放所有用户。

项目闭环：私有测试群@Hermes → 原生gateway模型/terminal → Bridge CLI → Minecraft → 原群回复 → CLI读回核验。对已取得数据的校验、搜索和分析由Harness通用工具完成。

已观察的闭环证据见design仓库lark-e2e-validation.md。实际应用凭据、用户ID和授权token保存在本机凭据配置，不写入本仓库。

官方资料：
- https://hermes-agent.nousresearch.com/docs/user-guide/messaging/feishu
- https://open.larksuite.com/document/server-docs/im-v1/message/events/receive

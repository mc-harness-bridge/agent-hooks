# 真实Hermes推理验证建议

日期：2026-12-06。当前已验证Mod签名事件发往本地接收器，以及CLI回到MC聊天；尚未运行实际Hermes模型推理。

## 最短路径：先不经过Discord
1. 在能执行Bridge CLI并能访问Minecraft服务端的机器上运行Hermes，配置一个实际可用的模型提供方。
2. 安装本仓skill、source CLI profile及bot token，启用hermes-webhook.example.yaml路由并配置与Mod相同的Webhook签名密钥。
3. 在游戏中发送一条测试@agent，例如“读取我面前的方块并告诉我是什么”。
4. 检查Hermes实际接受事件、完成一次模型运行、调用bridge world query、调用bridge chat reply，并在游戏内收到结果。
5. 再测“创建新快照”和“读取同一个旧快照”，确认不同语义。
这验证项目核心链路，不需要第二个bot模拟人类。自动回归可用我们已有的隔离Minecraft协议客户端发送游戏消息，或向真实Hermes测试路由提交签名事件；后者不代表验证了游戏端入口。

## Discord是另一条入口
Hermes本身作为Discord bot加入测试频道。Hermes进程运行的主机上仍需可用模型、Bridge CLI、source profile和访问路径；仅把bot邀请进服务器不会自动部署这些。
用户本人在限定测试频道@Hermes发任务即可。验证它调用CLI并在Discord回复，必要时同时通过CLI回复Minecraft。这样测试的是Discord -> Hermes -> CLI -> Mod，与MC @agent -> Webhook路径分开。

不需要另建一个“人类模拟bot”。Hermes默认忽略其他bot/webhook消息；若未来确需自动化Discord到Discord测试，可单独设置DISCORD_ALLOW_BOTS=mentions及对应访问规则，但这增加配置，不作为首次验证前提，也不使用用户账号自动化冒充真人。

## 准备信息
实际Hermes部署位置、选择的模型/已配置的提供方、Minecraft可访问地址，以及若启用Discord时的测试频道和允许用户。模型凭据与Discord bot token放Hermes本地配置，不在聊天或版本库粘贴。
本文件是操作建议，本轮没有替用户创建Discord应用、邀请bot、发送频道消息或启动付费模型请求。

官方资料：
- https://hermes-agent.nousresearch.com/docs/user-guide/messaging/webhooks
- https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord

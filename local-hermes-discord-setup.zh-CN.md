# 本机 Hermes 安装与 Discord 接入

准备日期：2026-12-06。已修正为Hermes原生命令和默认配置目录，不使用项目自定义包装命令。

## 已安装

- 运行环境：本机 WSL2，发行版 Ubuntu-26.04，用户 young。
- Hermes：官方 stable 渠道 v0.23.6，提交 a6d60eda2aa6；Python 3.14.9。
- 程序目录：/home/young/.local/share/hermes-agent。
- 实际配置：/home/young/.hermes。
- 使用Hermes原生 `hermes` 命令；PowerShell中可通过WSL调用。
- 已装 Bridge Linux CLI 和 mc-harness-bridge skill。尚未配置实际Minecraft源服地址/凭据，也未启动模型推理或Discord连接。
- 不需要安装另一个模拟人类的bot；Hermes就是接收你消息的bot。

## 1. 打开放 key 的文件

模型和Discord字段已合并到默认目录；原独立目录只保留作迁移备份，不再作为运行配置。

在 Windows 文件资源管理器地址栏输入：

```text
\\wsl.localhost\Ubuntu-26.04\home\young\.hermes
```

使用编辑器打开其中的 `.env`。也可以在 PowerShell 执行：

```powershell
notepad.exe '\\wsl.localhost\Ubuntu-26.04\home\young\.hermes\.env'
```

这是实际生效的凭据文件，不是模板副本。已准备空白字段；保留文件名 `.env`，不要另存成 `.env.txt`。文件位于Linux文件系统，权限600，目录700，不在项目Git仓库中。

需要区分：

|字段|填什么|
|---|---|
|OPENROUTER_API_KEY|仅在用OpenRouter时填写其模型API key|
|OPENAI_API_KEY|预留给对应模型配置；用兼容接口时仍通过下一步向导确认提供方、地址和模型，不能只填key就假定配置完成|
|DISCORD_BOT_TOKEN|Discord Developer Portal生成的机器人token，不是模型key|
|DISCORD_ALLOWED_USERS|你自己的数字Discord用户ID，不是显示名称|
|DISCORD_ALLOWED_CHANNELS|可选测试频道ID；初次可以留空，仅用用户允许名单|

其他提供方或自定义接口的key可在模型向导中填写，让Hermes写入对应的实际配置。不要在聊天中发送key或把整个.env提交Git。

## 2. 配置并试用模型

在Windows PowerShell运行：

```powershell
wsl -d Ubuntu-26.04 -- /home/young/.local/bin/hermes model
```

按向导选择提供方、实际模型ID，以及自定义接口需要的base URL。已核对当前提供方为DeepSeek、模型deepseek-flash；API认证与模型列表检查通过。要变更模型仍用原生向导。

之后启动一次本地聊天确认模型能回复：

```powershell
wsl -d Ubuntu-26.04 -- /home/young/.local/bin/hermes
```

这一步会调用你选择的模型；应在你填好凭据后自己执行。模型能回复后再接Discord，便于区分模型配置与Discord配置问题。

## 3. 创建 Discord 应用和 bot

打开 [Discord Developer Portal](https://discord.com/developers/applications)：

1. New Application，取名如 Hermes MC Bridge，创建后记下 Application ID。
2. 打开 Bot 页面，设置机器人名称。在 Token 处生成/Reset Token，立即复制到上述 `.env` 的 DISCORD_BOT_TOKEN。
3. 开启 Message Content Intent。若通过用户名或角色识别用户，也开启 Server Members Intent；这里建议一起打开。Presence Intent 不需要。
4. Require OAuth2 Code Grant 保持关闭。若使用下面手工邀请链接，可保持Private Bot；不要为了测试授予Administrator。

这些操作需你在自己的Discord账号中完成。具体页面可能有少量变化，官方说明见 [Hermes Discord接入](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord)。

## 4. 邀请到你的 Discord 服务器

把下面 URL 中的 YOUR_APP_ID 替换成 Application ID，再在浏览器打开：

```text
https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&scope=bot+applications.commands&permissions=309237763136
```

选择目标服务器并授权；你的账号需要该服务器的管理服务器权限。这组权限包含读频道、发消息、附件/链接、历史、线程和回应，不包含Administrator。

也可在Developer Portal的Installation页选择Guild Install，在默认安装设置中选bot和applications.commands，再生成邀请链接。

邀请后显示离线正常：还没有启动本机Hermes gateway。

## 5. 填允许用户和测试频道

在Discord设置 → Advanced开启Developer Mode，然后右键自己的用户名 → Copy User ID，填入：

```dotenv
DISCORD_ALLOWED_USERS=你的数字用户ID
```

可右键测试频道复制ID，填DISCORD_ALLOWED_CHANNELS；初次建议先留空，用自己的用户ID做允许名单，并在专用测试频道发送消息。

已预设：

```dotenv
DISCORD_REQUIRE_MENTION=true
DISCORD_ALLOW_BOTS=none
DISCORD_AUTO_THREAD=false
```

即服务器频道里需要@它，不响应其他bot，直接在频道回复，暂不自动创建线程。若该频道对bot隐藏，需要在频道权限中允许查看和发送消息。

也可使用Hermes向导检查Discord配置、生成邀请链接：

```powershell
wsl -d Ubuntu-26.04 -- /home/young/.local/bin/hermes gateway setup
```

选择Discord并按提示操作。向导可能与Discord通信验证token；不要把token写进终端命令参数。

## 6. 启动 gateway 并发第一条消息

```powershell
wsl -d Ubuntu-26.04 -- /home/young/.local/bin/hermes gateway run
```

先以前台方式运行，保留这个终端。它会连接Discord；在测试频道发：

```text
@Hermes MC Bridge 你好，请回复一句测试成功。
```

确认普通聊天成功，再配置Minecraft连接并测试Bridge工具。暂不自动安装常驻服务；电脑睡眠、WSL停止或gateway退出都会导致bot离线。需要常驻时再配置服务即可。

检查状态：

```powershell
wsl -d Ubuntu-26.04 -- /home/young/.local/bin/hermes gateway status
```

关闭前台gateway：在运行它的终端按Ctrl+C。编辑.env后重启gateway才验证新值。

## 7. 后续接 Minecraft

Bridge CLI和skill已放好，但不会自动使用之前的临时测试服凭据。需要实际MC服务端的Bridge地址、证书信任文件与bot token，建立source profile。Hermes要能从其WSL环境访问该地址。

Discord -> Hermes -> CLI -> Minecraft 与游戏 @agent -> Mod Webhook -> Hermes 是两个入口。先完成前者；需要游戏触发时，再把项目里的hermes-webhook.example.yaml合并到默认配置目录的config.yaml，并设置签名密钥。不要用示例文件覆盖整份config.yaml。

[Hermes Webhook文档](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/webhooks)

## 常见问题

- bot离线：检查gateway终端，token是否填对、Message Content Intent是否开启。
- bot在线但不回复：检查DISCORD_ALLOWED_USERS、是否@了它、频道可见/发言权限。
- 能收到消息但模型报错：回到model向导核对key、base URL、模型ID及额度。
- 找不到配置：使用Hermes原生hermes命令；可运行 `config path` / `config env-path` 确认。
- 安装器跳过了浏览器与桌面控制工具；当前终端/Discord用途不依赖它们，需要时再装。

## 本次完成的验证

官方安装器退出成功；--version显示v0.23.6 stable；model/gateway帮助可用；config path/env-path确认为默认目录；config check格式检查通过；gateway status显示尚未运行；Bridge CLI version正常。

用户已填写模型和Discord凭据。只读检查通过：模型API认证、模型列表包含配置模型、Discord bot身份、两个必要intents开启、bot加入1个服务器。Gateway仍未运行，尚未执行模型生成或频道收发。

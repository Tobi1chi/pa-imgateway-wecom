# PA 企业微信通道

`@pa-imgateway/wecom` 把企业微信智能机器人接入 PA 通道网关。机器人用 WebSocket 长连接接收单聊和群里的 @ 消息，支持 Markdown、附件、流式回复、主动推送和审批按钮。配对、审批权限和回复内容由网关决定。

目前只在假企微上验证过。[真机清单](docs/device-test.md) · [接入调研](docs/research.md) · [交付报告](docs/delivery.md)

## 安装与配置

需要 Node.js 24.9 或更新版本。插件以 DSH 0.2.2-rc.5 为目标。

```sh
npm ci --ignore-scripts
npm run build
node lib/bin/pa-wecom.js init
```

`init` 会告诉你配置文件的实际路径。默认是 `$PA_DATA_DIR/pa-imgateway/wecom/config.json`。没设置 `PA_DATA_DIR` 时，使用 `$DSH_HOME/pa-imgateway/wecom/config.json`，再回退到 `~/.dsh/pa-imgateway/wecom/config.json`。也可以给任何 CLI 命令加 `--data-dir /你的目录`。文件权限建议为 `0600`。

在企业微信管理后台找到智能机器人，打开长连接模式，将 Bot ID 和 Secret 填入 `config.json` 的 `botId` 和 `secret`。群聊可以填 `botName`，便于去掉消息开头的 @。将 `welcome` 设为空字符串可关闭欢迎语。把 `buttons` 设为 `"text"` 后，机器人会用数字选项代替模板卡片。 [企微长连接协议](https://developer.work.weixin.qq.com/document/path/101463)

```sh
node lib/bin/pa-wecom.js check
node lib/bin/pa-wecom.js try
```

`check` 成功退出码为 0。配置有误退出 1，凭证有误退出 2，未开启长连接退出 3，收到顶下线事件退出 4，网络或订阅失败退出 5。同一个 Bot ID 只允许一条连接，运行 `check` 或 `try` 前先停掉使用同一机器人的 PA 实例。

`try` 在本次运行中绑定第一个发消息的人。发普通消息可以试回声，发「按钮」「流式」「长文」「图片」「文件」「推送」或「慢」可以试对应功能。「推送」会等 20 秒。试用时终端会显示该用户的消息，按 Ctrl-C 关闭连接。

### 加入 DSH

先在本目录构建，再把目录装进和通道网关同一个 profile（示例名为 `pa`）。命令会自动把插件写进 `dsh.profile.bundles`；插件以链接方式安装，之后别移走本目录。

```sh
dsh plugin --profile pa add /绝对路径/pa-imgateway/wecom
```

网关提供 `paImGateway` 后，插件才读取配置、注册通道。若要单独指定路径，在 profile 的 `cordis.patch.yml` 中为 `pa-imgateway-wecom` 这一项设 `config.dataDir`。配置有缺项时，网关状态会说明该补哪一项。

## 收发行为

- 单聊用 `single:<userid>`，群聊用 `group:<chatid>`。入站消息先存 SQLite，同会话按收到的顺序投递。网关暂时不可用时会继续重试，重启可补投。处理完成的消息正文会从收件箱清除，排重记录保留至少七天。
- 媒体下载后保存在数据目录的 `media/`。图片、文件和视频会译成附件，语音使用企微提供的转写。下载超时或超限时，消息里会提示重发。素材上传使用官方 SDK，内容不适合图片或语音格式时会按普通文件上传。 [企微收消息](https://developer.work.weixin.qq.com/document/path/100719)
- 长文每段最多 6,820 个 UTF-16 代码单元（`text.length`），同时不超过 20,480 个 UTF-8 字节。每个出站 `key` 在对应会话中逐片记账，重试会从未发出的分片继续。普通发送超时或写出后断开会返回 `unknown`，同 key 会保留这一结果。网关应给同一笔发送使用同一个 key。
- 卡片支持点击后就地更新，也可以在 `sink.action` 内调用 `edit`。平台明确拒绝卡片后会改发数字菜单。当前菜单的数字选项有效 24 小时，选择一次后失效。 [企微事件](https://developer.work.weixin.qq.com/document/path/101027) · [模板卡片](https://developer.work.weixin.qq.com/document/path/101032)
- 可用 `wsUrl` 指向测试服务器。高级配置还支持 `typingText`、`timings`、`limits` 和 `maxDownloadBytes`。默认下载上限是 100 MiB。 [配置类型](./src/config.ts)

## 网关接口扩展

`createWeComAdapter(options)` 返回 `ChannelAdapter`，`loadConfig(dataDir)` 读取配置。包自带接口类型。

- `OutboundMessage.partial?: boolean` 适用于流式占位和中间编辑。每次传当前全文，最后一次省略该字段。无法开流时返回 `unsupported`，可用同一个 key 直接发送完整答案。流超过等待时限后会尝试收尾，之后的最终编辑会主动推送完整答案。
- `capabilities.editNeedsPartial?: boolean` 在本通道为 `true`，告诉网关按上述方式结束流。卡片编辑仍使用点击提供的五秒窗口，普通已定稿消息无法就地改写。
- 能力里声明接收 `voice`，实际只给转写文字（写在 `text` 里），没有音频附件。
- 网关一致性测试里“edit 修改原平台消息”一项过不了：它编辑的是主动推送的普通消息，企微没有这个接口。

## 已知限制

- 主动推送需要对方先在同一会话给机器人发过消息。企微未公开主动推送窗口的确切期限。平台用同一个错误码表示发送窗口关闭和限流，通道按本地是否见过该会话的用户消息判断。 [企微错误码](https://developer.work.weixin.qq.com/document/path/90313)
- 离线时没收到的回调，以及超过有效期又下载不到的附件，取决于企微是否重新提供。媒体文件和出站幂等记录目前会保留在数据目录，暂无自动清理。
- 回调回复超时后，只有该回调会等待一段宽限时间，最长为 `ackTimeoutMs`。迟到的回执会在原连接上被单独接收。旧回执挡住从未写出的定稿时，定稿改走主动推送。已经写出且结果不明的定稿继续返回 `unknown`，等旧回执到达后才允许使用原 stream ID 重试。其他会话照常收发。
- 模板卡片最多显示六个选择。发送时会分卡，编辑已有卡片时保留前六个选项。卡片或欢迎语的回调有短时限，断线期间过期的更新无法补发。群聊附件和语音原文件受企微能力限制。

## 开发与验收

```sh
npm run typecheck
npm run build
npm test
npm install --ignore-scripts --prefix ./dsh-runtime @deepseek-ai/dsh@0.2.2-rc.5
npm run test:integration
```

测试使用回环地址上的假企微服务器。集成测试启动独立 DSH profile 和假网关，可用 `WECOM_DSH_BIN` 指定已安装的 DSH CLI 入口。两套测试均使用模拟凭证及本地附件，集成 profile 不加载模型。 [企微 Node.js SDK](https://github.com/WecomTeam/aibot-node-sdk)

## 许可

MIT，见 [LICENSE](LICENSE)。

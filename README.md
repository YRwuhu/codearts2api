# CodeArts2API

把华为云 CodeArts 的模型接口转成 OpenAI 兼容 API 的本地代理。Rust 编写，仅需下载单个 exe，不需要装别的运行时。

## 构建

```
cargo build --release
```

产物在 `target\release\codearts2api.exe`。也可以直接双击 `build.bat`。

Android 版使用 Rust + Tauri，内置同一套管理面板和反代服务，见 [Android 构建与使用说明](android/README.md)。

## 快速开始

从 Releases 下载 codearts2api.exe，然后打开。

启动后浏览器访问 http://127.0.0.1:8787/ ，进「账号」页，在「华为云 CodeArts」分区点「登录」，扫码或手机号登录一次即可。登录凭证存 `auths/` 并自动续期。

## 配置

账号有两种来源，任选其一；也可以都不配，走上面的 WebUI 登录。

**OAuth 登录（推荐）**：在面板「账号」页的「华为云 CodeArts」分区点「登录」，不用手填密钥。

**手动 AK/SK**：根目录建个 `.env`：

```ini
CODEARTS_AK=你的AccessKey
CODEARTS_SK=你的SecretKey
```

> 记得把占位符换成真实密钥。华为云 AK/SK 全是字母数字，
> 示例里的中文占位符会被识别出来并跳过，不会拿去签名。

多账号的话复制 `accounts.example.json` 为 `accounts.json`，往里加就行。这个文件不会被 git 提交。

## 运行

```
codearts2api.exe serve
```

或双击 `start.bat`。默认监听 `127.0.0.1:8787`。

## 控制台

浏览器打开 http://127.0.0.1:8787/ 。每个页面都按提供商分区，页头的筛选条可以只看某一家：

| 页面 | 内容 |
|---|---|
| 概览 | 代理端点、账号 / 模型 / 并发 / 24 小时用量；每家上游一张卡片，下面是账号池的选号顺序和最近请求 |
| 账号 | 选号策略；按提供商分区管理账号：登录（OAuth）、添加 AK/SK 或 token、检测连通性、启停、编辑、删除、按提供商同步模型 |
| 模型 | 合并去重后的模型，按提供商分区；测试面板可选模型发真实请求，查看回复、思维链和 token 用量 |
| 用量 | 1 小时 / 24 小时 / 7 天 / 30 天的请求、tokens、耗时、成功率；堆叠柱状图按提供商着色；明细可按模型、账号或最近请求查看 |
| 额度与签到 | 华为云 CodeArts 的 credit 余额、套餐进度和每日签到（其它提供商按 token 计费，不在这里） |
| 客户端接入 | Base URL、API Key、curl / Python / 环境变量示例，以及局域网访问设置 |

- 地址栏用 `#overview`、`#accounts`、`#models`、`#usage`、`#huawei`、`#connect` 直达页面，加上 `?p=<provider>` 只看某家上游；旧的 `#quota`、`#checkin` 仍然可用。
- 「检测」会拿该账号向上游真实拉一次模型目录，用来确认凭证是否还有效。
- 深色 / 浅色主题在右上角切换，选择会记住。

## 客户端接入

```
Base URL: http://127.0.0.1:8787/v1
API Key:  codearts    （随便填个非空的就行）
```

支持三种协议，都指向同一个 Base URL：

- OpenAI Chat Completions：`POST /v1/chat/completions`
- OpenAI Responses（Codex）：`POST /v1/responses`
- Anthropic Messages（Claude Code）：`POST /v1/messages`

## 常用命令

```
codearts2api.exe serve           启动代理 + 面板
codearts2api.exe accounts        看账号和模型归属
codearts2api.exe models          看可用模型
codearts2api.exe selftest        对运行中的实例做端到端自检
codearts2api.exe benefit status  看签到状态
codearts2api.exe benefit claim   手动签到领额度
```

## 一些值得知道的事

- 多账号时模型列表自动合并去重，请求按顺序故障切换。
- 多账号选号默认「负载均衡」：新会话落到在途最少的账号，负载相同时按最久未用轮转，不会把第一个号打死。可选余额优先 / 严格轮转，在面板「账号 → 选号策略」切换，或见下面的环境变量。
- 模型目录优先读取缓存，过期后后台单飞刷新，不阻塞聊天首字。
- 同一对话会固定路由到同一账号（prompt cache 是账号级的）；钉住的号不健康时，故障切换会接手并把钉号改过去。
- 支持模型原生识图：图片直接内嵌发送，不再绕网页附件会话；纯文本模型收到图片会自动回退视觉模型（`CODEARTS_VISION_MODEL`，设为 `off` 可关闭）。
- 上游内容审核误拦截（`InferHub.ModelArts.81011.403`，返回一段固定拒答）会自动立即重试，最多 5 次，不计账号失败。
- `/v1/responses` 完整兼容 Codex / ZCode：思维链走 reasoning summary 事件，`response.completed` 带齐 usage，不会把思维链当正文显示。
- 服务启动后自动签到领每日免费额度，不用管。同一账号有多个每日签到活动时，会逐项领取并确认，例如「Skill创新赛每日签到礼」和「每日签到领100积分」。
- 默认只监听本机。需要手机查看用量时，在「客户端接入 → 局域网访问」开启；服务会强制使用独立 API Key 和管理密码，保存后重启生效。
- 用量数据存在 `usage.jsonl`，面板里能看趋势和明细；运行日志存于 `logs/server.log`，单个文件最多 5 MiB，不记录提示词正文或访问凭证。

## 环境变量

常用的几个：

| 变量 | 默认 | 说明 |
|---|---|---|
| `CODEARTS_PROXY_PORT` | `8787` | 监听端口 |
| `CODEARTS_PROXY_HOST` | `127.0.0.1` | 监听地址 |
| `CODEARTS_CONCURRENCY` | `8` | 本地并发上限 |
| `CODEARTS_DAILY_TOKEN_CAP` | `0` | 每账号每日 token 上限，0 不限 |
| `CODEARTS_ROTATION` | `balanced` | 多账号选号：`balanced` 负载均衡 / `credit` 余额优先 / `roundrobin` 严格轮转 |
| `CODEARTS_MIN_CREDIT` | `0` | 剩余 credit 低于该值的账号降级为兜底，0 不启用 |
| `CODEARTS_API_KEY` | 空 | 非本机模式必需的 `/v1` API Key，也可在面板生成 |
| `CODEARTS_ADMIN_PASSWORD` | 空 | 非本机监听的管理密码（环境变量方式），建议优先用面板设置 |
| `CODEARTS_SANITIZE` | 开 | 设为 `0` / `off` 关闭提示词清洗 |
| `CODEARTS_SANITIZE_RULES` | `sanitize.json` | 自定义规则文件路径（不存在则用内置规则） |

`CODEARTS_ROTATION` 也可以在面板「账号 → 选号策略」直接切换，会写进
`rotation.json`（优先于 `.env`）并即时生效，不用重启。

### 局域网访问

默认仅监听 `127.0.0.1`，无需管理登录。在「客户端接入 → 局域网访问」开启后，
保存独立 API Key 和至少 12 位的管理密码，再重启服务。此时监听 `0.0.0.0`，
手机访问 `http://电脑局域网IP:8787`，管理面板需要登录，客户端必须使用 API Key。
首次启动请在电脑上完成；OAuth 回调仍仅允许本机，不建议把服务暴露到公网。

访问配置存于 `access.json`（管理密码仅存 PBKDF2 哈希），不要提交或分享此文件。
关闭局域网后恢复 `127.0.0.1`，但已生成的访问凭证会保留。

其余的看 `.env.example`。

### 提示词清洗（WAF 误拦截）

ZCode 会把仓库的 git 上下文注入到消息里，其中这一句会被上游内容安全网关判成
提示词注入，整单返回 `InferHub.ModelArts.81011.403` 和一段固定拒答：

```
Main branch (you will usually use this for PRs): master
```

代理在发往上游前把它改写成等价的 `Default git branch: master`（移植自
[honlnk/zcode-prompt-sanitizer](https://github.com/honlnk/zcode-prompt-sanitizer)，MIT）。
只改请求、不碰响应，默认作用于 `system` 和 `user` 消息；命中时打印
`[sanitize] 已改写 …`。

需要更多规则时在代理目录放一个 `sanitize.json`（**一旦提供就整体替换内置规则**）：

```json
{
  "rules": [
    {
      "id": "my-phrase",
      "enabled": true,
      "scopes": ["system", "user"],
      "match": "要替换的原文",
      "replacement": "替换后的文本"
    }
  ]
}
```

`scopes` 可选 `system` / `user` / `assistant` / `tool`；`replacement` 留空表示删除。
匹配是纯字面量，不支持正则。

## v0.9.2

- 修复免费模型列表同步每轮刷 `HTTP 404 APIG.0101` 日志：与 CodeArts IDE 一致，先查
  `/v1/benefit-gateway-config` 的 `enabled` 开关；未开通账号直接跳过 opengw 旧接口，
  同步失败也只提示一次。
- 修复 `InferHub.001001005.400` 在长会话带多张截图时仍出现：实测上游请求体上限为
  10MiB（10_485_760 字节），超过即返回该通用参数码。现在发往上游前本地拦截，返回
  明确的 `413 request_too_large`（含 `request body limit is 10485760 bytes` 与
  `request too large`），便于 `pi-image-budget` 等客户端自动压缩/省略旧图后重试；
  `001001005` 的错误提示也补充了 10MiB 请求体上限说明。

## v0.9.1

- 修复上游 `InferHub.001001005.400 The request param is invalid` 不明原因失败：发往上游前统一规整参数，
  越界值收敛到实测合法区间（`temperature`、`top_p`、`presence_penalty`、`frequency_penalty`、`seed`、
  `top_k`、`top_logprobs`、`max_tokens`），`stop` 统一改写为最多 5 项的数组，剔除上游不支持的 `logit_bias`。
- `tool_choice` 只保留 `none`/`auto`/`required`：对象形状（指定某个函数）与其它取值降级为 `auto`，工具仍可用。
- 自动修复畸形消息形状：空 `text` 块与空 `content` 数组、非字符串 `content`、`tool_calls` 缺 `type` 或
  `arguments` 非字符串。这类块会让长会话**永久**无法发送，现在在本地修掉。
- 无法收敛的语义冲突（如 `n=2`）改为返回带合法范围的 400，不再透传上游的通用错误。
- 上游仍返回 `001001005` 时记录该请求的参数指纹（只含字段形状，绝不含提示词与 base64），便于事后定位。
- 修正 `model_not_multimodal` 被通用参数码吞掉的归类顺序：模型不支持图片时仍给出可操作的错误提示。

## v0.9.0

- 合入长思考流超时修复：取消 180 秒整流硬上限，改为响应头与逐读空闲超时，正常长流不再被代理截断。
- 同一账号的多个每日签到活动全部自动领取；手动与后台签到互斥，按账号持久化结果，使用稳定幂等键。
- 面板可开启受保护的局域网访问，独立 API Key 与管理密码，适配手机登录与退出。
- 新增匿名会话用量标识、限流错误分类及本地滚动运行日志；加入 Windows CI 工作流。

## 管理 API

面板用到的接口。默认只监听本机；开启局域网访问后需要先管理登录。

| 接口 | 说明 |
|---|---|
| `GET /api/status` | 账号、模型、并发健康、选号顺序、OAuth 状态 |
| `GET /api/providers` | 提供商列表：模型前缀、鉴权方式、是否支持额度与签到、可选站点 |
| `GET` / `POST /api/accounts`，`PATCH` / `DELETE /api/accounts/{id}` | 账号增删改，改动立即写回 `accounts.json` 并重建账号池 |
| `POST /api/accounts/{id}/test` | 用该账号向上游拉一次模型目录，返回模型数或错误 |
| `POST /api/refresh?provider=<id>` | 重新拉取模型目录；不带 `provider` 表示全部账号 |
| `POST /api/test` | 用指定模型发一次真实请求，返回回复、思维链和 usage |
| `GET /api/usage`、`GET /api/usage/recent` | 用量汇总（按模型 / 账号 / 提供商，带时间序列）和最近请求 |
| `GET /api/quota`、`POST /api/quota/refresh` | CodeArts credit 余额 |
| `GET /api/checkin/status`、`POST /api/checkin/run`、`GET /api/checkin/last` | 每日签到 |
| `GET` / `POST /api/rotation` | 选号策略 |
| `POST /api/oauth/start`、`/api/oauth/poll`、`/api/oauth/callback` | OAuth 登录 |
| `GET` / `POST /api/access/settings` | 局域网访问与管理密码 |

## 测试

```
cargo test           单元测试
cargo run -- models  用真实凭证验证签名和模型同步
```

## CI

GitHub Actions 在 `main` 推送及以 `main` 为目标的 Pull Request 时，于 Windows 上运行格式检查、Clippy、单元测试和 release 构建。

## 免责声明

独立技术研究项目，与华为云无关。用出问题（封号、额度消耗等）自己负责。

# Sepia 示例插件

[English](README.en.md) | 简体中文

一个易读的参考插件，演示 Sepia WASM 插件运行时的**全部事件**以及最常用的宿主能力。它同时是
`backend/tests/plugins.rs` 所用 `echo.wasm` 测试夹具的来源，也可以作为你自己插件的起点。

## 显式改写默认关闭

模型、系统提示词、请求头与响应标记等改写由配置开关控制，默认不主动改动这些字段。打开
**插件 → Sepia Examples → 配置**，设置某个开关即可启用对应行为。本例是文本演示；当前
`before_route` 会回传文本消息投影，多模态与工具调用不能保证无损保留，勿直接用于这类生产流量。

| 配置键 | 类型 | 作用 |
| --- | --- | --- |
| `model` | string | 在路由之前改写入站 model |
| `system` | string | 在路由之前覆盖系统提示词 |
| `max_tokens` | integer | 在路由之前设置 `max_tokens`（0 = 保持原值；替换而非与原值取最小值） |
| `exclude` | array | 从路由中排除的供应商 id，例如 `[2, 5]` |
| `reverse_candidates` | boolean | 反转候选顺序（strategy hook 演示） |
| `add_header` | boolean | 向上游请求添加 `x-sepia-plugin: example` 头 |
| `response_marker` | string | 在每个响应 choice 的 content 末尾追加标记 |

`relay.request.before_route` 收到的 `request` 还带有 `temperature`、`top_p`、`stop`、`stream`、
`messages` 与 `passthrough`，本插件未为它们提供开关，但它们都可以在同一 hook 中改写。注意
`passthrough` 是按键合并到原有参数上（不会整体替换），而空的 `messages` 数组会被忽略。

`relay.completed`（kv 计数器）以及插件型供应商 hook（`provider.models` / `provider.fetch`）
属于观测/合成类能力，始终运行。`relay.completed` 的载荷字段为 `request_id`、`model`、
`provider_id`、`success`、`status` 与 `stream`。

## 事件与边界

| 事件 | 示例行为与适用范围 |
| --- | --- |
| `relay.request.before_route` | 返回共享请求的改写，发生在模型授权与路由选择之前 |
| `relay.route.filter` | 返回供应商排除列表；全部候选被排除时宿主保留原列表 |
| `relay.strategy` | 按配置反转候选；内置 `priority` 保留该顺序，其他策略随后重排 |
| `relay.request.before_upstream` | 按配置添加请求头；载荷包含供应商、模型、编码后的 `body` 与脱敏 `headers` |
| `relay.response.before_send` | 为非流式响应追加文本标记，不逐帧改写 SSE |
| `relay.completed` | 请求结束后异步记录完成计数，包含成功与失败，不是成功请求计数 |
| `provider.models` | 为绑定本插件的供应商返回合成模型 `plugin-chat` |
| `provider.fetch` | 返回合成 OpenAI Chat JSON（`plugin pong`、演示 usage），不是外部推理或真实用量 |
| `http.rpc` | 沙箱 UI 的 count / store-secret / fetch / echo 调用 |
| `plugin.migrate` | 升级时写入示例 kv schema 标记，读取 `from_version` |

共享请求的 `messages` 是 `{role,text}` 文本投影，不是完整 OpenAI 消息；返回非空 `messages` 会重建消息，不能用它无损往返图像、音频、文件与工具调用。扩展插件时，应只返回确实修改的请求字段；`passthrough` 按键合并，不能用空对象删除原有参数。

上游 hook 的 `body` 是当前协议编码后的完整 JSON；如需改写正文，应复制该对象、改动目标字段后返回 `{"body": ...}`，不是返回零散参数补丁。允许写入的请求头为 `x-*`、`content-type`、`accept`、`user-agent`、`origin`、`referer`；鉴权、Cookie 等敏感头不暴露也不可改写。

插件供应商收到内置改写后的 `request`、有效 `model` 与合并的 `headers`；真实转发插件必须自行使用这些值构造 HTTP 请求，宿主不会替插件自动发送请求头。本例忽略密钥与转发头，仅用于文本协议演示；不要把它当作可直接接入生产的通用供应商实现。

## 构建与打包

```sh
rustup target add wasm32-unknown-unknown  # 首次安装目标
cargo build --locked --target wasm32-unknown-unknown --release
node package.mjs        # -> sepia-examples.zip
```

从插件页（管理员）安装 `sepia-examples.zip`，启用它，然后打开其沙箱化 UI 试用 RPC 桥。

需要验证自身修改时，先执行 `cargo fmt --check` 与上述 WASM 构建；`node package.mjs` 打包当前 manifest、WASM 和 UI。`sepia-examples.zip` 是本地生成物，不纳入 Git。不要直接覆盖主仓库的 `backend/tests/fixtures/echo.wasm`：只有同步调整并验证网关插件回归测试时才更新该夹具。

manifest 的 `host_api` 为 `1`，安装版本取 `manifest.json.version`（不是 crate 的 `Cargo.toml.version`）。发布行为变更或 UI 更新时递增 manifest 版本；网关拒绝安装比已安装版本更旧的包。

## 沙箱化 UI

`ui/index.html` 运行在 `sandbox="allow-scripts"` 的 iframe 中，受严格 CSP 约束，自身没有
网络访问能力。每个按钮都通过 `window.sepia.call(method, params)` 调用 guest，演示一种宿主能力：

- **count** → `kv`（读取完成计数器）
- **store-secret** → `secret`（加密一个值，再读回）
- **fetch** → `http`（访问 `manifest.http_origins` 中的源）
- **echo** → `log` + 回显（写入一行宿主日志，返回请求体）

界面提供简体中文与 English 两种文案：首次打开时按浏览器的 `navigator.language` 选择（`zh-*`
为中文，其余为英文），右上角按钮可切换。沙箱环境没有可用的本地存储，切换只在当前页面生效。

## 未演示的宿主能力

宿主还提供以下能力，本插件没有演示：

- `kv.delete`、`kv.keys`、`secret.delete`：宿主已支持，但 SDK 尚未提供对应的封装函数。需要时
  可以用 `sepia_plugin_sdk::host("kv.keys", payload)` 这类底层调用直接访问。
- `admin`：持有该权限的插件可以在管理员会话发起的 `http.rpc` 调用中，通过 `admin.request`
  能力以当前管理员身份调用网关管理 API。这是高权限能力，参考插件刻意不申请。

## 目录结构

- `src/lib.rs` —— guest 的 `dispatch`，每个 hook 一个带注释的函数。
- `manifest.json` —— 事件、权限、`config_schema`、UI 入口。
- `ui/index.html` —— 沙箱化 RPC 演示（中英双语）。
- `package.mjs` —— 极简 stored-zip 打包脚本（无依赖）。

SDK 位于 Sepia 主仓库的 `backend/plugin-sdk`（no_std，wasm32-unknown-unknown）。本仓库把它
作为 git 依赖引用并钉住提交 `5af51f24`，因此**独立克隆即可构建**，无需同级检出 Sepia。

如果你在 Sepia 检出内开发（`plugin-examples/` 与 `backend/plugin-sdk` 并列），可放一个本地
`.cargo/config.toml` 让构建改用本地 SDK（离线、免拉取；该文件已被 `.gitignore` 忽略，不随仓库分发）：

```toml
paths = ["../backend/plugin-sdk"]
```

这里用 `paths` 而不是 `[patch]`：它只在本机生效，且不会把已提交 `Cargo.lock` 中的 git 源改成本地路径。
升级 SDK 时，把 `Cargo.toml` 里的 `rev` 换成新的 Sepia 提交即可。

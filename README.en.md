# Sepia Examples Plugin

[English](README.en.md) | [简体中文](README.md)

A readable reference plugin that exercises **every event** of the Sepia WASM
plugin runtime together with its most common host capabilities. It is the source
of the `echo.wasm` fixture used by `backend/tests/plugins.rs`, and a starting
point for your own plugins.

## Explicit rewrites are opt-in

Model, system-prompt, header and response-marker rewrites are controlled by
configuration flags and inactive by default. Open **Plugins → Sepia Examples →
Configure** to activate them. This is a text demonstration: its current
`before_route` returns a text-only message projection and cannot guarantee
lossless multimodal or tool-call preservation. Do not use it for that production traffic.

| Config key | Type | Effect |
| --- | --- | --- |
| `model` | string | Rewrite the inbound model before routing |
| `system` | string | Override the system prompt before routing |
| `max_tokens` | integer | Set `max_tokens` before routing (0 = keep; replaces rather than taking the minimum) |
| `exclude` | array | Provider ids to exclude from routing, e.g. `[2, 5]` |
| `reverse_candidates` | boolean | Reverse candidate order (strategy hook demo) |
| `add_header` | boolean | Add `x-sepia-plugin: example` to upstream requests |
| `response_marker` | string | Append a marker to each response choice's content |

The `request` handed to `relay.request.before_route` also carries `temperature`,
`top_p`, `stop`, `stream`, `messages`, and `passthrough`. This plugin offers no
flags for them, but they can all be rewritten in the same hook. Note that
`passthrough` entries are merged key by key onto the existing parameters (they do
not replace them wholesale), and an empty `messages` array is ignored.

`relay.completed` (kv counter) and the plugin-backed provider hooks
(`provider.models` / `provider.fetch`) are observation/synthetic and always run.
The `relay.completed` payload carries `request_id`, `model`, `provider_id`,
`success`, `status`, and `stream`.

## Events and boundaries

| Event | Example behavior and scope |
| --- | --- |
| `relay.request.before_route` | Returns shared-request rewrites before model authorization and route selection |
| `relay.route.filter` | Returns provider exclusions; excluding every candidate makes the host retain the original list |
| `relay.strategy` | Reverses candidates when configured; built-in `priority` keeps this order, other strategies reorder it afterwards |
| `relay.request.before_upstream` | Adds an opt-in header; receives provider, model, encoded `body` and non-sensitive `headers` |
| `relay.response.before_send` | Appends text to non-streaming responses, not individual SSE frames |
| `relay.completed` | Asynchronously counts completed requests, including failures; not a successful-request counter |
| `provider.models` | Returns the synthetic `plugin-chat` catalog for a provider bound to this plugin |
| `provider.fetch` | Returns synthetic OpenAI Chat JSON (`plugin pong` and demonstration usage), not external inference or real usage |
| `http.rpc` | Sandboxed UI count / store-secret / fetch / echo calls |
| `plugin.migrate` | Writes a demonstration kv schema marker on upgrades, reading `from_version` |

Shared-request `messages` is a `{role,text}` projection, not a complete OpenAI message. Returning a nonempty `messages` array rebuilds the messages and cannot round-trip images, audio, files or tool calls losslessly. When extending the plugin, return only request fields you actually change. `passthrough` merges by key; an empty object does not remove existing parameters.

The upstream hook's `body` is the complete JSON encoded for the selected protocol. Copy it, change the desired fields and return `{"body": ...}` to replace it; this is not a partial parameter patch. Writable headers are `x-*`, `content-type`, `accept`, `user-agent`, `origin` and `referer`. Authorization, Cookie and other sensitive headers are neither exposed nor writable.

Plugin-backed providers receive the built-in-rewritten `request`, effective `model` and merged `headers`. A real forwarding plugin must use these values when building its HTTP request; the host cannot send headers on the plugin's behalf. This example ignores credentials and forwarding headers and demonstrates text protocols only. It is not a production-ready universal provider.

## Build & package

```sh
rustup target add wasm32-unknown-unknown  # first-time target setup
cargo build --locked --target wasm32-unknown-unknown --release
node package.mjs        # -> sepia-examples.zip
```

Install `sepia-examples.zip` from the Plugins page (admin), enable it, then open
its sandboxed UI to try the RPC bridge.

To verify local changes, run `cargo fmt --check` and the WASM build above. `node package.mjs` packages the current manifest, WASM and UI; `sepia-examples.zip` is a local generated artifact, not a tracked file. Do not overwrite the main repository's `backend/tests/fixtures/echo.wasm` unless you are also updating and verifying the gateway's plugin regression tests.

The manifest uses `host_api: 1`; the install version comes from `manifest.json.version`, not the crate's `Cargo.toml.version`. Increment the manifest version when publishing behavior or UI changes. The gateway rejects packages older than the installed version.

## Sandboxed UI

`ui/index.html` runs in a `sandbox="allow-scripts"` iframe with a strict CSP and
no network access of its own. Every button calls the guest through
`window.sepia.call(method, params)`, demonstrating one host capability:

- **count** → `kv` (reads the completion counter)
- **store-secret** → `secret` (encrypts a value, reads it back)
- **fetch** → `http` (fetches an origin in `manifest.http_origins`)
- **echo** → `log` + echo (writes a host log line, returns the body)

The interface ships in Simplified Chinese and English. It picks its language from
the browser's `navigator.language` on load (`zh-*` → Chinese, anything else →
English), and the button in the top-right corner switches between them. The
sandbox has no usable local storage, so the choice applies to the current page
only.

## Host capabilities not demonstrated

The host also offers these capabilities, which this plugin does not exercise:

- `kv.delete`, `kv.keys`, `secret.delete`: supported by the host, but the SDK
  does not yet wrap them in dedicated functions. Reach them through the low-level
  `sepia_plugin_sdk::host("kv.keys", payload)` call when needed.
- `admin`: a plugin holding this permission may call the gateway management API
  as the invoking administrator through the `admin.request` capability, but only
  inside an `http.rpc` call made from an administrator session. It is a
  high-privilege capability that this reference plugin deliberately does not request.

## Layout

- `src/lib.rs` — guest `dispatch`, one commented function per hook.
- `manifest.json` — events, permissions, `config_schema`, UI entry.
- `ui/index.html` — sandboxed RPC demo (Chinese and English).
- `package.mjs` — minimal stored-zip packager (no dependencies).

The SDK lives in the Sepia repository at `backend/plugin-sdk` (no_std,
wasm32-unknown-unknown). This repository depends on it as a Git dependency pinned
to commit `5af51f24`, so a **standalone clone builds as-is** — no sibling Sepia
checkout required.

When developing inside a Sepia checkout (`plugin-examples/` next to
`backend/plugin-sdk`), drop a local `.cargo/config.toml` to build against the
local SDK (offline, no fetch; the file is git-ignored and not distributed):

```toml
paths = ["../backend/plugin-sdk"]
```

`paths` is used rather than `[patch]` because it applies only on that machine and
leaves the Git source in the committed `Cargo.lock` untouched. To upgrade the SDK,
change `rev` in `Cargo.toml` to a newer Sepia commit.

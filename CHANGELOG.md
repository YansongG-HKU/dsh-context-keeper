# Changelog

All notable changes to `dsh-context-keeper` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/).

## [0.1.9] — 2027-01-01

- 对齐 DeepSeek Harness 0.4.0-rc.2（Desktop）：`engines.dsh` 由 `^0.3.0-rc.2` 升到 `^0.4.0-rc.2`，package.json 与运行时版本常量同步到 0.1.9；0.4.0-rc.2 桌面运行时该插件行 active（rows>0、fiberPhase=active），本地回归 60/60 通过。
- 0.4.0 对会话搜索接口的调整（旧 `ISessions.search` 移除）本插件未使用；手写 client.js 无版本常量，本版未改。
- 同步远端许可证变更：LICENSE、README 与 package.json 的 license 更新为 MITNC-1.0（`SEE LICENSE IN LICENSE`）。

## [0.1.8] — 2026-12-15

- 对齐 DeepSeek Harness 0.3.0-rc.2（Desktop）：`engines.dsh` 由 `^0.3.0-rc.1` 升到 `^0.3.0-rc.2`，`SERVICE_VERSION` 与 package.json 同步到 0.1.8（手写 client.js 无版本常量、本版未改）；0.3.0-rc.1 → 0.3.0-rc.2 的唯一升级项是自动电脑操作从可选组合包移入内置插件设置（cua-bundle-retired），本插件未使用该组合包或相关配置，其余公开扩展点无变化；0.3.0-rc.2 桌面运行时该插件行 active，本地回归 60/60 通过。

## [0.1.7] — 2026-12-13

- 对齐 DeepSeek Harness 0.3.0-rc.1（Desktop，React 19 Client）：`engines.dsh` 收紧为 `^0.3.0-rc.1`，运行时常量与 README 兼容性说明同步到本版；Host/Client 公开扩展点在 0.2.2-rc.5 → 0.3.0-rc.1 之间没有本插件依赖的破坏性变化，本地回归 60/60 通过。

## [0.1.6] — 2026-12-02

- Add a SERVICE_VERSION runtime export (kept in sync with package.json) so the lifecycle engine can detect version drift instead of relying on package.json alone. No behaviour change; the existing test suite passes.

## [0.1.5] — 2026-11-19

- Align with DeepSeek Harness 0.2.2-rc.5: `engines.dsh` raised to `>=0.2.2-rc.5`; the session format (v4) and the Host/Client contracts are unchanged from 0.2.2-rc.3, so there is no behaviour change. 60/60 tests pass; the README compatibility lines now name 0.2.2-rc.5.

## [0.1.4] — 2026-11-15

- Align with DeepSeek Harness 0.2.2-rc.3: `engines.dsh` raised to `>=0.2.2-rc.3`; the session format (v4) and the Host/Client contracts are unchanged from 0.2.2-rc.1. 60/60 tests and `npm run check` pass on the desktop runtime.

## [0.1.3] — 2026-11-12

- Skip non-visible history before text extraction in visible-only searches. With 2,000 history events and 20 eligible messages, extraction drops from 2,000 to 20. See [#5](https://github.com/YansongG-HKU/dsh-context-keeper/issues/5).

- Add `autoCompact.maxContextWindowCap` (default `262144`, `0` = no cap) to the pressure denominator. A self-deployed model that declares a 1M window no longer pushes `minPressureRatio` out of reach: at the default cap the 60% threshold is ≈157K tokens instead of ≈629K, so auto-folding actually triggers. `context_status` now reports `keeper.policy.maxContextWindowCap` and `keeper.policy.effectiveContextWindow` (config + the session's routed window), so a deployment can verify the new code is live without extra I/O.

- Salvage a summarization response cut off at the token cap: when partial text was produced it is used as the checkpoint (still validated to be smaller than the shadowed span) and the `compaction/summary` row is marked `truncated: true`. Only a response with no text fails the transaction.

- Forward the routed request's `reasoningEffort` (`request/header.config.reasoningEffort`) to the summarization call, so a reasoning model folds under the session's thinking configuration instead of the provider default that can spend the whole summary budget on hidden reasoning. `temperature` is not forced.

## [0.1.2] — 2026-11-10

- Plan a balanced context fold with one forward scan. Refuse automatic fold plans when even the first foldable boundary has an unanswered tool call. See [#1](https://github.com/YansongG-HKU/dsh-context-keeper/issues/1).

- Build previews only for the eight highest-token status rows, preserving meter order for tied rows. See [#2](https://github.com/YansongG-HKU/dsh-context-keeper/issues/2).

## [0.1.1] — 2026-11-06

### Changed

- **DSH 0.2.2-rc.1 compatibility.** Re-vendored the offline test dependency tree (`test/vendor/`) from the shipping 0.2.2-rc.1 desktop runtime (session format stays v4; 48/48 tests pass against it).
- Declared `engines.dsh: ">=0.2.2-rc.1"` in `package.json`; README prerequisites now name 0.2.2-rc.1.

### Verified

- Host tool registration, scoped prompt section, `agent/pre-step` auto-compaction and the sidebar panel contract are unchanged between 0.2.1-rc.5 and 0.2.2-rc.1.

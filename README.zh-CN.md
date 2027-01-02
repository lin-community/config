# config

[English](README.md) | 简体中文

纯 Lin 分层配置加载器：不可变快照、多格式解析（TOML / YAML / JSON / `.env`）、环境变量前缀映射、点路径强类型查询、敏感字段自动脱敏与防抖原子热重载。

## 核心特性

- **严格优先级叠加**：`默认值 → TOML / YAML / JSON / .env 文件 → 环境变量前缀（如 APP__DB__HOST）→ 显式覆盖`。
- **不可变快照与路径诊断**：`Get*` / `Require*` 支持点路径强类型读取，缺失或类型不匹配时返回带 `path` 的 `ConfigError`。
- **时长与标量强转**：`ParseDurationMs`（`500ms` / `2s` / `1h30m`）内置 `I64` 溢出防护；环境变量严格解析布尔、整数与有限浮点。
- **自动敏感脱敏**：`Redact(extra)`、`FormatSummary()` 与流式 `FormatSummaryInto(sb)` 基于零分配大小写无关匹配，自动将 `password`、`secret`、`token`、`api_key`、`private_key`、`credential`、`authorization` 等字段脱敏为 `"***REDACTED***"`。
- **安全热重载**：`ConfigStore` + `ConfigWatcher`（基于 `fsnotify` 防抖），新配置校验通过后才原子切换，出错保留旧快照，且**锁外**触发回调避免死锁。
- **纯 Lin 与资源上限**：强制 `maxDepth`、`maxKeys`、`maxFileBytes`，零 FFI。

## 性能基准

测于官方 `Lin 0.22.0`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms`，`config 0.1.5`）：

| 基准项 | `0.1.5` 中位数 | `0.1.5` B/op | `0.1.5` allocs/op |
| :--- | ---: | ---: | ---: |
| `BenchGetDottedPath` | 128.1 ns | 0 B | 0 |
| `BenchMergeAndBuildTomlYamlEnv` | 17.5 us | 12.0 KB | 71 |
| `BenchRedactConfig` | 4.3 us | 3.1 KB | 20 |
| `BenchFormatSummaryInto`（复用 `StringBuilder`） | 3.1 us | 685 B | 21 |

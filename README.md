# config

English | [简体中文](README.zh-CN.md)

Pure-Lin layered configuration loader with immutable snapshots, multi-format parsing, env prefix mapping, dotted-path typed queries, automatic secret redaction, and debounced atomic hot reload.

## Features

- **Strict precedence stack**: `Defaults → TOML / YAML / JSON / .env → Env prefix (e.g. APP__DB__HOST) → Explicit Overrides`.
- **Immutable snapshots**: `Config.Get*` / `Require*` dotted-path queries return typed values or structured `ConfigError` with the failing key path.
- **Duration & scalar coercion**: `ParseDurationMs` (`500ms`, `2s`, `1h30m`) with `I64` overflow protection; strict integer/bool/float parsing for env vars.
- **Secret redaction**: `Redact(extra)`, `FormatSummary()`, and streaming `FormatSummaryInto(sb)` automatically mask `password`, `secret`, `token`, `api_key`, `private_key`, `credential`, `authorization`, and caller-marked keys as `"***REDACTED***"` via zero-alloc case-insensitive matching.
- **Safe hot reload**: `ConfigStore` + `ConfigWatcher` (`fsnotify`, debounced) validate new snapshots before swapping, keep the last valid snapshot on error, and invoke listeners strictly outside the lock.
- **Pure Lin & bounded**: Enforce `maxDepth`, `maxKeys`, and `maxFileBytes`; zero FFI.

## Quick Start

```lin
import config

fun Load() -> config.Config ! config.ConfigError {
	var b = config.ConfigBuilder.New()
	b = try b.AddDefaultStr("server.host", "127.0.0.1")
	b = try b.AddDefaultI64("server.port", 8080)
	b = b.AddToml("[server]\nport = 9090\ntimeout = \"5s\"\n")
	b = b.AddEnvMap("APP__", "__", ["APP__SERVER__HOST": "0.0.0.0"])
	b.Build()
}
```

## Benchmarks

Measured with the official `Lin 0.22.0-rc.1` toolchain (`lin bench --opt speed --samples 5 --time 200ms`) on `aarch64-macos`:

| Benchmark | `0.1.1` Median | `0.1.2` Median | Speedup | `0.1.2` B/op | `0.1.2` allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchGetDottedPath` | 124.3 ns (0 B / 0a) | 132.0 ns | ~1.0× | 0 B | 0 |
| `BenchMergeAndBuildTomlYamlEnv` | 40.0 us (27.8 KB / 178a) | 24.9 us | **1.61×** | 14.8 KB | 106 |
| `BenchRedactConfig` | 4.7 us (3.3 KB / 30a) | 4.1 us | **1.15×** | 3.1 KB | 20 |
| `BenchFormatSummaryInto` (reusable `StringBuilder`) | — | 2.9 us | — | 685 B | 21 |

# Changelog

## [0.2.0] — 2026-12-01

### 升级项目：文字引擎 llama.cpp b11608 → master

- 引擎基线：llama.cpp master HEAD `dfab7b1`；PS5MM 本地子仓库提交 `0869d0d`（master + PS5MM 补丁）。
- `0003-tools-root` 按 master 的 `fs::path` / `generic_string` 结构重写。
- `0005-listener-survives-network-drops` 按 master 的 `server-http.cpp` 重写，加入断网后每秒重绑。
- `0007-ps5lm-activity-hook` 按 master 的 `process_handler_response` 结构手工落盘。
- `0006-jinja-tojson-floats-as-python` 因 master 已有更完整的 `float_json` 跳过；`0009-introspection` 跳过。
- `main.cpp` 增加 master 必需的 `--allow-unauthenticated-tools`。
- `tts_server.cpp` 适配 `mtmd_helper::gen_audio` 新 API：`gen.init(lctx, mctx)` + `gen.valid()`。
- 版本号 `0.1.0 → 0.2.0`；五引擎与 UI 保留。

### 实机验证

- PS5 `PPSA99577` 已启动；`8099`、`8001`、`8002`、`8003`、`8004`、`8005` 均返回 200。
- 文字引擎真实推理 HTTP 200，约 `79.5 tok/s`，`system_fingerprint` 为 `b2-0869d0d`，确认不是旧 b11608。
- VoxCPM 加载 `28.9 s`，48 kHz，14 线程。
- 图像 / 视频 / 三维只做了健康检查，尚未跑生成任务。

### 未包含

- PS5LM v0.11 应用层全量合并。
- PS5SD 1.8.5 → 1.11.0 升级。
- sd.cpp `32d516c` 移植。
- Inkling 模型未放入 `PS5MM/models`，未切换默认文本模型。

### 构建注意

- `third_party/llama.cpp/` 被 `.gitignore` 排除；构建前需放置基线 `dfab7b1` 并应用 `patches/`。
- 本地 llama.cpp 子仓库提交：`0869d0d`。
- WSL 重启后 `/tmp/rife-shd` 会清空，链接前需重新生成 RIFE shader 头，否则会缺 `ps5mm::interp_register_routes`。

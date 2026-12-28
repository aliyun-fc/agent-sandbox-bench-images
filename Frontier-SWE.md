# Frontier-SWE 镜像映射

`cn-beijing`、`ap-southeast-8`、`cn-chengdu`、`cn-hongkong`、`cn-hangzhou`、`ap-southeast-1`、`cn-shanghai`、`cn-shenzhen`、`ap-northeast-1`、`us-east-1`、`us-west-1`、`cn-wulanchabu`、`cn-zhongwei`。

## Micro 镜像兼容性

在[已验证的 10 个地域](README.md#特殊规格适用地域)，以下 5 个镜像使用 **8 核 CPU、16 GiB 内存、30 GiB 磁盘** 预热成功。创建沙箱时请同时调整这三项配置。

- `ghcr.io/proximal-labs/frontier-swe/pcqm4mv2-autoresearch:v4`（摘要前缀 `320565129e58`）
- `ghcr.io/proximal-labs/frontier-swe/inference-system-optimization:v4`（摘要前缀 `552f44046680`）
- `ghcr.io/proximal-labs/frontier-swe/granite-mamba2-inference-optimization:v4`（摘要前缀 `911a2b7a3da6`）
- `ghcr.io/proximal-labs/frontier-swe/modular-stack-wan21:v4`（摘要前缀 `99cfd516938e`）
- `ghcr.io/proximal-labs/frontier-swe/optimizer-design-task:v4`（摘要前缀 `ee4106fe2bbb`）

## 镜像映射

下表为杭州地址，其他地域将主机名中的 cn-hangzhou 替换为上面的地域 ID。

| 原始镜像 | FC-E2B 杭州镜像 |
|---|---|
| `ghcr.io/proximal-labs/frontier-swe/git-to-zig:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:04a78190d62e_ghcr.io_proximal-labs_frontier-swe_git-to-zig-v4` |
| `ghcr.io/proximal-labs/frontier-swe/notebook-compression:v5` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:09ee7d7393ed_ghcr.io_proximal-labs_frontier-swe_notebook-compression-v5` |
| `ghcr.io/proximal-labs/frontier-swe/lua-native-compiler:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:20d39c61f936_ghcr.io_proximal-labs_frontier-swe_lua-native-compiler-v4` |
| `ghcr.io/proximal-labs/frontier-swe/ffmpeg-swscale-rewrite:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:21768caa74f8_ghcr.io_proximal-labs_frontier-swe_ffmpeg-swscale-rewrite-v4` |
| `ghcr.io/proximal-labs/frontier-swe/cranelift-codegen-opt:v6` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:2d2d6c43fe87_ghcr.io_proximal-labs_frontier-swe_cranelift-codegen-opt-v6` |
| `ghcr.io/proximal-labs/frontier-swe/pcqm4mv2-autoresearch:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:320565129e58_ghcr.io_proximal-labs_frontier-swe_pcqm4mv2-autoresearch-v4` |
| `ghcr.io/proximal-labs/frontier-swe/postgres-sqlite-wire-adapter:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:43a9a13aa3ea_ghcr.io_proximal-labs_frontier-swe_postgres-sqlite-wire-adapter-v4` |
| `ghcr.io/proximal-labs/frontier-swe/libexpat-to-x86asm:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:45e1d9c0294a_ghcr.io_proximal-labs_frontier-swe_libexpat-to-x86asm-v4` |
| `ghcr.io/proximal-labs/frontier-swe/inference-system-optimization:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:552f44046680_ghcr.io_proximal-labs_frontier-swe_inference-system-optimization-v4` |
| `ghcr.io/proximal-labs/frontier-swe/revideo-perf-opt:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:675d29849327_ghcr.io_proximal-labs_frontier-swe_revideo-perf-opt-v4` |
| `ghcr.io/proximal-labs/frontier-swe/granite-mamba2-inference-optimization:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:911a2b7a3da6_ghcr.io_proximal-labs_frontier-swe_granite-mamba2-inference-optimization-v4` |
| `ghcr.io/proximal-labs/frontier-swe/modular-stack-wan21:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:99cfd516938e_ghcr.io_proximal-labs_frontier-swe_modular-stack-wan21-v4` |
| `ghcr.io/proximal-labs/frontier-swe/frogsgame-rl:v5` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:b498c2b1d4d5_ghcr.io_proximal-labs_frontier-swe_frogsgame-rl-v5` |
| `ghcr.io/proximal-labs/frontier-swe/dependent-type-checker:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:bb2a5be530b0_ghcr.io_proximal-labs_frontier-swe_dependent-type-checker-v4` |
| `ghcr.io/proximal-labs/frontier-swe/dart-style-haskell:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:c0d816853d0b_ghcr.io_proximal-labs_frontier-swe_dart-style-haskell-v4` |
| `ghcr.io/proximal-labs/frontier-swe/pyright-type-checking-optimization:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:e0be42cc881e_ghcr.io_proximal-labs_frontier-swe_pyright-type-checking-optimization-v4` |
| `ghcr.io/proximal-labs/frontier-swe/optimizer-design-task:v4` | `fc-e2b-registry.cn-hangzhou.cr.aliyuncs.com/bench-v2/swebench:ee4106fe2bbb_ghcr.io_proximal-labs_frontier-swe_optimizer-design-task-v4` |

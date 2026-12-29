# agent-sandbox-bench-images

各数据集页面列出原始镜像、FC-E2B 杭州镜像地址及地域范围。在其他地域使用时，将主机名中的 `cn-hangzhou` 替换为对应地域 ID，保留仓库路径和标签。

## Micro 镜像兼容性

创建沙箱前，先在数据集页面核对目标地域和镜像规格。**已复制**表示镜像已分发到仓库。**已预热**表示镜像在该地域使用对应规格预热成功。**暂不兼容**的镜像即使已复制，也无法通过调整资源规格完成预热。

| 规格 | CPU | 内存 | 磁盘 |
|---|---:|---:|---:|
| 默认 | 2 核 | 4 GiB | 15 GiB |
| 30 GiB 磁盘 | 8 核 | 16 GiB | 30 GiB |
| 60 GiB 磁盘 | 16 核 | 32 GiB | 60 GiB |

### 特殊规格适用地域

30 GiB 和 60 GiB 规格的验证范围包括以下 10 个地域，其他地域请单独确认。

- 中国内地：`cn-beijing`、`cn-hangzhou`、`cn-shanghai`、`cn-shenzhen`、`cn-chengdu`
- 中国香港及东南亚：`cn-hongkong`、`ap-southeast-1`、`ap-southeast-8`
- 美国：`us-east-1`、`us-west-1`

比对镜像时，可在 FC-E2B 镜像地址的冒号后查看 12 位摘要前缀。

- [Frontier-SWE](Frontier-SWE.md)、[SWE-rebench V2 hub](SWE-rebench-V2-hub.md)、[Scale-SWE](Scale-SWE.md) 和 [SEC-bench Pro](SEC-bench-Pro.md) 中的部分镜像使用 30 GiB 磁盘。
- [SWE-rebench V1](SWE-rebench-V1.md) 的两个 darts 镜像按地域选择规格。[SWE-smith](SWE-smith.md) 有两个镜像分别使用 30 GiB 和 60 GiB 磁盘。
- [Terminal Bench 4.0.0](Terminal-Bench-v4.0.0.md) 和 [4.1.0](Terminal-Bench-v4.1.0.md) 各有一个 MySQL 辅助镜像暂不兼容。两个版本在法兰克福仅完成复制。

地域信息反映建表时的状态。SWE-bench Pro 和 Pro V2 尚无全批次完成预热的地域。

## SWE 数据集

- [DeepSWE](DeepSWE.md)
- [Frontier-SWE](Frontier-SWE.md)
- [SWE-Atlas](SWE-Atlas.md)
- [SWE-Gym](SWE-Gym.md)
- [SWE-bench Full Test](SWE-bench-Full-Test.md)
- [SWE-bench Multilingual](SWE-bench-Multilingual.md)
- [SWE-bench Pro](SWE-bench-Pro.md)
- [SWE-bench Pro V2](SWE-bench-Pro-V2.md)
- [SWE-bench Verified](SWE-bench-Verified.md)
- [SWE-rebench V1](SWE-rebench-V1.md)
- [SWE-rebench V2](SWE-rebench-V2.md)
- [SWE-rebench V2 hub](SWE-rebench-V2-hub.md)
- [SWE-smith](SWE-smith.md)
- [Scale-SWE](Scale-SWE.md)

## 其他数据集

- [Terminal Bench 4.0.0](Terminal-Bench-v4.0.0.md)
- [Terminal Bench 4.1.0](Terminal-Bench-v4.1.0.md)
- [TB 2.1](TB-2.1.md)
- [NL2RepoBench](NL2RepoBench.md)
- [ProgramBench](ProgramBench.md)
- [SEC-bench](SEC-bench.md)
- [SEC-bench Pro](SEC-bench-Pro.md)
- [Toolathlon](Toolathlon.md)
- [Mars base](Mars-base.md)

## 模板镜像

- [Template Release](Template-Release.md)

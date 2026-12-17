# 在 macOS 上用 PyTorch 调用 RX 5700 XT

[English](README.md) | **简体中文**

我在 **macOS Sequoia 15.2** 上通过 PyTorch 的 MPS/Metal 后端调用了 RX 5700 XT。Ryzen 9 3900X 没有核显，这台电脑只有一张 RX 5700 XT，PyTorch 把对应的 MPS 设备显示为 `mps:0`。这套配置无需安装 CUDA 或 ROCm。

## 运行 Notebook

打开[中文 Notebook](install_pytorch_mps_rx5700xt_CN.ipynb)，从 `uv` 和 Conda 中选一种安装方式。依次检查环境、在 MPS 上计算张量的平方、运行 FP16 矩阵乘法短测。最后一节演示了如何把模型和输入移到 MPS，并介绍了显存不足或算子不受支持时的处理办法。

环境检查要求关闭 CPU 回退。如果之前开启过，请在启动 JupyterLab 的命令前加上 `env -u PYTORCH_ENABLE_MPS_FALLBACK`。

## 实测环境

| 项目 | 配置 |
|---|---|
| CPU / GPU | Ryzen 9 3900X / Radeon RX 5700 XT 8 GB |
| macOS | Sequoia 15.2，x86_64，Metal 3 |
| Python | 3.11 |
| PyTorch | 2.2.2 |
| NumPy | 1.26.4 |

这台机器需要 macOS x86_64 版 PyTorch。2.2.x 是最后一个提供这种官方安装包的系列，所以这里固定使用 2.2.2。

## Sequoia 15.2 实测结果

| 项目 | 结果 |
|---|---:|
| MPS 设备 | `mps:0`，验证通过 |
| 短时矩阵测试 | **6.36 TFLOP/s** |
| 五分钟压力测试平均性能 | **6.49 TFLOP/s** |
| 压力测试期间的 GPU 占用率 | 约 95%–100% |
| GPU 核心最高温度 | 97°C |

Notebook 运行的是短测。表里的五分钟数据来自另一次压力测试。后台负载、显卡频率和散热都会影响吞吐量。压测时 GPU 核心温度最高达到 **97°C**，已经偏高，长时间训练前建议先检查散热。

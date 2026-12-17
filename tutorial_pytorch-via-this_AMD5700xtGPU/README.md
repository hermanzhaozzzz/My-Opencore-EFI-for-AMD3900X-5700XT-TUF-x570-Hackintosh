# Using the RX 5700 XT with PyTorch on macOS

**English** | [简体中文](README_CN.md)

I ran PyTorch on a Radeon RX 5700 XT using Apple’s MPS/Metal backend on **macOS Sequoia 15.2**. The Ryzen 9 3900X has no integrated graphics, and the RX 5700 XT is the only GPU in this machine. PyTorch lists the MPS device as `mps:0`. This setup requires neither CUDA nor ROCm.

## Run the notebook

Open the [English notebook](install_pytorch_mps_rx5700xt.ipynb) and choose either `uv` or Conda. Check the environment, square a tensor on MPS, then run the short FP16 matrix benchmark. The last section shows how to move a model and its inputs to MPS and what to try if you run out of memory or encounter an unsupported operation.

The environment check requires CPU fallback to be off. If you previously enabled it, prefix the JupyterLab launch command with `env -u PYTORCH_ENABLE_MPS_FALLBACK`.

## Tested environment

| Item | Configuration |
|---|---|
| CPU / GPU | Ryzen 9 3900X / Radeon RX 5700 XT 8 GB |
| macOS | Sequoia 15.2, x86_64, Metal 3 |
| Python | 3.11 |
| PyTorch | 2.2.2 |
| NumPy | 1.26.4 |

I pinned PyTorch to 2.2.2 because 2.2.x was the last series with official macOS x86_64 packages. This machine needs the x86_64 build.

## Results on Sequoia 15.2

| Test | Result |
|---|---:|
| MPS device | Passed on `mps:0` |
| Short matrix test | **6.36 TFLOP/s** |
| Five-minute stress test, average | **6.49 TFLOP/s** |
| GPU utilization during the stress test | About 95%–100% |
| Peak GPU die temperature | 97°C |

The notebook runs the short benchmark. The five-minute figures come from a separate stress test. Background load, clock speed and cooling affect throughput. The GPU reached **97°C** during the longer test, so check your cooling before a long training run.

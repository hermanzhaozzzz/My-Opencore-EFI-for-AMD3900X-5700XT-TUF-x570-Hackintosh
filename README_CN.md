# Ryzen 9 3900X + RX 5700 XT 黑苹果 EFI

[English](README.md) | **简体中文**

这是我在 Ryzen 9 3900X、RX 5700 XT 和 ASUS TUF Gaming X570 上使用的 OpenCore 1.0.7 RELEASE 配置。两条分支都使用 **`MacPro7,1`**。

## 按 macOS 版本选择分支

| 目标系统 | EFI 分支 | 本机实测 |
|---|---|---|
| macOS Tahoe 26 | [`master`](https://github.com/hermanzhaozzzz/My-Opencore-EFI-for-AMD3900X-5700XT-TUF-x570-Hackintosh/tree/master) | 26.7.4 |
| macOS Sequoia 15 及更早版本 | [`sequoia-15-and-earlier`](https://github.com/hermanzhaozzzz/My-Opencore-EFI-for-AMD3900X-5700XT-TUF-x570-Hackintosh/tree/sequoia-15-and-earlier) | Sequoia 15.2、15.7.9 |

当前页面对应 **Sequoia 15 及更早版本的旧分支**。点击上表中的分支名，下载该分支的完整 `EFI` 目录，保留点号开头的隐藏文件。早于 Sequoia 的版本没有逐一验证。

## 使用前的准备

1. 备份现有的可启动 EFI，保留一个可用的备用引导盘。
2. 打开 `EFI/OC/config.plist` 的 `PlatformInfo → Generic`，保持 `SystemProductName` 为 `MacPro7,1`。
3. 使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 为自己的机器生成并填写 `SystemSerialNumber`、`MLB` 和 `SystemUUID`，另填入固定的 6 字节 `ROM`。已有同机型配置的用户可沿用自己原来的四项值。
4. 用 [OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools) 检查配置，核对 USB 映射是否符合自己的主板和接线。

> [!WARNING]
> 仓库中的三码留空，`ROM` 为六个零字节。请先填好这四项再启动。

## 为什么一定要用 `MacPro7,1`

我最初使用 `iMac20,2`，系统可以启动，但 Bilibili 视频和屏幕共享会明显卡顿。
Ryzen 9 3900X 没有核显，切换到 `MacPro7,1` 后，相关任务能够正常交给
RX 5700 XT，卡顿随即消失。

切换后，我同时播放了 **8 路 4K 视频**，画面依然非常流畅；使用 PyTorch MPS
对 RX 5700 XT 进行持续压力测试也一切正常。测试代码和结果见
[PyTorch MPS 教程](tutorial_pytorch-via-this_AMD5700xtGPU/README_CN.md)。

## 硬件配置

| 硬件 | 型号 |
|---|---|
| CPU | AMD Ryzen 9 3900X 3.8 GHz |
| GPU | 蓝宝石 Radeon RX 5700 XT 8 GB 超白金极光特别版 |
| 主板 | ASUS TUF Gaming X570，无 Wi-Fi 版 |
| 内存 | 金士顿 DDR4，16 GB × 4，共 64 GB，2666 MHz |
| macOS 固态硬盘 | 梵想 S790 4 TB（NVMe） |
| Windows 固态硬盘 | 西部数据 SN550 500 GB NVMe |
| Wi-Fi / 蓝牙 | 奋威 FV-T919 |
| 声音 | 显示器通过 HDMI/DisplayPort 外接音频；主板音频接口也已测试可用 |
| 机箱 | 恩杰 NZXT H710i 黑红版 |
| CPU 水冷 | 恩杰 NZXT Kraken X73 360 mm |
| 电源 | 海韵 GX750 750 W，金牌全模组 |

## Sequoia 测试记录

- macOS 与 Windows 双系统启动
- RX 5700 XT 图形加速
- Bilibili 视频、8 路 4K 视频同时播放和屏幕共享
- PyTorch 通过 MPS/Metal 调用 RX 5700 XT
- Wi-Fi、蓝牙和 AirDrop
- USB 2.0、USB 3.0、睡眠与唤醒
- HDMI/DisplayPort 音频和主板音频接口

本轮测试使用 Wi-Fi，没有重新测试 Realtek 有线网卡。

### 已知限制

- Sidecar 无法使用。
- iPhone 镜像无法使用。

## Wi-Fi 与蓝牙

如果第一次进入 macOS 后奋威 FV-T919 无法使用，请安装
[OpenCore Legacy Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/)，
执行 **Post-Install Root Patch**，然后重启。

系统更新可能会清除 Root Patch；遇到 Wi-Fi 或蓝牙消失时，重新执行一次即可。

## 系统升级建议

此分支保留 Sequoia 的驱动和 OCLP 使用说明。升级到 macOS Tahoe 26 时，请先备份 EFI，再切换到 [`master`](https://github.com/hermanzhaozzzz/My-Opencore-EFI-for-AMD3900X-5700XT-TUF-x570-Hackintosh/tree/master)，沿用自己的 `MacPro7,1` 身份。

## 额外教程福利

- [LiquidBar](https://github.com/hermanzhaozzzz/LiquidBar)：我开发的 NZXT 机箱风扇、
  水冷泵功率和温度监控工具。强烈建议使用同款机箱和水冷的用户安装。
- [通过 MPS/Metal 在 PyTorch 中调用 RX 5700 XT](tutorial_pytorch-via-this_AMD5700xtGPU/README_CN.md)：
  包含 `uv` 和 Conda 安装方法、最小验证代码、压力测试和本机实测结果。

## 联系与赞助

- 作者：Herman ZHAO
- 邮箱：hermanzhaozzzz@gmail.com
- 最近维护于 2026 年 12 月 17 日

整理 EFI、反复重启测试和编写教程都需要不少时间。如果这个项目帮你少走了一些
弯路，欢迎请我喝杯咖啡。赞助完全自愿，也感谢你的使用和反馈。

| 支付宝 | 微信支付 |
|:---:|:---:|
| <img src="pictures/sponsor-alipay.jpg" alt="支付宝赞助二维码" width="280"> | <img src="pictures/sponsor-wechat-pay.jpg" alt="微信支付赞助二维码" width="280"> |

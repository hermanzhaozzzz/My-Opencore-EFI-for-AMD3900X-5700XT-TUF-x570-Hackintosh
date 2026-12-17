# Hackintosh EFI for Ryzen 9 3900X and RX 5700 XT

**English** | [简体中文](README_CN.md)

I use OpenCore 1.0.7 RELEASE on a Ryzen 9 3900X, RX 5700 XT and ASUS TUF Gaming X570. Both branches use **`MacPro7,1`**.

## Choose a branch for your macOS version

| Target macOS | EFI branch | Tested on this machine |
|---|---|---|
| macOS Tahoe 26 | [`master`](https://github.com/hermanzhaozzzz/My-Opencore-EFI-for-AMD3900X-5700XT-TUF-x570-Hackintosh/tree/master) | 26.7.4 |
| macOS Sequoia 15 and earlier | [`sequoia-15-and-earlier`](https://github.com/hermanzhaozzzz/My-Opencore-EFI-for-AMD3900X-5700XT-TUF-x570-Hackintosh/tree/sequoia-15-and-earlier) | Sequoia 15.2 and 15.7.9 |

This is the **legacy branch for Sequoia 15 and earlier**. Follow the branch link above and copy its entire `EFI` directory, including hidden files. I have not tested every release before Sequoia.

## Before you use it

1. Back up your working EFI and keep a bootable fallback drive.
2. Open `EFI/OC/config.plist` at `PlatformInfo → Generic`. Keep `SystemProductName` set to `MacPro7,1`.
3. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate your own `SystemSerialNumber`, `MLB` and `SystemUUID`. Set a stable six-byte `ROM` separately. If you already use this model on the same machine, carry over your own four values.
4. Check the configuration with [OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools) and verify the USB map against your motherboard and wiring.

> [!WARNING]
> The three identifiers are blank and `ROM` contains six zero bytes. Fill in all four fields before booting.

## Why `MacPro7,1` matters

I originally used `iMac20,2`. The system booted, but Bilibili video and screen
sharing stuttered badly. The Ryzen 9 3900X has no integrated GPU. After changing
the SMBIOS to `MacPro7,1`, those workloads were handled correctly by the
RX 5700 XT and the stuttering disappeared.

I then played **eight 4K videos simultaneously** without visible stuttering and
ran a sustained PyTorch MPS stress test on the RX 5700 XT without issues. The
test code and results are available in the
[PyTorch MPS tutorial](tutorial_pytorch-via-this_AMD5700xtGPU/README.md).

## Hardware

| Component | Model |
|---|---|
| CPU | AMD Ryzen 9 3900X 3.8 GHz |
| GPU | Sapphire Radeon RX 5700 XT 8 GB NITRO+ Special Edition |
| Motherboard | ASUS TUF Gaming X570, non-Wi-Fi edition |
| Memory | Kingston DDR4, 16 GB × 4, 64 GB total, 2666 MHz |
| macOS SSD | Fanxiang S790 4 TB NVMe |
| Windows SSD | Western Digital SN550 500 GB NVMe |
| Wi-Fi / Bluetooth | Fenvi FV-T919 |
| Audio | Monitor audio over HDMI/DisplayPort; motherboard audio jacks also tested working |
| Case | NZXT H710i, black/red |
| CPU cooler | NZXT Kraken X73 360 mm AIO |
| Power supply | Seasonic GX750 750 W, 80 Plus Gold, fully modular |

## Sequoia test results

- macOS and Windows dual boot
- RX 5700 XT graphics acceleration
- Bilibili playback, eight simultaneous 4K videos and screen sharing
- PyTorch on the RX 5700 XT through MPS/Metal
- Wi-Fi, Bluetooth and AirDrop
- USB 2.0, USB 3.0, sleep and wake
- HDMI/DisplayPort audio and motherboard audio jacks

I used Wi-Fi during this round of testing and did not retest the Realtek wired
network interface.

### Known limitations

- Sidecar is unavailable.
- iPhone Mirroring is unavailable.

## Wi-Fi and Bluetooth

If the Fenvi FV-T919 does not work after the first macOS login, install
[OpenCore Legacy Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/),
run **Post-Install Root Patch**, and reboot.

A system update may remove the root patches. If Wi-Fi or Bluetooth disappears,
apply them again.

## macOS updates

This branch retains the Sequoia drivers and OCLP instructions. Before upgrading to macOS Tahoe 26, back up your EFI, switch to [`master`](https://github.com/hermanzhaozzzz/My-Opencore-EFI-for-AMD3900X-5700XT-TUF-x570-Hackintosh/tree/master) and carry over your own `MacPro7,1` identity.

## Extra tutorials and tools

- [LiquidBar](https://github.com/hermanzhaozzzz/LiquidBar): my utility for
  controlling NZXT case fans and liquid-cooling pump power while monitoring
  temperatures. I strongly recommend it for the same case and cooler.
- [Use the RX 5700 XT from PyTorch through MPS/Metal](tutorial_pytorch-via-this_AMD5700xtGPU/README.md):
  `uv` and Conda setup, minimal verification code, a stress test and measured
  results from this machine.

## Contact and support

- Maintainer: Herman ZHAO
- Email: hermanzhaozzzz@gmail.com
- Last updated December 17, 2026

Maintaining the EFI, testing it through repeated reboots and writing the related
tutorials all take time. If this project saved you some trouble, you are welcome
to buy me a coffee. Support is entirely optional, and feedback is always welcome.

| Alipay | WeChat Pay |
|:---:|:---:|
| <img src="pictures/sponsor-alipay.jpg" alt="Alipay support QR code" width="280"> | <img src="pictures/sponsor-wechat-pay.jpg" alt="WeChat Pay support QR code" width="280"> |

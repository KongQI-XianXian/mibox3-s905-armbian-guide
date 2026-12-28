# mibox3-s905-armbian-guide
小米盒子3 (MDZ-16-AA / S905) 绕过 TWRP 刷入 Armbian 完整记录与教程
> **设备信息**：小米盒子 3 (`MDZ-16-AA` / 内部代号 `JurassicPark` / `S905-H` / `gxbb` 平台，1GB RAM + 4GB eMMC)  
> **原始环境**：Android 5.1.1 (`userdebug`)，内置第三方 Recovery（TWRP）  
> **目标系统**：Armbian (`ophub/amlogic-s9xxx-armbian`，Debian 13 `trixie` / Linux `6.12.122`)

---------------------------------------------------------------------
设备：
**MDZ‑16‑AA，官方最初叫小米盒子 3，后来市场也常叫小米盒子 3C（国内版，MIUI TV）；MDZ‑16‑AB 是国际 Android TV 版，不是同一个**。

## 上市与价格
- **发布：2015‑10‑27，小米发布会同步发布；随后开售**
- **首发定价：299 元人民币**；后期渠道/促销会更低，早已停产、无官方新机售价
- 官方没有公开“代工厂”固定名单，属于 OEM 代工；产地标注为国内。

## SoC
- 型号：Amlogic S905（板上常标 S905‑H，gxbb_p200）
- 工艺：**28 nm HKMG HPC**
- CPU：4×Cortex‑A53 @ 2.0 GHz，64 位 （armbian可调频8个频率）
- GPU：Mali‑450 MP5（3+2 核），750 MHz
- 视频：H.265 10bit、4K@60，HDMI 2.0，HDCP 2.2

## 内存（RAM）
- 官方规格：**1 GB DDR3 双通道**
- 拆机社区样本：常见是两颗 512 MB 南亚（Nanya）颗粒；**批次会换供应商，不能保证每台都是南亚**，官方不公布固定颗粒型号表。

## 存储（eMMC）
- 官方规格：**4 GB eMMC 5.0 高速闪存**
- 社区拆机样本：常见东芝（Toshiba）；
- 主播本机实测为东芝颗粒。

## 其余硬件参数
- 尺寸：101 × 101 × 19.5 mm；重量约 176.5 g，PC+ABS 黑色外壳
- 无线：2.4G + 5G Wi‑Fi（802.11ac，单天线）、蓝牙 4.1；**无板载有线网口**
- 接口：DC 电源（5.2 V / 2.1 A）、USB 2.0、HDMI 2.0、3.5 mm AV 复合口；无 TF 卡槽
- 原版系统：Android 5.1 + MIUI TV（GITV 内容）；遥控器分批次：早期标配蓝牙语音体感（带博世 6 轴传感器），后期 3C 批次有红外版本，配件清单有差异
- 音频：支持 DTS、杜比数字输出（看固件版本）

- -----------------------------------------------------------------

## 一、 核心结论与避坑（为什么放弃软改 `env`？）

1. **原厂引导与 TWRP 拦截**：在原厂 Android 引导（尤其是已经刷入 TWRP 第三方 Recovery）下，直接通过 `adb reboot update` 或手动修改 `env` 分区里的 `bootcmd` 并重算 CRC32，都很难稳定触发 U 盘里的 `aml_autoscript` 引导脚本。
2. **一劳永逸的终极方案**：**拆机短接 + 双公头 USB 线**，使用 Amlogic USB Burning Tool 线刷 7Ji 编译的纯净主线 U-Boot（`mibox3-bare-but-mainline-uboot.img`）到 eMMC。刷入后盒子彻底解放，直接通过标准的 `/extlinux/extlinux.conf` 从 U 盘引导任意主线内核的 Armbian。

所以只能短接刷入uboot
uboot下载链接：
https://github.com/7Ji/u-boot/releases/tag/v2023.01-mibox3
镜像文件：mibox3-bare-but-mainline-uboot.img

## 二、 准备工具与镜像

* **硬件**：
  * 8GB～16GB 老款 **USB 2.0** U 盘（Amlogic 引导较挑 U 盘）
  * **USB 双公头数据线**（建议插电脑机箱后置 USB 2.0 口）
  * 金属镊子（用于短接测试点）
  * usb扩展器：（只有一个usb口，连接u盘+键盘，进入系统后需要在显示器，输入无线密码）
  * USB 键盘（用于首次配网，或准备 USB 转 RJ45 网卡 / TTL 模块做无头调试）
* **软件与固件**：
  * 烧录工具：**Rufus**（或 balenaEtcher）、**Amlogic USB Burning Tool**（`v2.1.6` / `v2.2.0`）
  * 主线 U-Boot：[7Ji/u-boot `v2023.01-mibox3`](https://github.com/7Ji/u-boot/releases/tag/v2023.01-mibox3) → 下载 **`mibox3-bare-but-mainline-uboot.img`**（约 1.52 MB）
  * Armbian 镜像：从 [`ophub/amlogic-s9xxx-armbian`](https://github.com/ophub/amlogic-s9xxx-armbian/releases) 下载 `s905`（`gxbb`）专用 server 镜像，例如：`Armbian_27.02.0_amlogic_s905_trixie_6.12.122_server_2026.12.16.img.gz`

### Armbian S905 镜像下载地址：
https://github.com/ophub/amlogic-s9xxx-armbian
网页中s905	Beelink-Mini-MX-2G, Sunvell-T95M, MXQ-Pro+4K, SumaVision-Q5	stable，这是内核
releases-选择对应的系统，我选的Debian 13，搜索s905缩小范围，问AI
Armbian_27.02.0_amlogic_s905_trixie_6.12.122_server_2026.12.16.img.gz
建议选上一代的系统，稳定，软件生态兼容性好


## 三、 完整刷机流程

### 步骤 1：制作 Armbian 启动 U 盘
1. 打开 Rufus，选中 8GB/16GB 的 USB 2.0 U 盘。
2. 引导类型选择下载好的 `Armbian_*_amlogic_s905_*.img.gz` 镜像（Rufus 4.9+ 支持直接读取 `.img.gz` 写入，无需手动解压）。
3. 写入完成后，拔插一次 U 盘，Windows 会挂载 `BOOT` 分区（若提示格式化另一个分区，**切勿格式化**）。

### 步骤 2：拆机短接 & 线刷主线 U-Boot（关键）
1. 拆开小米盒子 3 外壳，翻到 PCB 背面，找到**红外接收头附近的两个铜色测试点**。
2. 电脑打开 **USB Burning Tool**，点击 **文件 → 导入烧录包**，选中 **`mibox3-bare-but-mainline-uboot.img`**。
3. **不插盒子电源**，用金属镊子保持短接两个测试点，将双公头 USB 线一端插电脑后置 USB 2.0 口，另一端插小米盒子 3 USB 口。
4. 软件提示 **“连接成功”** 后松开镊子，点击 **开始** 进行烧录。

> **⚠️ 避坑提示（87% 报错）**：  
> 烧录至 **87%** 时可能会出现报错 `[0x32030201] UBOOT/获取返回/DiskInitial 命令出错`。这通常是供电不足或版本兼容性导致的——**此时前 1.5MB 的引导区往往已经写入成功**。可以先直接进入下一步插 U 盘测试是否已能启动；如果无法启动，可补插盒子电源线或更换 USB Burning Tool 版本重试。

### 步骤 3：配置主线引导文件（`/extlinux/extlinux.conf`）
刷入 7Ji 主线 U-Boot 后，**不再需要** `aml_autoscript` 和 `u-boot.ext`。

1. 在 U 盘 `BOOT` 分区根目录下新建文件夹 `extlinux`。
2. 在 `extlinux` 内新建文件 **`extlinux.conf`**，填入以下内容（注意将 `UUID` 替换为你自己镜像 `uEnv.txt` 中的实际 `root=UUID=...`）：

```text
label Armbian
    kernel /zImage
    initrd /uInitrd
    fdt /dtb/amlogic/meson-gxbb-p201.dtb
    append root=UUID=<你的_ROOTFS_UUID> rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 loglevel=1 voutmode=hdmi disablehpd=false overscan=100 sdrmode=auto video=HDMI-A-1:1920x1080@60e plymouth.enable=0
```
    
----------------------------------------------------------
四、 实测状态与优化记录
CPU 频率（S905-H + meson-gxbb-p201.dtb）：

支持 8 档动态变频：100 / 250 / 500 / 1000 / 1296 / 1536 / 1752 / 2016 MHz

默认调频策略：schedutil（待机温度约 49°C～51°C）

稳妥降频（可选）：若需 7×24 小时挂机更凉爽稳定，可将最高频率限制回原厂标称的 1536 MHz：

```bash
echo 1536000 > /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq
```

FinalShell 左侧监控显示 0% 排查：

Armbian 默认 Shell 为 zsh，可能导致 FinalShell 4.x 无法正常解析系统监控。如需恢复显示，可切换回 bash 后重连：

```bash
chsh -s /bin/bash
```
或直接使用自带的 htop / armbianmonitor -m 查看实时资源占用（更省 1GB 内存）。

（可选）写入内置 eMMC：U 盘稳定运行后，可参考 7Ji 的 gxbb-emmc.html 文档配合 ampart 工具重新规划 4GB eMMC 分区表并将系统写入内置闪存。



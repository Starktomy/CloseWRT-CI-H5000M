# CloseWRT-CI-H5000M

基于 [OpenWRT-CI-H5000M](https://github.com/Starktomy/OpenWRT-CI-H5000M) 的独立 H5000M 固件构建项目，参考 [VIKINGYFY/CloseWRT-CI](https://github.com/VIKINGYFY/CloseWRT-CI) 的厂商 SDK 集成方式。

五套固件统一编译 [chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/tree/25.12-dev-wifi7) 的 **`25.12-dev-wifi7`** 分支，使用 MediaTek `mt_wifi7` 厂商驱动、SDK HNAT 和 MT7987 WARP 3.1。默认 `25.12` 分支的 H5000M 设备仍选择 mt76，因此本仓库固定 Wi-Fi 7 SDK 分支。

[![Build](https://img.shields.io/github/actions/workflow/status/Starktomy/CloseWRT-CI-H5000M/MTK-AUTO.yml?branch=main&label=Firmware)](https://github.com/Starktomy/CloseWRT-CI-H5000M/actions)
[固件下载](https://github.com/Starktomy/CloseWRT-CI-H5000M/releases) · [下载页面](https://starktomy.github.io/CloseWRT-CI-H5000M/)

## 五套方案

| 配置 | 模组管理 | 风扇控制 |
|---|---|---|
| `H5000M-qmodem-next` | QModem Next | LianXia233 Rust 新版 |
| `H5000M-qmodem` | 经典 QModem | FAN789 原版 |
| `H5000M-modem-pro` | Modem Pro | FAN789 原版 |
| `H5000M-mt5700` | LianXia233/luci-app-mt5700 | LianXia233 Rust 新版 |
| `H5000M-mt5700m` | FAN789/luci-app-mt5700m + 原生串口传输 | FAN789 原版 |

每个固件只选择对应的一套模组管理。MT5700/MT5700M 表示两套管理方案；硬件目标均为 Hiveton H5000M。QModem Next 新风扇读取 QModem 温度缓存，关闭 MT5700 专用 RPC；MT5700 保留配套 RPC。

## 硬件与驱动

- SoC：MT7987A；无线：MT7992。`mt7996e` 是原开源模块名称，不能据此把无线芯片写成 MT7996。
- 系统：ImmortalWrt 25.12 开发分支；当前源码使用 Linux 6.12，具体提交与内核版本记录在每次 Release 中。
- 无线：`mt_wifi7`、`mt_hwifi`、MT7992 与 OSAL 配套；使用 `mtwifi-cfg-ucode` 和厂商 LuCI 页面。
- 加速：`kmod-mediatek_hnat`、WARP 3.1、RRO mode 5、`hnat-detect`、TurboACC MTK。首次启动关闭标准 `flow_offloading` / `flow_offloading_hw`，由 SDK HNAT 管理 PPE。
- USB 5G：保留通用 QMI、MBIM、ECM、NCM、RNDIS 和 AT 串口驱动；不混装提供同名模块的厂商 QMI 驱动。

SDK 无线配置位于 `Config/H5000M-MTK-WIFI7.txt`，从上游 MT7987/MT7992 示例提取 SDK 部分，设备仅选择 H5000M。使用 H5000M 原厂对应的 BE5040 iPAiLNA DAT 与备用 EEPROM。eMMC `factory` offset 0 读取 `0x1e00` 字节，校验大小和 MT7992 标识后优先使用；空分区、全零、全 FF 或错误芯片时，使用 SDK 自带的 `MT7991_MT7976_EEPROM_BE5040_iPAiLNA.bin`，只写入根文件系统的 `/lib/firmware/e2p`，不修改 factory 分区。S07 初始化先于 S10 无线模块加载。该默认 EEPROM 的来源见 [H5000M 上游移植记录](https://github.com/openwrt/openwrt/pull/21398)。射频与实际启动仍须实机验证。

这里的“CloseWRT”指厂商 SDK 驱动方案。系统、驱动源码、芯片二进制固件和插件分别遵守其自身许可证。

## 使用 CI

- **MTK-AUTO**：北京时间每月单数日（1、3、5…31 日）05:00 清理成功后批量构建五套方案，也可随时手动运行。开源仓库在双数日同一时间构建。`TEST=true` 时只执行插件测试和配置断言。
- **WRT-BUILD**：按需手动构建一套，或用 `TEST=true` 单独预检。
- **WRT-CORE**：两种入口共用的构建核心。
- **Auto-Clean**：北京时间每月单数日 05:00 执行；每种驱动 × 每套模组方案保留最近 **3** 个完整固件 Release；手动可勾选 `dry_run` 只预览。只有定时清理成功才联动 MTK-AUTO，手动清理和预览不会触发固件编译。

调度使用 `timezone: Asia/Shanghai`，按北京时间的每月日期划分单双数，不按 UTC 日期或固定 48 小时间隔；31 日与次月 1 日都由 SDK 构建。计划执行时间可能受 GitHub Actions 排队影响。

默认地址、SSID、密码、国家码和频宽统一在 `Config/OWRT-DEFAULT.txt` 修改。无线默认值直接注入厂商 ucode 的配置生成器，适配其动态设备名称。LuCI 默认主题、网络模式切换和在线升级插件沿用原项目。

设备在线升级使用 [H5000M-OTA 统一目录](https://starktomy.github.io/H5000M-OTA/)，可选择两个 CI 仓库的驱动、模组方案与历史版本。原 SDK 仓库下载页继续列出本仓库的日常构建。

历史版本按发布时间全局排序。当前 SDK 矩阵为 mt_wifi7 五套，正常保留至多 15 个日常版本；与开源仓库分别轮换。同驱动的不同源码共用保留名额。固件发布成功后再次清理超额版本，失败构建、草稿和未完成上传不会淘汰旧固件。

稳定版由 [H5000M-OTA](https://github.com/Starktomy/H5000M-OTA) 的手动工作流复制完整固件及 SHA256 到该仓库 Releases，长期保存；原 CI 构建被轮换后，稳定版副本仍可下载。

产物命名：`H5000M-<方案>-YYYYMMDD-sysupgrade.bin`。发布正文含源码提交、插件与风扇版本、内核版本、SHA256；只发布完整刷写镜像。

## 验证与实机检查

CI 在编译前验证五套方案互斥、USB 驱动、SDK 无线栈、WARP/RRO 参数、L1 profile 和风扇插件。新版风扇与 MT5700 后端由宿主 Rust 交叉编译，检查为静态 aarch64 ELF，再交给 OpenWrt 打包。

发布前还会拆开实际镜像检查 H5000M FIT 机型、6.12 内核加载地址、eMMC 启动参数、BE5040 EEPROM、S07 初始化脚本，以及 Samba4 排除。构建和这些检查通过证明镜像结构及打包配套正确。无线射频、风扇转速、USB 5G 拨号和 HNAT 实际卸载需在 H5000M 上测试。USB 以太网帧模式与 QMI/MBIM raw-IP 的路径不同，不能仅凭模块加载宣称全部获得硬件卸载；应检查双向 FOE/BIND 计数、CPU 占用与吞吐。`hnat-detect` 负责原生端口、外部接口和 `rxppd` 的配套配置。

## 来源与许可

- 原五套方案与构建逻辑：[Starktomy/OpenWRT-CI-H5000M](https://github.com/Starktomy/OpenWRT-CI-H5000M)
- SDK CI 参考：[VIKINGYFY/CloseWRT-CI](https://github.com/VIKINGYFY/CloseWRT-CI)
- 固件源码：[chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase/tree/25.12-dev-wifi7)
- 新版风扇：[LianXia233/luci-app-h5000m-fancontrol](https://github.com/LianXia233/luci-app-h5000m-fancontrol)
- MT5700：[LianXia233/luci-app-mt5700](https://github.com/LianXia233/luci-app-mt5700)
- MT5700M：[FAN789/luci-app-mt5700m](https://github.com/FAN789/luci-app-mt5700m)

CI 仓库采用 MIT 许可，保留原作者版权信息；第三方组件许可不变。

## H5000M 统一 OTA

客户端由 [H5000M-OTA](https://github.com/Starktomy/H5000M-OTA) 子目录导入，支持驱动、五套方案和历史版本选择。构建期将真实身份写入 `/usr/share/h5000m/firmware.json`。

同驱动＋同模组方案可选保留配置（默认清空）；跨驱动、跨方案或当前身份未知时必须清空。后端强制执行，重装或切换历史版本也不能跳过 SHA256 和机型检查。稳定版复制到 OTA 仓库 Releases 长期保存。

此前已发布的固件未包含本次客户端改造，首次迁移请取消保留配置并刷入新版。

全部五套方案默认不安装 Samba4（服务、客户端、工具和 LuCI 页面）；构建检查会拒绝额外配置或依赖重新选入 Samba4。

## SDK 启动排查（2026-11-17）

用户反馈旧 SDK 五套均无法启动；现已纠正 BE6500/BE5040 与 EEPROM 回退配置。SDK 的 `factory` 可能本就为空，不能把“分区存在”当作“有有效校准数据”。旧配置还把输出文件 `e2p` 作为自身回退路径，驱动遇到空数据后再次读取同一个无效文件。

参考 CloseWRT-CI 当前只包含 MT7981/MT7986，不能据此认定 H5000M 已完成实机适配。保留 SDK 6.12 自己的内核加载地址 `0x40000000` 与 kernel/rootfs eMMC 布局；不照搬 Padavan 6.6 的 `0x40080000`。补齐显式串口参数 `console=ttyS0,115200n8`，便于取得启动日志。

这些是源码和镜像检查发现的确定问题，尚不能在没有串口日志的情况下断言其解释了整机无法启动。新构建需不保留配置刷写并实测。有系统访问时，可检查 `/tmp/h5000m-wifi-eeprom.log` 和 `logread -e h5000m-wifi`；若仍无网口或持续重启，需要串口日志区分 U-Boot、内核、eMMC 挂载与驱动加载阶段。

## 上游同步

2026-12-16 同步的 CI、无线默认值、MT5700 后端与 OTA 更新及项目差异见 [UPSTREAM.md](UPSTREAM.md)。

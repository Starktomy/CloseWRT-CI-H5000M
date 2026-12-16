# H5000M SDK 历史构建

开源和 SDK 固件均已迁至 [OpenWRT-CI-H5000M](https://github.com/Starktomy/OpenWRT-CI-H5000M)。本仓库已停止编译、定时清理和发布，保留原有源码及 [历史 Releases](https://github.com/Starktomy/CloseWRT-CI-H5000M/releases)。

- 从[统一下载页](https://starktomy.github.io/H5000M-OTA/)选择驱动、模组方案和版本。
- 在 [H5000M-BUILD](https://github.com/Starktomy/OpenWRT-CI-H5000M/actions/workflows/MTK-AUTO.yml) 手动构建，SDK 的驱动标识为 `mt_wifi7`。
- 旧客户端首次迁移请下载新固件，核对 SHA256 后手动刷入并清空配置。

# 童长记 · 发布通道

本仓库只承载童长记 App 的更新清单与安装包，**不含任何源代码**。源代码库为私有仓库，不对外开放。

- `update.json`：应用内「检查更新」读取的清单（经 jsDelivr 分发），字段 version / notes / apk_url / apk_sha256 / release_url
- Releases：每个版本的 APK 附件，文件名 `kidgrow-<版本>.apk`

App 的 `UpdateChecker` 先查本仓库的 latest release，再回退到 `update.json`；下载优先 GitHub 直连，失败依次走 ghproxy.net、gh-proxy.com、ghfast.top，并在安装前校验 SHA-256。

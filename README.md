# Zn轻图 发布资产仓库

本仓库**仅存放 Zn轻图 的更新清单与安装包**，不包含任何源码。

## 客户端读取的固定地址

Zn轻图 桌面客户端通过 Tauri Updater 自动检查更新，读取以下两个固定地址：

- 安装版：`https://github.com/zhuzhinan/zn-qing-tu-releases/releases/latest/download/latest-installer.json`
- 便携版：`https://github.com/zhuzhinan/zn-qing-tu-releases/releases/latest/download/latest-portable.json`

`releases/latest` 始终指向最新发布的正式 Release，因此客户端配置一次后不需要随版本修改。

## 每个 Release 包含的资产

| 文件 | 说明 |
|---|---|
| `latest-installer.json` | 安装版更新清单 |
| `ZnQingTu_<ver>_x64-setup.exe` | 安装版安装器（新客户下载） |
| `ZnQingTu_<ver>_x64-setup.nsis.zip` | 安装版更新包（更新器下载这个） |
| `...nsis.zip.sig` | 上述更新包的签名 |
| `latest-portable.json` | 便携版更新清单 |
| `ZnQingTu.exe` | 便携版单文件程序 |
| `ZnQingTu.exe.sig` | 便携版签名 |

## 发布方式

由本地 `scripts/release.ps1` 通过 GitHub CLI 自动上传，无需在本仓库手工操作。

## 维护须知

- 仓库必须保持 **Public**。私有仓库的 Release 资产无法被更新器匿名下载。
- Release 必须是正式发布，不能勾选 draft 或 pre-release，否则 `releases/latest` 不会指向它。
- 版本号必须递增。GitHub 按 Release 的**发布时间**判定 latest，不按版本号排序，所以要修 2.4.0 就发 2.4.1，不能回头补发 2.3.1。
- 公开仓库意味着安装包可被任何人下载。Zn轻图 的防护应放在授权校验层，而不是依赖安装包保密。
- 每个版本约占用 50MB，积累较多后建议清理旧版本的大文件，保留最近 3–5 个版本即可。

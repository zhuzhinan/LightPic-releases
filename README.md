# LightPic 发布资产仓库

本仓库是 **LightPic** 的官方在线更新源，**只存放更新清单与安装包，不包含任何源码**（源码在私有仓库维护）。

## 客户端读取的固定地址

LightPic 桌面客户端通过 Tauri Updater 自动检查更新，读取下表两个固定地址（已编译进 EXE，不随版本变化）：

| 通道 | 清单地址 |
|---|---|
| 安装版 | `https://ghproxy.net/https://github.com/zhuzhinan/LightPic-releases/releases/latest/download/latest-installer.json` |
| 便携版 | `https://ghproxy.net/https://github.com/zhuzhinan/LightPic-releases/releases/latest/download/latest-portable.json` |

- 必须加镜像前缀：release 资产的真实域名 `*.githubusercontent.com` 在国内不可直连。备用前缀为 `https://gh-proxy.com/`。
- `releases/latest` 始终指向最新发布的正式 Release（按发布时间排序），因此客户端配置一次后无需随版本修改；发布时补丁号必须递增，且不能勾 draft / prerelease。

## 每个 Release 包含的资产

| 文件 | 说明 |
|---|---|
| `latest-installer.json` | 安装版更新清单（版本号、说明、下载地址、签名） |
| `LightPic_<ver>_x64-setup.exe` | 安装版安装器（新客户直接下载；同时就是安装版的更新包） |
| `LightPic_<ver>_x64-setup.exe.sig` | 上述安装器 / 更新包的 minisign 签名 |
| `latest-portable.json` | 便携版更新清单 |
| `LightPic.exe` | 便携版单文件程序（同时就是便携版的更新包） |
| `LightPic.exe.sig` | 便携版更新包的 minisign 签名 |

> Tauri 2.13 起，NSIS 通道的更新产物就是安装器本体加 `.exe.sig`，不再生成 `.nsis.zip`。

## 安全模型

- 更新包内容由客户端内置的 minisign 公钥（Ed25519）校验，未通过验签的字节不会被安装。
- 第三方镜像只影响下载速度，**无法投毒**：即使镜像返回伪造文件，客户端也会在验签阶段拒绝。
- 私钥只存在于作者本机，从不进入任何仓库、Release 或安装包。

## 发布方式

由本地 `scripts/release.ps1` 通过 GitHub CLI 自动上传，无需在本仓库手工操作。流程：同步版本号 → 构建安装版 / 便携版 → 签名 → 生成两份清单 → 创建 Release 并标记 latest → 输出 SHA256SUMS。

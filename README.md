# LightPic 发布资产仓库

本仓库是 **LightPic** 的官方在线更新源，**只存放更新清单与安装包，不包含任何源码**（源码在私有仓库维护）。

当前最新版本：**v2.3.6**

## 客户端读取的固定地址

LightPic 桌面客户端通过 Tauri Updater 自动检查更新。地址已编译进 EXE，不随版本变化；**官方 GitHub 直连优先，镜像仅作兜底**：

| 通道 | ① 官方（默认） |
|---|---|
| 安装版 | `https://github.com/zhuzhinan/LightPic-releases/releases/latest/download/latest-installer.json` |
| 便携版 | `https://github.com/zhuzhinan/LightPic-releases/releases/latest/download/latest-portable.json` |

备用镜像（客户端在官方不可达时自动改用，无需手工设置）：

| 顺序 | 前缀 |
|---|---|
| ② | `https://ghproxy.net/` + 上面完整地址 |
| ③ | `https://gh-proxy.com/` + 上面完整地址 |

- 国内网络常见「只丢 github.com 的包、不回 RST」，客户端启动时会做 3 秒 TCP 探测：探不通就直接从 ② 开始，避免白等超时；探得通就按 ①→②→③ 试。
- 检查清单用 15 秒短超时（1 KB 文件，取不回就换下一个地址）；下载安装包另用 30 分钟长超时（33 MB 走镜像需 3~13 分钟，取决于镜像带宽）。
- `releases/latest` 始终指向最新发布的正式 Release（按发布时间排序），客户端配置一次后无需随版本修改；发布时补丁号必须递增，且不能勾 draft / prerelease。

## 每个 Release 包含的资产

| 文件 | 说明 |
|---|---|
| `latest-installer.json` | 安装版更新清单（版本号、说明、下载地址、签名） |
| `LightPic_<ver>_x64-setup.exe` | 安装版安装器（约 10 MB，新客户直接下载；同时就是安装版的更新包） |
| `LightPic_<ver>_x64-setup.exe.sig` | 上述安装器 / 更新包的 minisign 签名 |
| `latest-portable.json` | 便携版更新清单 |
| `LightPic.exe` | 便携版单文件程序（约 33 MB，同时就是便携版的更新包） |
| `LightPic.exe.sig` | 便携版更新包的 minisign 签名 |

> Tauri 2.13 起，NSIS 通道的更新产物就是安装器本体加 `.exe.sig`，不再生成 `.nsis.zip`。

## 版本一览

| 版本 | 便携版 | 安装版 | 说明 |
|---|---|---|---|
| v2.3.6 | 34,652,160 B（33.05 MB） | 10,430,227 B（9.95 MB） | 补齐 Windows 版本资源：属性页现在有完整的文件说明 / 公司 / 版权 / 原始文件名；功能与体积不变 |
| v2.3.5 | 34,652,160 B（33.05 MB） | 10,424,277 B（9.94 MB） | 页脚版本号改为单节点 `v2.3.5`，与 tag / 文件名 / 清单口径统一；功能与体积不变 |
| v2.3.4 | 34,652,160 B（33.05 MB） | 10,431,121 B（9.95 MB） | 体积优化：libaom 补齐 `/Gw` `/GL` 与 LTCG 链接，功能 / 界面 / 压缩性能不变 |
| v2.3.3 | 39,288,320 B（37.47 MB） | 10,500,813 B（10.01 MB） | 更新地址官方优先、镜像兜底；旧版设置自动迁移 |

## 安全模型

- 更新包内容由客户端内置的 minisign 公钥（Ed25519）校验，未通过验签的字节不会被安装。
- 第三方镜像只影响下载速度，**无法投毒**：即使镜像返回伪造文件，客户端也会在验签阶段拒绝。
- 私钥只存在于作者本机，从不进入任何仓库、Release 或安装包。

## 发布方式

由本地 `scripts/release.ps1` 通过 GitHub CLI 自动上传，无需在本仓库手工操作。流程：同步版本号（唯一来源 `tauri.conf.json`）→ 构建安装版 / 便携版 → 签名 → 生成两份清单 → 创建 Release 并标记 latest → 输出 SHA256SUMS。

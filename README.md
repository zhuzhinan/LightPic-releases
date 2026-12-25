# LightPic 发布资产仓库

本仓库是 **LightPic** 的官方在线更新源，**只存放更新清单与安装包，不包含任何源码**（源码在私有仓库维护）。

当前最新版本：**v2.3.7**

---

## 一、软件简介

LightPic 是一款**离线、隐私友好**的 Windows 图片批量压缩与格式转换工具。所有压缩与转码都在本机完成，图片不会上传到任何服务器；程序把多种原生编码内核封装成图形界面，用于批量压缩、转换格式、按目标大小输出图片。

- **完全本地处理**：只有「检查更新」会访问网络，且仅下载安装包，不上传任何图片或使用数据。
- **单文件原生程序**：Rust + Tauri 2 直接编译为原生 Windows 可执行文件，**只有一个 exe**，不附带任何 DLL，运行时也不释放临时文件。
- **双形态**：同一套源码编译出「安装版」（约 10 MB）与「便携版」（约 33 MB 单文件），各自带独立的在线更新通道。
- **在线更新**：启动后静默检查、侧栏可手动检查、下载进度实时显示；更新包用内置公钥验签，镜像只可能让下载失败，无法投毒。

### 1.1 功能特性

| 功能 | 说明 |
|---|---|
| 批量压缩 | 一次拖入多张图片或整个文件夹 |
| 目标大小 | 可指定目标文件大小（MB），自动调整压缩参数逼近该值 |
| 输出格式 | 自动 / JPG / JPG 极速 / PNG（保透明）/ WebP / AVIF / HEIC / JPEG XL |
| 元数据控制 | 可选保留或剥离 EXIF / ICC 信息 |
| 自动降采样 | 压缩时按比例重采样（Lanczos3 高质量），界面不提供单独缩放操作 |
| 动图支持 | APNG / GIF / WebP / 动态 AVIF 的帧与时长保留 |
| 原图已达标 | 原图已小于目标大小时，按原字节输出到已压缩目录 |
| 同名避让 | 输出重名时自动追加 `_2` / `_3`，不覆盖已有文件 |
| 设置记忆 | 本地记住输出目录与上次设置；升级新版后自动继承旧版设置 |
| 单实例运行 | 重复启动时唤醒并置前已有窗口，不会开出第二个进程 |
| 在线更新 | 静默检查 + 手动检查 + 下载进度 + 验签 + 自动重启 |

### 1.2 支持的格式

**可直接读取**：`.jpg` `.jpeg` `.jfif` `.png` `.apng` `.webp` `.avif` `.avifs` `.heic` `.heif` `.jxl` `.gif` `.bmp` `.dib` `.ico` `.tif` `.tiff` `.tga` `.qoi` `.pnm` `.pbm` `.pgm` `.ppm`

**可输出**：

| 输出项 | 编码内核与特点 |
|---|---|
| 自动（推荐） | 由程序根据源图与参数选择最合适的格式 |
| JPG | Jpegli 编码，基线输出，2-pass 优化霍夫曼（质量优先） |
| JPG 极速 | libjpeg-turbo 3.2.1 极速基线编码，适合大批量快速出图 |
| PNG | 无损优先；超出目标大小时改用 256 色调色板量化（保透明），再经 OxiPNG 无损优化 |
| WebP | libwebp，支持静态与动态 |
| AVIF | libavif：静态用 SVT-AV1，动态用 libaom，保留 ICC / EXIF |
| HEIC | libheif + x265 编码，保留 ICC / EXIF |
| JPEG XL | libjxl 静态有损编码，保留 ICC / EXIF（生态兼容性有限） |

**不支持**：相机 RAW（CR2 / NEF / ARW / DNG 等）、SVG 矢量图、PDF、PSD / EPS——程序未内置对应解码器，添加时会被自动忽略。

### 1.3 编码内核

| 环节 | 使用的库 |
|---|---|
| JPEG | Jpegli 0.3.0（质量优先）+ libjpeg-turbo 3.2.1（极速通道，SIMD） |
| PNG | imagequant 4.4.1 调色板量化 + OxiPNG 10.2.1 无损再优化（并行 + zopfli） |
| WebP | libwebp（webpx 0.4.1，静态 + 动态） |
| AVIF | libavif 1.4：SVT-AV1 4.3.1（静态）+ libaom 3.15.3（动态） |
| HEIC | libheif 1.23.7 + x265 4.4 编码；heifer 1.9 纯 Rust 解码 |
| JPEG XL | libjxl 0.13.0 编码 + jxl-oxide 0.12.6 纯 Rust 解码 |
| 缩放 | fast_image_resize 6（Lanczos3） |
| 元数据 | img-parts（EXIF / ICC 读写） |
| 更新验签 | minisign（Ed25519，公钥编译进 EXE） |

上述内核均以静态库形式链接进单一可执行文件，用户机器无需另装任何运行库。

---

## 二、客户端读取的固定地址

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

## 三、每个 Release 包含的资产

| 文件 | 说明 |
|---|---|
| `latest-installer.json` | 安装版更新清单（版本号、说明、下载地址、签名） |
| `LightPic_<ver>_x64-setup.exe` | 安装版安装器（约 10 MB，新客户直接下载；同时就是安装版的更新包） |
| `LightPic_<ver>_x64-setup.exe.sig` | 上述安装器 / 更新包的 minisign 签名 |
| `latest-portable.json` | 便携版更新清单 |
| `LightPic.exe` | 便携版单文件程序（约 33 MB，同时就是便携版的更新包） |
| `LightPic.exe.sig` | 便携版更新包的 minisign 签名 |

> Tauri 2.13 起，NSIS 通道的更新产物就是安装器本体加 `.exe.sig`，不再生成 `.nsis.zip`。

## 四、当前版本

| 版本 | 便携版 | 安装版 | 说明 |
|---|---|---|---|
| v2.3.7 | 34,652,160 B（33.05 MB） | 10,420,931 B（9.94 MB） | 前端版本号改为构建期常量（不再硬编码）；发布流程增加私有库归档；功能与体积基本不变 |

历史版本不在本文件累积，每个版本的变更说明与资产见 **Releases** 页面。

## 五、安全模型

- 更新包内容由客户端内置的 minisign 公钥（Ed25519）校验，未通过验签的字节不会被安装。
- 第三方镜像只影响下载速度，**无法投毒**：即使镜像返回伪造文件，客户端也会在验签阶段拒绝。
- 私钥只存在于作者本机，从不进入任何仓库、Release 或安装包。

## 六、发布方式

由作者本地脚本通过 GitHub CLI 自动上传，无需在本仓库手工操作：同步版本号 → 构建安装版 / 便携版 → 签名 → 生成两份清单 → 创建 Release 并标记 latest → 输出 SHA256SUMS。

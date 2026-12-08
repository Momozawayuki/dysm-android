# dysm-android

大意失码 · 三角洲改枪码工具箱 —— 安卓端 apk 与在线更新清单发布仓库。

## 这个仓库放什么

| 文件 | 说明 |
|---|---|
| `DYSM-android_v<版本>.apk` | 安卓安装包。文件名里的版本号 = `AndroidManifest.xml` 的 versionName，且必须是 ASCII 名 |
| `android.json` | App 内检查更新清单，启动时读它判断有没有新版 |

本仓库只放安卓安装包与更新清单，不放源码（源码在主程序工程里）。PC 安装包在同账号的 `DYSM-installer` 仓库。

## 下载

- 最新 apk：见右侧 **Releases**，附件名 `DYSM-android_v<版本>.apk`；也可在根目录直接点同名文件
- 更新清单：`https://raw.githubusercontent.com/Momozawayuki/dysm-android/main/android.json`

## 应用内更新怎么走

1. App 打开后会检查一次，有新版就在首页提示，可直接点着下载
2. 检查顺序：**GitHub raw 的 android.json → Gitee 同仓库名（兜底）→ GitHub Releases**
3. `android.json` 字段：`version` / `versionCode` / `url` / `sha256` / `size` / `notes`
4. 版本比较按三段数值 + `versionCode`，不做字符串比较（`v0.2.19` 高于 `v0.2.5`）
5. 下载完成会算 sha256 校验，和清单里不一致直接丢弃，不会装坏

## 安装与升级

- 直接安装 apk，覆盖安装：**用户数据保留**（本地改枪码、验证台配置、收藏与设置）
- 签名固定，所有版本同一套 keystore；签名变了只能先卸载再装
- 需要允许「安装未知来源应用」

## 说明

- apk 的真实版本只能用 `aapt2 dump badging` 读，**别看文件名或体积**——好几版都是 172,896 B，光看大小分不出来
- 只有「检查更新 / 下载新版」这一步走网络，连不上时按无新版处理，不影响正常使用

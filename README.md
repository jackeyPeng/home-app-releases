# home-app-releases · 家庭管家 App 发布仓

**家庭管家 App（home-app）** 的官方 APK 发布仓库：只放安装包与版本信息，**不含源码**（源码在私有仓库，另行维护）。

## 📲 下载安装

1. 打开 **[Releases 页面](https://gitee.com/gitdogcat_admin/home-app-releases/releases)**，进入最新版本
2. 下载附件 `home-app-vX.Y.Z.apk`
3. 手机打开下载的文件 → 提示「允许安装未知来源应用」→ 允许 → 安装

附件直链格式（外网可用，无需登录）：

```
https://gitee.com/gitdogcat_admin/home-app-releases/releases/download/vX.Y.Z/home-app-vX.Y.Z.apk
```

**升级**：下载新版直接覆盖安装，应用数据保留。
⚠️ 例外：装过 v0.1.0-a1core（早期 debug 签名内测包）的手机，需先卸载再安装一次，之后即可正常覆盖升级。

家庭局域网内也可直接从 `http://192.168.213.85:18081/` 下载（内网速度更快，内容相同）。

## ✅ 完整性校验

每个 Release 附带 `version.json`（含 `version` / `build` / `sha256` / `size` / `notes`）。下载后核对：

```bash
sha256sum home-app-vX.Y.Z.apk   # 应与 version.json 的 sha256 一致
```

## 📦 版本历史

| 版本 | 日期 | 说明 |
|---|---|---|
| v0.1.1 (build 2) | 2026-10-26 | 首个正式发布签名版：内置 ntfy 订阅提醒 + 本地闹钟兜底（杀 App / 断网到点仍响）+ 今日待办打勾 |
| v0.1.0-a1core | 2026-10-25 | 内测包（debug 签名，已停发；装过的请卸载换 v0.1.1+） |

## 🔧 维护者说明

发版由源码仓 `scripts/release.sh <version> [notes]` 一条命令自动完成：发布签名构建 → 源码仓打 tag → **本仓创建 Release 并上传 APK + version.json** → 同步局域网分发目录。请勿手工在本仓上传/改动附件，以免与 version.json 校验信息不一致。

APK 签名证书：`CN=home-app, O=home, C=CN`（SHA-256 指纹 `7cdc76e71051edac9e8d5bc97d94aa03249feff4e3a9bec64e617250a2910dd7`），可用于核对安装包来源。

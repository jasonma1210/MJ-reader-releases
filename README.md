# MJ-Reader 安装包发布

MJ-Reader 是本地优先的跨平台 AI 阅读器：书、批注、笔记留在你自己的设备上；AI 拆书、问答、出题、复习都围绕你正在读的这本书。

- **产品介绍 / 下载入口**：https://majian1210.cn/mjreader.html
- **源码仓库**：https://github.com/jasonma1210/MJ-reader （私有，source-available）
- **许可**：PolyForm Shield 1.0.0

---

## 当前发布（v2026.12.15）

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| **Android** | `MJNexus-Reader-2026.12.15-android-arm64.apk` | ✅ 最新版，含 12-15 全部更新（内置教程、一键反馈、阅读进度云同步、翻页数统计、Edge TTS 流畅朗读）。已签名，可直接安装；覆盖安装不丢数据。 |
| **macOS (Apple Silicon)** | `MJNexus-Reader-2026.12.15-macos-arm64.app.zip` | ✅ 最新版，含 12-15 全部更新。解压后把 `.app` 拖进「应用程序」即可。首次打开若提示"无法验证开发者"，右键 → 打开 → 再点打开。 |
| **iOS / iPadOS** | `MJNexus-Reader-2026.11.28-ios-unsigned.ipa` | ⚠️ 11-28 构建，**未签名**。需自行签名或用 AltStore / 书院等工具侧载；不含 12-15 的更新。 |

每个文件的 SHA-256 见 `SHA256SUMS.txt`，下载后请校验。

### 12-15 版更新内容

- App 内六屏使用教程（我的 → 入门 → 使用教程）
- 问题反馈：5 类反馈 + 语音输入 + AI 回答就地纠错
- 账号云同步：阅读进度/时长跨设备同步，重装换机按书指纹自动接回进度
- 阅读数据统计：翻页数写入画像
- Edge TTS 流畅朗读：连接池复用 + 后台预取，消除句间 1-3 秒停顿

---

## 暂未提供的平台

| 平台 | 状态 | 获取方式 |
| --- | --- | --- |
| **Windows** | 暂无预编译包 | CI 额度受限，构建未完成。可从源码自行构建：`npm ci` → `cargo tauri build --bundles nsis` |
| **Linux** | 暂无预编译包 | 同上，`cargo tauri build --bundles deb appimage` |
| **macOS (Intel)** | 暂无预编译包 | 本仓库提供 arm64 版；Intel 用户可源码构建，或用 Rosetta 运行 arm64 版 |

> 这些平台的构建 workflow 已在源码仓库中配置（`release-windows.yml` / `release-linux.yml` / `release-macos.yml`），待 CI 额度恢复后可手动触发生成。

---

## 源码构建（通用）

需要 Node.js、Rust 与 Tauri 2 前置依赖：

```bash
cd frontend && npm ci
cd .. && cargo tauri build --bundles <nsis|deb appimage|dmg>
```

移动端：

```bash
cargo tauri android build --apk --target aarch64 --features android-asr,android-wakelock
```

---

## 反馈

- App 内：「我的 → 反馈」，AI 答错可就地一键纠正
- QQ 群：**1104567780**
- GitHub Issues：欢迎提交

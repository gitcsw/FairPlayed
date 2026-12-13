# FairPlayed 使用指南

> 实用向：从零开始跑到产出解密 IPA，含常见报错排查。
> 前提：只用于你自己拥有许可证的 App，iPhone 登录购买该 App 的 Apple ID。

---

## 目录

1. [环境要求](#1-环境要求)
2. [一次性配置](#2-一次性配置)
3. [准备加密 IPA](#3-准备加密-ipa)
4. [运行解密](#4-运行解密)
5. [查看结果](#5-查看结果)
6. [常见问题排查](#6-常见问题排查)
7. [完整命令速查](#7-完整命令速查)
8. [注意事项](#8-注意事项)

---

## 1. 环境要求

| 项目 | 要求 |
|---|---|
| Mac | macOS + Xcode（**完整安装**，不能只装 Command Line Tools） |
| Apple 账号 | 免费开发者账号即可，需在 Xcode 中登录 |
| iPhone | 开启**开发者模式**，解锁、信任此 Mac、USB 连接 |
| 目标 App | Apple ID 已购买该 App（能从 App Store 正常安装） |
| 可选工具 | `ipatool`（仅自动下载 IPA 时需要，`brew install ipatool`） |

---

## 2. 一次性配置

### 2.1 确认 Xcode 是活动开发者目录

```bash
xcode-select -p
```

必须输出：

```
/Applications/Xcode.app/Contents/Developer
```

如果是 `/Library/Developer/CommandLineTools`，执行：

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

验证：

```bash
xcodebuild -version
xcrun devicectl list devices
```

> 若 `xcodebuild -version` 提示需同意许可，先跑 `sudo xcodebuild -runFirstLaunch`。

### 2.2 在 Xcode 中添加 Apple 账号

菜单栏 **Xcode → Settings → Apple Accounts** → 点 `+` 登录 Apple ID。

### 2.3 在 Xcode 中选择 Team

```bash
open /Users/admin/projs/github/FairPlayed/FairPlayed/FairPlayed.xcodeproj
```

注意路径是**子目录里的 `.xcodeproj`**。

1. 点左侧导航器顶部的蓝色 **FairPlayed** 项目图标
2. 在 **TARGETS** 下选中 **FairPlayed**（不是上面的 PROJECT）
3. 顶部标签栏点 **Signing & Capabilities**
4. 勾选 **Automatically manage signing**
5. **Team** 下拉框选择你的账号（个人账号显示为 `(Personal Team)`）
6. `Cmd + S` 保存，**关闭 Xcode**

> Team ID 会被脚本读取并存到本地 `.fairplayed.env`（Git 忽略），然后从 `project.pbxproj` 清除。**必须关闭 Xcode**，否则它可能把 Team ID 写回工程。

### 2.4 开启 iPhone 开发者模式

 iPhone：**设置 → 隐私与安全性 → 最底部「开发者模式」→ 开启 → 重启手机**。

重启后解锁，若弹出「信任此电脑」请点信任。

---

## 3. 准备加密 IPA

### 方式 A：用 ipatool 自动下载

首次需登录：

```bash
ipatool auth login --email "your-email@example.com"
```

搜索 bundle ID：

```bash
ipatool search "..."
```

下载：

```bash
export TARGET_APP_BUNDLE_ID="目标app的bundle-id"
./fpdecrypt.sh --download "$TARGET_APP_BUNDLE_ID"
```

> 下载的文件固定保存在 `FairPlayed/out/encrypted.ipa`。若下载成功但后续步骤失败，IPA 会保留，下次可直接用它续跑（见方式 B），不必重新下载。

### 方式 B：使用已有 IPA

```bash
./fpdecrypt.sh path/to/encrypted.ipa
```

这种方式**不需要 ipatool**。

---

## 4. 运行解密

进入项目目录：

```bash
cd /Users/admin/projs/github/FairPlayed
```

运行（**必须换成你自己的 bundle ID**）：

```bash
./fpdecrypt.sh FairPlayed/out/encrypted.ipa --fairplayed-bundle-id "com.example.fairplayed"
```

把 `com.example.fairplayed` 换成你团队下唯一的字符串（反向域名格式，如 `com.yourname.fairplayed`）。

> **重要**：默认的 `com.m0u.fairplayed` 是项目原作者的 ID，已注册到他的团队，你的账号无法注册，构建会失败。每次运行都要带上你自己的 `--fairplayed-bundle-id`（或用环境变量 `FAIRPLAYED_BUNDLE_ID` 固定）。

脚本会自动完成：

1. 检测物理 iPhone（也可 `--device <udid>` 显式指定）
2. 嵌入 IPA 到 `FairPlayed/payload/`
3. `xcodebuild` 构建签名并自动注册 bundle ID（首次较慢）
4. 安装 FairPlayed 到手机
5. **暂停等待你信任开发者证书**
6. 启动 App 执行解密
7. 拉取 IPA 并验证

### 4.1 信任开发者证书（首次）

脚本安装完会暂停并提示。此时在 iPhone 上：

**设置 → 通用 → VPN 与设备管理 → 开发者 App** → 选择你的账号 → 点「信任/验证」。

回到终端按 **Enter** 继续。

> 后续运行可用 `--skip-trust-prompt` 跳过此暂停（前提是已信任过）。

---

## 5. 查看结果

输出目录：

```
FairPlayed/out/
```

| 文件 | 说明 |
|---|---|
| `<App名>-decrypted.ipa` | 全部解密成功的产物 |
| `<App名>-PARTIAL.ipa` | 部分二进制解密失败（保留原加密内容） |
| `encrypted.ipa` | 下载的原始加密 IPA |
| `export-<App名>.txt` | 设备端完整解密日志 |
| `build.log` | Xcode 构建日志 |

手动验证产物：

```bash
./verify_ipa.sh FairPlayed/out/<App名>-decrypted.ipa
```

成功输出示例：

```
cryptid=0  <name>.app/<binary>
cryptid=0  <name>.app/Frameworks/<framework>.framework/<binary>
summary: 45 with cryptid 0, 0 still encrypted, 0 without LC_ENCRYPTION_INFO_64
```

若出现 `ENCRYPTED` 或退出码 1，说明仍有 arm64 slice 未解密。

> 若某次失败想看细节，优先查 `export-<App名>.txt`（解密阶段）和 `build.log`（构建阶段）。

---

## 6. 常见问题排查

### 6.1 `unable to find utility "devicectl"`

**原因**：`xcode-select` 指向 Command Line Tools 而非完整 Xcode。

**解决**：

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
xcode-select -p   # 确认输出 Xcode.app 路径
```

### 6.2 `error: no physical iPhone found`

**原因**：通常是 `devicectl` 不可用（错误被脚本吞掉），或手机未连接/未解锁。

**排查**：

```bash
xcrun devicectl list devices
```

- 若报 `unable to find utility "devicectl"` → 见 6.1
- 若列不出设备 → 检查 USB、解锁、信任此电脑
- 若能列出 → 显式指定 UDID：

```bash
./fpdecrypt.sh FairPlayed/out/encrypted.ipa --fairplayed-bundle-id "com.example.fairplayed" --device "0000..."
```

### 6.3 `Timed out waiting for all destinations` / `Developer Mode disabled`

**完整报错**：

```
error:Developer Mode disabled
To use iPhone... for development, enable Developer Mode in Settings → Privacy & Security.
```

**原因**：iPhone 未开启开发者模式。

**解决**：设置 → 隐私与安全性 → 开发者模式 → 开启 → **重启手机**。

### 6.4 `Failed Registering Bundle Identifier ... not available` / `No profiles ... were found`

**原因**：默认 bundle ID `com.m0u.fairplayed` 属于原作者，你的团队无法注册。

**解决**：每次运行加 `--fairplayed-bundle-id "你自己的唯一ID"`。

```bash
./fpdecrypt.sh FairPlayed/out/encrypted.ipa --fairplayed-bundle-id "com.example.fairplayed"
```

### 6.5 `No Account for Team` 或证书相关构建失败

**原因**：Xcode 未登录该 Team 的 Apple 账号。

**解决**：Xcode → Settings → Apple Accounts，添加或重新登录账号，不要删除 `.fairplayed.env`（除非 Team ID 本身错了）。

### 6.6 解密报 `EPERM` / `-42004` / `-42110`

**原因**：iPhone 登录的 Apple ID 未拥有该 App 许可证。

**验证**：该 App 能从 App Store 正常安装并打开。

### 6.7 输出 `-PARTIAL.ipa`

部分 Mach-O 解密失败。查看 `export-<App名>.txt` 中 `[FAILED]` 条目。可用 `verify_ipa.sh` 确认哪些仍是 `cryptid=1`。

---

## 7. 完整命令速查

```bash
# 0. 确认环境
xcode-select -p                       # 必须是 Xcode.app 路径
xcodebuild -version
xcrun devicectl list devices          # 能看到 iPhone

# 1. 首次：Xcode 里登录账号、选 Team、关 Xcode；iPhone 开开发者模式并重启

# 2a. 下载并解密（需 ipatool）
ipatool auth login --email "your-email@example.com"
./fpdecrypt.sh --download "目标 bundle-id" --fairplayed-bundle-id "com.example.fairplayed"

# 2b. 或用已有 IPA（推荐续跑场景）
./fpdecrypt.sh FairPlayed/out/encrypted.ipa --fairplayed-bundle-id "com.example.fairplayed"

# 3. 验证产物
./verify_ipa.sh FairPlayed/out/Shadowrocket-decrypted.ipa
```

### 可选参数

| 参数 | 用途 |
|---|---|
| `--device <udid>` | 多设备时显式指定物理机 UDID |
| `--skip-trust-prompt` | 已信任证书时跳过暂停 |
| `--team-id <id>` | CI 场景覆盖本地 Team（一般不用） |
| `--platform <name>` | ipatool 下载平台（iphone/ipad） |

对应环境变量：`DEVICE`、`FAIRPLAYED_BUNDLE_ID`、`TEAM_ID`、`PLATFORM`、`SKIP_TRUST_PROMPT=1`。

---

## 8. 注意事项

1. **一次构建只处理一个目标 App**，下一个 App 需重新运行脚本。
2. **每次都要带 `--fairplayed-bundle-id`**（自己的唯一 ID），否则构建失败。
3. FairPlayed 的 bundle ID **不是**目标 App 的 bundle ID，不要混用。
4. 仅 arm64 slice，watchOS 内容跳过。
5. 项目在 iOS 27.0.1 验证过，其他版本未测试。
6. 下载的 IPA、Team 配置、构建产物都在 Git 忽略列表中，不会提交。
7. 若脚本中途失败，已下载的 `encrypted.ipa` 和 `.fairplayed.env` 会保留，可直接用方式 B 续跑。

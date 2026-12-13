# FairPlayed 项目技术分析报告

> 分析对象：`https://github.com/gitcsw/FairPlayed`
> 分析日期：2026-12-13
> 项目性质：iOS FairPlay 解密研究工具（研究/互操作性用途）
> 披露状态：已在发布前向 Apple 报告，Apple 回复「this is not a security issue」

---

## 目录

1. [项目概述](#1-项目概述)
2. [核心原理](#2-核心原理)
3. [代码结构分析](#3-代码结构分析)
4. [端到端工作流程](#4-端到端工作流程)
5. [解密验证逻辑](#5-解密验证逻辑)
6. [脚本层分析](#6-脚本层分析)
7. [Xcode 工程与签名配置](#7-xcode-工程与签名配置)
8. [限制与安全边界](#8-限制与安全边界)
9. [技术评价](#9-技术评价)
10. [总结](#10-总结)

---

## 1. 项目概述

FairPlayed 是一套**在未越狱、未安装 TrollStore 的普通 iPhone 上解密 App Store 应用（FairPlay 加密）**的研究工具。它只依赖一个用开发者证书签名的辅助 App（`FairPlayed`）并开启「开发者模式」，就能把加密 IPA 中的主可执行文件、Framework、App Extension 全部解密，导出为一个 `cryptid=0` 的 IPA。

### 1.1 一句话概括原理

利用内核系统调用 `mremap_encrypted`（ syscall 号 489）**不检查调用者权限**，配合 `cryptid=2`（Core ML 模型加密模式）**绕过 `PROT_EXEC` 要求**，让内核中的 FairPlay 机制为任意进程解密映射内存；再通过「许可证随 `SC_Info/<name>.sinf` 路径走」的特性，把目标 App 作为资源内嵌进自身 Bundle 完成解密。

### 1.2 仓库文件清单

| 文件 | 角色 |
|---|---|
| `README.md` | 原理说明、使用文档、披露声明 |
| `fpdecrypt.sh` | 端到端流水线（下载→嵌入→构建→安装→解密→拉取→验证） |
| `embed_ipa.sh` | 把 IPA 暂存到 `FairPlayed/payload/` 供构建嵌入 |
| `verify_ipa.sh` | 校验 IPA 内所有 Mach-O 的 `cryptid` |
| `FairPlayed/FairPlayed.xcodeproj/project.pbxproj` | Xcode 工程配置（含 Embed Payload 构建阶段） |
| `FairPlayed/FairPlayed/main.m` | iOS App：UI + 自动化驱动 + 导出逻辑 |
| `FairPlayed/FairPlayed/fpcore.c` / `.h` | Mach-O 解析、`mremap_encrypted` 实验、解密写回 |
| `FairPlayed/FairPlayed/zipio.c` / `.h` | 自实现 ZIP 解包/打包（deflate + ZIP64） |
| `FairPlayed/FairPlayed/Info.plist` | App 配置（文件共享、IPA 文档类型、Scene） |
| `.gitignore` | 忽略本地 Team 配置、构建产物、IPA |

Git 历史很短，仅两次提交：`Initial public release` 与 `Improve setup automation and protect local signing data`，说明这是一个新近公开的研究项目。

---

## 2. 核心原理

README 与源码共同揭示了四个关键突破口，这是整个项目成立的理论基础。

### 2.1 突破口一：`mremap_encrypted` 无权限检查

iOS/macOS XNU 内核提供了一个系统调用 `mremap_encrypted`，用于让内核把一段已映射内存交给 FairPlay 解密。任何进程都可以调用它：

- 系统调用链：`mremap_encrypted` → `text_crypter_create` → `FairPlayIOKit` → `fairplayd`。
- 普通 App（即便是沙盒内的侧载 App）也能触发，内核不做调用者特权校验。

项目通过**内联汇编直接发 `svc #0x80`** 调用，而不是依赖 libSystem 的符号封装（`fpcore.c:25-44`）：

```c
register uint64_t x16 __asm__("x16") = 489; // SYS_mremap_encrypted
__asm__ volatile("svc #0x80\n\tcset %[f], cs\n" ...);
```

`do_mremap_encrypted`（`fpcore.c:46-52`）先尝试 `dlsym(RTLD_DEFAULT, "mremap_encrypted")`，若系统未导出该符号，则回退到原始系统调用保证可用。

### 2.2 突破口二：`cryptid=2` 绕过 `PROT_EXEC`

这是整个研究最精妙的一点。`cryptid` 参数**并不传递给 FairPlay 本身**，它只在内核 `vm_map_apple_protected` 中选择代码路径：

| 模式 | 映射方式 | cryptid | 说明 |
|---|---|---|---|
| `FP_MODE_R_CID2` | `PROT_READ` | 2 | `CRYPTID_MODEL_ENCRYPTION`（Core ML 模型加密），VM 层**跳过可执行映射要求** |
| `FP_MODE_RX_CID1` | `PROT_READ\|PROT_EXEC` | 1 | dyld 加载加密 App 的标准做法，但会触发 AMFI 库验证 |
| `FP_MODE_R_CID1` | `PROT_READ` | 1 | 对照组：VM 层应拒绝（`cryptid=1` 要求可执行） |

关键在于：如果使用 `cryptid=1`，则映射必须可执行（`PROT_EXEC`），而 AMFI（Apple Mobile File Integrity）的库验证会介入，阻止未正确签名的内存被执行。`cryptid=2` 是为 Core ML 模型设计的，它**不要求映射可执行**，因此只需 `mmap(PROT_READ)` 即可，AMFI 完全不参与。

这就是本项目区别于传统「dumpdecrypted」类工具的核心：无需越狱、无需绕开 AMFI，只用普通只读映射就能拿到解密后的字节。

### 2.3 突破口三：`fairplayd` 按路径查找许可证

`fairplayd` 守护进程根据二进制**相邻路径** `<dir>/SC_Info/<name>.sinf` 查找 FairPlay 许可证。许可证**不绑定到调用进程，也不绑定到二进制所在的 Bundle**。这意味着：只要 `.sinf` 与二进制按正确路径摆放，任何进程请求解密都能拿到正确的许可证。

`main.m` 中的路径变体实验（`pathVariantExperiment`、`embeddedExperiment`）正是为了验证这一点：单独二进制（无 `SC_Info`）、符号链接 `SC_Info`、只有 `.sinf` 的目录……各种组合都被测试，结论是只要 `fairplayd` 能通过路径读到 `.sinf` 即可解密。

### 2.4 突破口四：`fairplayd` 能读已安装 Bundle，不能读数据容器

System Policy 阻止 `fairplayd` 读取 App 的数据容器（Documents/Caches 等），符号链接也无效。因此**不能把 IPA 下载到 App 容器后再解密**。

解决办法：在**构建期**就把目标 App 作为资源内嵌进 `FairPlayed.app/EmbeddedPayload/`（`embed_ipa.sh` + Xcode 的 Embed Payload 构建阶段）。安装后，目标二进制位于「已安装的 Bundle」内，`fairplayd` 有权限读取它和它的 `SC_Info`。解密产物再写到数据容器（该容器是 FairPlayed 自己的，可写），最后打包导出。

### 2.5 判定「解密成功」的五个条件

每个 slice 必须同时满足（`fpcore.c:274-279`、`README.md:26-31`）：

1. `mremap_encrypted` 返回 0；
2. 每一页都能通过 `vm_read_overwrite` 无故障读出；
3. 读回的字节与磁盘原始字节不同（`changed`）；
4. 香农熵从约 8.0 bits/byte 降到 7.5 以下（加密数据接近随机，解密后是代码）；
5. 出现了新的 ARM64 `ret` / `retab` / `pacibsp` 指令字（代码特征）。

这套多重校验避免了把「本来就是明文」或「解密失败」误判为成功。

---

## 3. 代码结构分析

### 3.1 `fpcore.c` / `fpcore.h` —— 解密核心

这是项目的技术心脏，职责包括：

**（a）Mach-O 解析**（`fp_parse`、`parse_thin`，`fpcore.c:127-191`）
- 支持瘦二进制（`MH_MAGIC_64`）与 FAT（胖二进制，`FAT_CIGAM`/`FAT_CIGAM_64`）。
- FAT 中跳过 32 位 slice（`!(ct & CPU_ARCH_ABI64)`），因为设备只关心 arm64。
- 从 load commands 中提取 `LC_ENCRYPTION_INFO(_64)` 的 `cryptoff/cryptsize/cryptid`，以及 `LC_CODE_SIGNATURE` 的偏移与大小。
- 限制 `sizeofcmds <= 16MB` 防止畸形文件。

**（b）单次解密尝试**（`fp_attempt`，`fpcore.c:195-259`）
- 检查 slice 偏移与 `cryptoff` 是否页对齐。
- 可选通过 `fcntl(F_ADDFILESIGS_RETURN)` 把代码签名 blob 附加到 fd（对应 `addsigs` 参数，模拟已签名状态）。
- `mmap` 映射范围 `cryptoff + cryptsize`（按页向上取整）。
- 用 `pread` 读取原始字节作为对照。
- 调用 `mremap_encrypted(base + cryptoff, cryptsize, cid, cputype, cpusubtype)`。
- **关键设计**：读回解密数据使用 `vm_read_overwrite`（`fpcore.c:237`），而不是直接解引用指针。这样页错误（解密失败）会以 `kern_return_t` 返回，而不是让进程 `SIGBUS` 崩溃；失败页补零并记录首个失败偏移。

**（c）辅助度量**
- `entropy()`：计算字节熵（256 桶直方图 + `-Σ q·log2(q)`）。
- `code_words()`：统计 4 字节对齐的 `ret`(0xd65f03c0)、`pacibsp`(0xd503237f)、`retab`(0xd65f0fff) 出现次数，作为「这是代码」的启发式证据。

**（d）导出解密**（`fp_decrypt_file`，`fpcore.c:321-355`）
- 若输入输出不同则先整文件复制。
- 对每个加密 slice，按固定顺序尝试四种组合：`{R_CID2,0}`、`{R_CID2,1}`、`{RX_CID1,0}`、`{RX_CID1,1}`，一旦成功即停止。
- 成功后把解密字节写回 `slice_off + cryptoff`，并把 `LC_ENCRYPTION_INFO` 的 `cryptid` 字段就地写 0（`fpcore.c:346-349`），使系统认为该文件已不加密。

**（e）探测模式**（`fp_probe_file`）仅运行实验、不写文件，用于研究日志中的多种模式对比。

### 3.2 `main.m` —— iOS 应用层

**（a）运行环境与日志**
- `FPLog` 同时写 stdout、`Documents/fairplayed.log`、UI  TextView（通过 `gUILog` block）。
- `logEnvironment` 记录版本、设备、iOS 版本、Bundle 路径、容器路径等。

**（b）已安装 App 枚举**（`installedApps`，`main.m:80-125`）
- 使用私有 SPI `LSApplicationWorkspace` / `LSApplicationProxy` / `LSApplicationRecord`（通过 `NSClassFromString` + `performSelector` 动态调用，规避编译期私有 API 依赖）。
- 注意到 iOS 27 上无 entitlements 的 App 被拒绝枚举，因此支持从环境变量 `FPD_TARGETS`（bundle ID）和 `FPD_PATHS`（.app 路径）显式指定目标。

**（c）核心导出流程**（`embeddedExport`，`main.m:411-446`）——这是 `FPD_AUTORUN=export` 实际执行的函数：
1. 遍历 `EmbeddedPayload/` 下每个完整 App 副本。
2. `copyTree` 把整个 Bundle 复制到工作目录，**跳过 `SC_Info`**（沙盒不可读，且解密后的 IPA 也不需要它）。
3. `machOsUnder` 枚举所有 >4KB 的 Mach-O 文件。
4. 对每个文件调用 `fp_decrypt_file`，从 Bundle 原位（fairplayd 可读）解密，写入容器副本。
5. `zip_create_from_dir` 打包为 `Documents/Decrypted/<name>-decrypted.ipa`；若有失败则命名为 `-PARTIAL.ipa`。

**（d）自动化驱动**（`runEnvironment`，`main.m:458-473`）根据环境变量 `FPD_AUTORUN` 分派：

| 值 | 行为 |
|---|---|
| `export` | 执行 `embeddedExport`（生产路径） |
| `embedded` / `all` | 运行内嵌 payload 路径变体实验 |
| `installed` / `all` | 探测已安装 App 并尝试导出 |
| `ipa` / `all` | 处理 Documents 目录中的 IPA |

`FPD_EXIT` 使实验完成后自动退出（`exit(0)`），便于脚本通过 `devicectl launch --console` 捕获日志并自动结束。

**（e）UI 层**（`FPViewController`）：提供「Pick IPA / Docs IPAs / Export / Share」四个按钮，底层复用同一套 `FPRunner` 逻辑；`AppDelegate` 初始化日志文件句柄。

### 3.3 `zipio.c` —— 自实现 ZIP 引擎

为避免在沙盒 App 中依赖外部工具，项目自带 ZIP 读写：

- **解包**（`zip_extract_all`）：手动定位 EOCD / ZIP64 EOCD，解析中央目录，支持 deflate（`-MAX_WBITS` raw 流）与 store，校验 CRC32 与尺寸。**安全设计**：`name_is_safe` 拒绝绝对路径与 `..`，`link_target_is_safe` 拒绝绝对/含 `..` 的符号链接目标，打开文件时用 `O_NOFOLLOW`，跳过 `__MACOSX/`。
- **打包**（`zip_create_from_dir`）：用 `fts` 遍历目录，deflate 压缩（级别 6），支持 ZIP64（条目偏移/数量/目录大小超 4GB 时插入 ZIP64 额外字段与 EOCD64），保留 Unix 权限位与符号链接。

### 3.4 `Info.plist` 与工程配置

- `UIFileSharingEnabled=true`：允许通过 Finder 访问 App 的 Documents（导出 IPA）。
- `CFBundleDocumentTypes` 注册 `.ipa` / `.zip`：可通过「共享」导入 IPA。
- Xcode 工程中的 **Embed Payload 构建阶段**（`project.pbxproj:113-127`）把 `FairPlayed/payload/` 复制到 `EmbeddedPayload` 资源目录，这是构建期嵌入目标 App 的关键。
- `ENABLE_USER_SCRIPT_SANDBOXING = NO`：允许脚本阶段访问工程目录外的文件。
- `OTHER_LDFLAGS = "-lz"`：链接 zlib。

---

## 4. 端到端工作流程

`fpdecrypt.sh` 串起完整管线，可概括为如下流程：

```
                         ┌─────────────────────────── 构建期（Mac） ───────────────────────────┐
加密 IPA ──embed_ipa.sh──▶ FairPlayed/payload/<App>/（去掉 .app 后缀、删 Watch、复制 SINF）
                                        │
                                        ▼  xcodebuild（Embed Payload → EmbeddedPayload）
                              FairPlayed.app（已签名，内嵌目标 App）
                                        │
                                        ▼  devicectl install
                         ┌────────────── 设备期（iPhone） ──────────────┐
                         │ 手动信任开发者证书                            │
                         │ devicectl launch FPD_AUTORUN=export FPD_EXIT=1│
                         │   └─ embeddedExport:                         │
                         │      对每个 Mach-O: mremap_encrypted(cryptid=2)│
                         │      → vm_read_overwrite → 校验 → 写回 cryptid=0│
                         │      → zip → Documents/Decrypted/<App>-decrypted.ipa │
                         └───────────────────────────────────────────────┘
                                        │
                                        ▼  devicectl copy from
                         FairPlayed/out/<App>-decrypted.ipa
                                        │
                                        ▼  verify_ipa.sh
                              所有 arm64 slice cryptid=0 → 成功
```

### 4.1 `fpdecrypt.sh` 关键步骤

1. **参数与配置**：支持 IPA 路径或 `--download <bundle-id>`（调 `ipatool download --purchase`）；可指定 `--device`、`--team-id`、`--fairplayed-bundle-id`、`--platform`、`--skip-trust-prompt`。
2. **Team ID 隐私保护**（`fpdecrypt.sh:99-137`）：从 `project.pbxproj` 读取 `DEVELOPMENT_TEAM`，保存到本地 `.fairplayed.env`（`chmod 600`，已被 `.gitignore` 忽略），随后**从工程文件中删除**该 Team ID，防止私钥标识被提交。后续运行复用本地值。脚本特意提示不要用 `security find-identity`（钥匙串可能残留旧团队证书）。
3. **设备检测**：用 `xcrun devicectl list devices` 正则匹配物理机 UDID（`0000XXXX-XXXXXXXXXXXXXXXX`），恰好一台时自动选择；识别并拒绝模拟器 UUID。
4. **构建安装**：`xcodebuild` 以 `-allowProvisioningUpdates` 自动签名，日志写入 `out/build.log`；失败时打印关键诊断。
5. **证书信任**：安装后暂停，要求用户在「设置 → 通用 → VPN 与设备管理 → 开发者 App」信任证书（可用 `--skip-trust-prompt` 跳过）。
6. **启动解密**：`devicectl launch --console --environment-variables '{"FPD_AUTORUN":"export","FPD_EXIT":"1"}'`，日志写入 `out/export-<App>.txt`。
7. **拉取验证**：先尝试 `-decrypted.ipa`，再尝试 `-PARTIAL.ipa`，拉取后调用 `verify_ipa.sh`。

### 4.2 `embed_ipa.sh` 关键细节

- 用 `ditto` 复制到 `payload/<name>`，**故意去掉 `.app` 后缀**，使 `codesign` 把它当作普通资源，不改写内部 Mach-O 的签名/加密结构（`embed_ipa.sh:16`）。
- 删除 `Watch/`（watchOS 二进制无法在 iPhone 上解密）。
- 读取 `SC_Info/Manifest.plist`，把主 `.sinf` 复制到所有 `SinfReplicationPaths`（ frameworks / extensions 的嵌套 `SC_Info`）——正常由 `installd` 在安装时完成，内嵌 payload 需手动模拟（`embed_ipa.sh:19-35`）。
- 统计并报告 Mach-O 总数与 `cryptid 1` 数量。

---

## 5. 解密验证逻辑

`verify_ipa.sh` 是独立的最终验收入口：

```bash
./verify_ipa.sh FairPlayed/out/<name>-decrypted.ipa
```

它解压 IPA，遍历 `Payload` 下所有 >4KB 的 Mach-O，用 `otool -arch arm64 -l` 查看 `LC_ENCRYPTION_INFO_64` 的 `cryptid`：

- `*1*`：仍加密 → `ENCRYPTED`，计数；
- `*0*`：已解密 → `cryptid=0`；
- 无该 load command：明文（plain）。

若有任何 arm64 slice `cryptid=1` 则退出码为 1。示例输出：

```
cryptid=0  <name>.app/<binary>
cryptid=0  <name>.app/Frameworks/<framework>.framework/<binary>
summary: 45 with cryptid 0, 0 still encrypted, 0 without LC_ENCRYPTION_INFO_64
```

这与 App 内部的五重校验形成双层保障：内部保证「解密动作真实发生」，外部脚本保证「产物确实全部解密」。

---

## 6. 脚本层分析

| 脚本 | 核心职责 | 关键实现点 |
|---|---|---|
| `fpdecrypt.sh` | 全流程编排 | Team ID 导入/清除、设备自动检测、构建安装、启动参数注入、拉取验证 |
| `embed_ipa.sh` | 阶段化目标 App | 去 `.app` 后缀规避 codesign、删 Watch、SINF 复制 |
| `verify_ipa.sh` | 产物验收 | 遍历 Mach-O 检查 `cryptid`，发现加密则退出 1 |

三者均为 `set -euo pipefail`，注重错误传播；日志分别落到 `out/build.log`、`out/export-<App>.txt`，便于排障。

---

## 7. Xcode 工程与签名配置

- **SDK / 部署目标**：`SDKROOT=iphoneos`，`IPHONEOS_DEPLOYMENT_TARGET=16.0`；实际测试设备为 iOS 27.0.1。
- **签名**：`CODE_SIGN_STYLE=Automatic`，`PRODUCT_BUNDLE_IDENTIFIER` 默认 `com.m0u.fairplayed`，可由脚本通过 `PRODUCT_BUNDLE_IDENTIFIER` 构建参数覆盖。
- **构建配置**：使用 Debug（`ONLY_ACTIVE_ARCH=YES`、`GCC_OPTIMIZATION_LEVEL=0`），便于调试与快速迭代。
- **Embed Payload 脚本阶段**：`alwaysOutOfDate=1`，每次构建都把 `payload/` 复制进 Bundle，保证目标 App 内容最新。
- **隐私防护**：`DEVELOPMENT_TEAM` 不落盘到版本库，由脚本在首次运行后清除。

---

## 8. 限制与安全边界

README 明确列出以下限制：

1. **一次构建只能处理一个目标 App**：目标必须内嵌在 FairPlayed 的 Bundle 中；安装后再拷入的 IPA 无法解密。
2. **仅 arm64 slice**：32 位 slice 和 watchOS 内容被跳过。
3. **需要拥有该 App 许可证的 Apple ID**：否则 FairPlay 返回 `EPERM`、`-42004` 或 `-42110`。
4. **仅在 iOS 27.0.1 上确认**：`cryptid=2` 的例外从 macOS XNU 源码读到并在该设备上行为验证，其他版本未测试。
5. **非越狱、非 TrollStore**：依赖开发者签名 + 开发者模式，属于「stock 设备 + 开发签名」路径。

伦理与授权边界：项目声明为**研究工具**，仅应用于「自己拥有许可证的 App」，用于安全研究或互操作性；设备必须登录购买该 App 的 Apple ID。

---

## 9. 技术评价

### 9.1 亮点

- ** syscall 直调**：内联汇编直接 `svc #0x80`，不依赖系统符号导出，绕过 libSystem 封装。
- **cryptid=2 的巧用**：把 Core ML 模型加密路径「借」来跳过 `PROT_EXEC`/AMFI，是本项目最具原创性的绕过思路；相比传统需要越狱或注入的方案，门槛大幅降低。
- **鲁棒的解密校验**：熵 + 代码指令 + 页数 + 字节变化 + 返回值五重判定，配合 `vm_read_overwrite` 把崩溃风险转化为可处理的错误码。
- **沙箱友好的工程设计**：内嵌 payload 解决 `fairplayd` 容器读取限制；自实现 ZIP 避免外部依赖；`O_NOFOLLOW` + 路径检查防止解包穿越。
- **隐私与自动化兼顾**：Team ID 自动导入并清除，设备自动检测，全流程一键化。

### 9.2 潜在弱点 / 观察

- **版本依赖强**：核心绕过依赖 `cryptid=2` 的 VM 行为，若 Apple 在后续 iOS 修补 `vm_map_apple_protected` 的路径选择，工具即失效。
- **私有 SPI 使用**：`LSApplicationWorkspace` 等私有 API 通过运行时动态调用，稳定性与 App Store 合规性无保障（本项目本就不上架）。
- **FAT 解析较简化**：仅处理 64 位 FAT 头的基本字段，对复杂/畸形 FAT 的鲁棒性有限（有 16MB `sizeofcmds` 上限等防护，但未做全面校验）。
- **`-PARTIAL` 语义**：部分二进制解密失败时仍产出 IPA，需依赖 `verify_ipa.sh` 二次确认，使用上要注意区分。

---

## 10. 总结

FairPlayed 是一个设计精巧的 iOS FairPlay 解密研究工具。它的核心不是一个「漏洞利用」意义上的攻击，而是对 XNU 内核与 FairPlay 架构中几个「设计特性」的组合式利用：

1. `mremap_encrypted` 不校验调用者 → 普通 App 可触发解密；
2. `cryptid=2` 跳过可执行映射要求 → 绕开 AMFI；
3. 许可证按 `SC_Info/<name>.sinf` 路径查找 → 许可证与进程解耦；
4. `fairplayd` 可读已安装 Bundle → 通过构建期内嵌目标 App 提供合法读取路径。

在此基础上，项目用一套严谨的多重校验保证解密真实性，用自实现 ZIP、沙盒感知的文件操作和一键化脚本把研究流程工程化。其价值在于证明：**在完全 stock 的 iPhone 上，仅凭开发签名和开发者模式，也能对已购 App 完成 FairPlay 解密**——这也正是 Apple 收到报告后判定「不是安全问题」的语境：它依赖的是已购许可与开发签名，而非对他人设备的远程攻击。

> 注：本报告仅用于技术研究与项目理解。实际使用应遵守项目声明的授权边界，仅在拥有合法许可证的 App 上进行。

---

### 附：关键代码位置索引

| 主题 | 文件 | 行号 |
|---|---|---|
| `mremap_encrypted` 内联汇编调用 | `FairPlayed/FairPlayed/fpcore.c` | 25-44 |
| 模式定义与说明 | `FairPlayed/FairPlayed/fpcore.h` | 12-16 |
| 单次解密尝试（含 `vm_read_overwrite`） | `FairPlayed/FairPlayed/fpcore.c` | 195-259 |
| 解密成功五重判定 | `FairPlayed/FairPlayed/fpcore.c` | 274-279 |
| 解密写回 + `cryptid=0` | `FairPlayed/FairPlayed/fpcore.c` | 321-355 |
| `embeddedExport` 导出主流程 | `FairPlayed/FairPlayed/main.m` | 411-446 |
| 自动化环境变量分派 | `FairPlayed/FairPlayed/main.m` | 458-473 |
| ZIP 解包安全检查 | `FairPlayed/FairPlayed/zipio.c` | 43-58, 117-145 |
| ZIP64 打包 | `FairPlayed/FairPlayed/zipio.c` | 294-318 |
| Team ID 导入与清除 | `fpdecrypt.sh` | 99-137 |
| SINF 复制逻辑 | `embed_ipa.sh` | 19-35 |
| `cryptid` 验收 | `verify_ipa.sh` | 8-20 |

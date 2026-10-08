# Krypt04Mcg Wiki

> 本 Wiki 按 **Krypt04Mcg 0.29.0** 的 `main` 源码重新整理，更新于 **2026-10-09**。内容以当前源码、`gradle.properties`、`README.md`、`SECURITY_REVIEW.md`、配置、命令和公开 API 实现为准；若 README 与源码有冲突，以源码为准。

> [!WARNING]
> **Krypt04Mcg 是实验性项目，不是经过独立安全审计的成熟通信工具。** 项目大量使用 AI 辅助开发，协议、密码学封装、密钥存储、网络行为、跨 Loader 兼容和依赖配置都可能仍有缺陷。不要用它保护敏感、重要、生产、监管或高价值数据。

## Krypt04Mcg 是什么

Krypt04Mcg（Krypt04Msg，意为 “Crypto for Minecraft message”）同时提供 **Fabric 与 NeoForge 客户端构建**。核心协议、密码学和本地存储代码共享；普通 `CHAT` / `SERVER_COMMAND` 聊天传输不要求服务器安装 Mod。

当前版本主要提供：

- 普通 KEM 加密消息：`/k04m tell`
- 带后量子数字签名的 KEM 加密消息：`/k04m stell`
- 临时 KEM 会话交换：`/k04m exchange`
- 会话内 AEAD 消息：`/k04m etell`
- 本地群组与逐成员加密发送：`/k04m gtell`
- 公钥导入、导出、TOFU、人工指纹验证和不信任标记；Fabric / NeoForge 均提供图形密钥管理器
- 最高 256 KiB 完整加密聊天包、2,048 个分片、乱序重组、超时清理和重放检测
- `CHAT`、`SERVER_COMMAND`、`CUSTOM_PAYLOAD` 三种聊天传输模式
- 可选加密聊天 GUI，默认按 **K** 打开；发送和接收进度以 HUD 条显示
- 可选本地会话历史
- `CUSTOM_PAYLOAD` 下的在线公钥分享
- 通过 **Raw encrypted channel API / `KryptSocket`** 的加密文件传输
- 给其他客户端 Mod 使用的 `KryptSession`、`KryptSocket`、`send` / receiver API
- 可配置的 PQC 与经典算法混合 KEM / 混合签名（包括 BC 原生 composite 套件）

> [!IMPORTANT]
> **自 0.23.2 起，Mod API 已与旧 0.18/0.19 实现不兼容。** 旧 `DataTransfer`、`TransferResult`、DATA/ACK/NACK envelope、重传/完成回执，以及 `krypt04mcg:data`、`krypt04mcg:file_share` 通道已经移除。当前实现改为控制通道 + 预注册原始数据槽。

## 当前目标环境

| 组件 | 当前配置 |
| --- | --- |
| Krypt04Mcg | `0.29.0` |
| Minecraft Java | `26.3` |
| Fabric Loader | `0.19.5` |
| Fabric API | `0.162.0+26.3` |
| NeoForge | `26.3.0.57-beta` |
| Java | `25` |
| Fabric Loom | `1.18.2` |
| Gradle | `9.8.0`（CI / wrapper 目标） |
| Bouncy Castle | `1.86` |
| Cloth Config | `26.3.159` |
| Mod Menu | `21.0.0` |

Fabric 与 NeoForge 的 Cloth Config 都是可选集成；没有 Cloth Config 时 Mod 仍能以代码默认配置启动。Fabric 侧还可配合 Mod Menu 打开设置界面。

**当前默认算法**：长期和临时 KEM 为 `ML-KEM-768+X25519`，签名为 Bouncy Castle 原生 composite `MLDSA65-Ed25519-SHA512`，聊天 AEAD 为 `AES-256-GCM`。已有密钥不会因为升级或修改配置而自动重新生成。

## 最短聊天使用流程

假设 Alice 和 Bob 都安装了 Krypt04Mcg：

1. 双方第一次启动后生成自己的长期 KEM 和签名密钥。
2. Alice 执行 `/k04m key export`，Bob 也执行一次。
3. 双方通过可信侧信道交换导出的公钥 JSON 和完整指纹。
4. Alice 执行 `/k04m key import Bob <文件路径>`；Bob 对 Alice 做同样操作。
5. 双方比较完整的 `KEM指纹:签名指纹`，再执行：

```text
/k04m key verify Bob <kem-fingerprint>:<signature-fingerprint>
```

6. 发送带签名的加密消息：

```text
/k04m stell Bob 你好，这是加密消息
```

7. 如果希望建立聊天 Session：

```text
/k04m exchange Bob
/k04m etell Bob 这条消息走会话密钥
```

也可以按 **K** 打开加密聊天面板；运行 `/k04m key` 或 `/k04m key gui` 打开密钥管理器。新的图形管理器可以浏览导入身份、复制指纹、导入/导出、验证、删除与重新生成密钥；密钥管理快捷键需在控制设置里自行绑定。

## 聊天消息的四种核心路径

| 操作 | 加密方式 | 每条消息签名 | 典型用途 |
| --- | --- | --- | --- |
| `tell` | 对接收方长期 KEM 加密 | 否 | 有可信 transport sender 时的简单加密 |
| `stell` | 对接收方长期 KEM 加密 | 是 | 端到端发送者认证 |
| `exchange` | 签名握手 + 一次性临时 KEM | 是 | 建立认证聊天会话 |
| `etell` | Session secret + AEAD + 序号 | 否 | 已建立聊天会话后的连续消息 |

`etell` 不为每条消息重新做后量子签名；身份来自已签名的会话交换，后续由 AEAD、`sessionId` 和单调序号保护。

## Raw encrypted channel API（0.29.0）

当前公开 Mod API 不再使用“可靠 transfer + ACK/NACK + 再在上面套 Stream”的多层设计，而是直接把 Minecraft 的可靠、有序 Custom Payload 作为 **AEAD record transport**。

服务器端需要转发：

```text
krypt04mcg_stream:control
krypt04mcg_stream:data/0 ... krypt04mcg_stream:data/(n-1)
```

其中 `n = apiChannelCount`，默认 `16`，范围 `1..256`，修改后需要重启客户端。

- `control`：会话交换、slot 分配、READY、认证 EOF / RESET，以及 Relay 的 ABORT。
- `data/N`：只有 XChaCha20-Poly1305 `ciphertext || 16-byte tag`，没有应用头、stream ID、sequence、nonce、Base64、JSON 或 ACK。
- 单条 record 最多承载 **16 KiB** 明文。
- 每个 `KryptSocket` 每个方向最多缓冲 **1 MiB**。
- 活动流数量不能超过预注册 slot 数。
- 打开、分配或空闲超过约 **60 秒**会失败。
- `send(...)` 是 convenience one-shot stream，返回 `void`，最多一次排入 1 MiB；**没有远端送达/持久化回执**。

API 的 Session 存储在账号目录下独立的 `stream-api` 区域，**不再与聊天 `/exchange` Session 共用状态**。详细线程规则、半关闭语义和 Relay 合约见 [Mod API](API)。

文件发送也已经迁移到同一套 `KryptSocket` 流，应用 channel 为：

```text
krypt04mcg_file:stream
```

旧 `krypt04mcg:file_share` 已移除；在线公钥分享仍使用 `krypt04mcg:public_key`。

## 0.29.0 新变化速览

- **传输进度 HUD**（自 0.28.0）：游戏与加密聊天 GUI 右上方分别显示最多两条发送、两条接收进度，包含对象、比例、分片数与排队/传输/验证/完成/失败等状态；完成结果约 3 秒后消失。`showProgress` 与 `showReceiveProgress` 分别控制。**发送完成仅表示本机向传输层提交完毕，不是对方收到/解密的回执**；接收完成则需要解密、认证、新鲜度与重放检查成功。文件流与 Raw API 不显示这些聊天进度条。
- **更大聊天包**（0.29.0）：最多 **262,144 bytes（256 KiB）** 完整加密二进制包、**2,048** 片。默认 180 字符 payload 时，极限约 1,942 片。原始聊天/命令模式至少 1 秒一片；如排队与发送时间可能超过固定的两分钟接收期限，客户端会为该批次选择可用的自定义载荷通道并以 50 ms 发送；无可用通道则在发送前报错，而非无限排队。接收端时限不延长。
- **升级兼容**：双方客户端更新到 0.29.0；如使用 [Krypt04mcg-plugin](https://github.com/jinnang233/Krypt04mcg-plugin) Relay，应更新到 1.9.0 并把现有配置的 `max-fragments-per-message` 设为 `2048`。老客户端不支持四位分片索引。Relay 已移除聚合/每玩家/完成 outbox 的文本字符配额，仍保留数量、时限与带宽约束；更大的并发消息可能使用更多内存。
- **本地文件防护与安全修复**：群组、已发送分片缓存、重放历史增加符号链接拒绝与所有者权限检查；内置文件接收最多两分钟（包含认证 EOF）。这些是针对性修复，**不等于独立安全审计或真实服务器压力验证**。

详细操作见 [升级指南](升级指南)、[配置说明](配置说明) 与 [故障排查](故障排查)。

## 它保护什么，不保护什么

Krypt04Mcg 的目标是让 Minecraft 传输层不直接承载应用明文，并检查篡改、错误接收方、部分重放和密钥替换等情况。但它 **不隐藏通信元数据**：服务器通常仍能知道通信双方、时间、数据量和使用的 payload 通道；旁观者在聊天模式下还可能看到密文片段。

它也无法防止：

- Minecraft 客户端、Java 进程或操作系统本身已被攻陷
- 恶意服务器阻断、丢弃、限速、重排或延迟通信
- 首次公钥交换被中间人替换且用户没有人工核对指纹
- Mod、Relay、依赖或密码协议实现中的未知漏洞
- 通过长度、时序、频率进行流量分析
- 上层 API 使用者自己造成的 framing、持久化、幂等或事务一致性问题

因此它更适合作为 **实验性 Mod / 密码协议练习 / Mod 间安全传输实验**，而不是现实中的高安全通信工具。

## Wiki 导航

- [安装](安装)
- [命令说明](命令说明)
- [密钥管理](密钥管理)
- [配置说明](配置说明)
- [协议](协议)
- [Mod API](API)
- [安全设计](安全设计)
- [故障排查](故障排查)
- [发布流程](发布流程)
- [升级指南（0.29.0）](升级指南)

## 相关源码入口

如果要审查当前实现，建议优先看：

- `CryptoService`：KEM、签名、聊天 AEAD、HKDF 和密钥校验
- `PacketCodec`：聊天 / Session 协议二进制格式、AAD、签名输入
- `FragmentService` / `FragmentReassembler`：聊天分片与重组
- `SessionHandshakeService` / `SessionService`：认证会话交换和会话状态
- `KeyStoreService` / `KeyTrustService`：公钥与信任关系
- `SensitiveFileStore`：本地敏感数据加密
- `DataTransferService`：当前 raw stream 的连接、slot、生命周期与调度
- `ChannelCrypto`：stream HKDF、XChaCha20-Poly1305、控制消息认证
- `RawChannelPayload` / `ControlPayload`：当前 Relay wire contract
- `Krypt04McgApi` / `KryptSession` / `KryptSocket`：公开 Mod API
- `FileStreamCodec` / `OptionalSharing`：当前文件流与用户确认流程
- Fabric 与 NeoForge 各自的 `Krypt04McgMod`：Loader 集成与 payload 注册
